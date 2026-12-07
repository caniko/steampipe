# Quick Start

Set up a cluster, run an 8-player test, and tear it down.

## 1. Generate a config file

A fresh project has no `steampipe.toml` root marker yet, so pass
`--project-root .`:

```bash
cd /path/to/your-game
cluster-ctl --project-root . init
```

Edit the generated `steampipe.toml` to match your project (at minimum the four
required project-identity fields `binary_name`, `cargo_package`, `vm_user`, and
`remote_dir`):

```toml
binary_name = "my-game"
cargo_package = "my-game"
vm_user = "player"
remote_dir = "/home/player/game"
ssh_key = "nix/test-cluster/cluster_key"
steam_api_lib = "vendor/steam/lib/linux64/libsteam_api.so"
steam_appid_file = "steam_appid.txt"
assets_dir = "assets"
log_file = "game.log"

[network]
bridge = "br-cluster"
subnet = "10.0.100"
host_ip = "10.0.100.254"
udp_port = 27100
```

### Operating from any directory

If your host has `/etc/steampipe/{host,module}.json` (NixOS module) or
`~/.config/steampipe/host.json` (hand-written), the Steam-group subcommands
work from any directory:

```bash
cluster-ctl steam info
```

See [Global host config](../configuration/host-config.md) for the schema and
how the tool finds the config.

## 2. Set up networking (manual / non-NixOS hosts only)

On a NixOS host managed by `services.steampipe-cluster`, **skip `net-up` and
`net-down`**: the NixOS module already manages `br-cluster`, TAP devices, and
NAT (`net-up` fails on an existing bridge and `net-down` can delete it). For a
manually managed network:

```bash
sudo cluster-ctl --vm-count 7 net-up
```

This creates a bridge, TAP devices for each VM, and nftables NAT rules.

## 3. Log into Steam (on idle slots)

Run Steam login while VM slots are idle (before starting runtime VMs), because
credential-backed login reuses any SSH-reachable target without checking that
it is a login runner or mounts the writable Steam share. Any runtime runner
that uses the persisted Steam session must mount the same writable
`loginStateDir` share (the default NixOS runtime runners in `nix/module.nix` do
not mount it).

### Recommended: NixOS host

Follow the
[two-rebuild installation procedure](./installation.md#recommended-nixos-module)
to bootstrap `/var/lib/steampipe/ssh/cluster_key.pub`, set
`services.steampipe-cluster.loginRunners.enable = true` with
`loginRunners.sshAuthorizedKey`, and run `nixos-rebuild switch` (see also the
[NixOS module walkthrough](../configuration/host-config.md#nixos-module-walkthrough)).
Then run these commands from outside a project tree (so the CLI uses the NixOS
module's SSH user and key rather than a project config):

```bash
cluster-ctl steam login           # all VMs (default)
cluster-ctl steam login vm-3      # single VM
cluster-ctl steam login vm-3 -+   # vm-3..vm-N
```

The host config supplies the VM count, SSH key, credentials path, login state
directory, and login-runner directory, so you don't need flags. With
credentials configured, login boots or reuses the login VM, drives the Steam
GUI under sway, and lets Steam write GUI-valid session artifacts into the
mounted `loginStateDir` share; a VM without configured credentials falls back
to manual VNC login (finish any manual VNC sessions before continuing).
Optionally run `cluster-ctl steam check --runners-dir /etc/steampipe/login-runners`
from outside a project tree (so the CLI uses the NixOS module's SSH user and
key) to verify sessions before starting the runtime cluster (`steam check` stops
active VMs and shuts down its own probes, and the runner passed via
`--runners-dir` must itself mount the saved `loginStateDir` share—stock NixOS
runtime runners do not mount it and `mkTestCluster` disables `nixosIntegration`
by default, so a runner without that mount reports a valid login as missing).

### Fallback: project flake (non-NixOS hosts)

Without the NixOS module, configure `loginStateDir` in your discovered host
JSON, ensure your login runners (and any runtime runners or `steam check`
runners using that session) mount that same directory, and pass
`--login-runners-dir` for both credential-backed GUI login and manual VNC login
(and `--runners-dir` pointing to a runner that mounts the same `loginStateDir`
when running `steam check`):

```bash
# Credential-backed GUI login
cluster-ctl --vm-count 7 --credentials secrets/steam-creds.toml \
  steam login --login-runners-dir ./result-login

# Manual VNC login (applies only when neither --credentials nor host JSON
# credentialsPath supplies credentials for the target VM)
cluster-ctl --vm-count 7 steam login \
  --login-runners-dir ./result-login
```

## 4. Start VMs

If you stepped outside your project directory for the NixOS login/check steps,
return to your game checkout first:

```bash
cd /path/to/your-game
cluster-ctl --vm-count 7 up --runners-dir ./result
```

`cluster-ctl` boots each VM and waits for SSH.

## 5. Deploy and test

```bash
# Deploy game binary + assets
cluster-ctl --vm-count 7 deploy

# Run an 8-player LAN test (host + 7 VMs)
cluster-ctl --vm-count 7 test --players 8 --network lan --max-runs 5
```

## 6. Tear down

```bash
cluster-ctl --vm-count 7 down
```

Only if you created the bridge manually with `net-up` **and** confirmed all VMs
and other clusters using the network are stopped (skip this on NixOS hosts
managed by `services.steampipe-cluster`, where `net-down` can delete the
module-managed bridge and independently attempts to delete the `ip cluster`
nftables table if present), tear down the
network and delete only the TAP devices created by that manual setup (`down`
releases the slot claims before `net-down`, so `net-down` leaves those TAPs
behind):

```bash
sudo cluster-ctl --vm-count 7 net-down
for i in 1 2 3 4 5 6 7; do sudo ip tuntap del dev "tap-vm-$i" mode tap; done
```
