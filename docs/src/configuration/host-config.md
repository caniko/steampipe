# Global host config

## Concept

The global host config lets `cluster-ctl steam ...` use machine-local cluster
settings without a project root. On NixOS, the module can publish it; on other
hosts, write the same JSON by hand. The CLI uses the same schema and discovery
order either way.

## Schema

`schemaVersion` is currently `3`. `cluster-ctl` accepts `1`, `2`, and `3`,
printing an upgrade warning for versions `1` and `2`:

```json
{
  "schemaVersion": 3,
  "vmCount": 7,
  "bridge": "br-cluster",
  "subnet": "10.0.100",
  "prefix": 24,
  "hostIp": "10.0.100.254",
  "tapOwner": "can",
  "runnersDir": "/etc/steampipe/runners",
  "loginRunnersDir": "/etc/steampipe/login-runners",
  "loginStateDir": "/var/lib/steampipe/logins",
  "guardDataPath": "/var/lib/steampipe/guard/machine_tokens.json",
  "credentialsPath": "/etc/steampipe/credentials.toml",
  "sshKey": "/var/lib/steampipe/ssh/cluster_key",
  "vmUser": "cluster",
  "accounts": [
    { "vm": "vm-1", "steamUser": "testaccount1" },
    { "vm": "vm-2", "steamUser": "testaccount2" }
  ]
}
```

Field reference:

- `schemaVersion` (`u32`): schema discriminator. `cluster-ctl` currently
  accepts `1`, `2`, and `3` (latest: `3`).
- `vmCount` (`u8`): total VM pool size.
- `bridge` (`string`): VM network bridge name.
- `subnet` (`string`): IPv4 subnet prefix without the final octet, such as
  `10.0.100`.
- `prefix` (`u8`): network prefix length, usually `24`.
- `hostIp` (`string`): host-side IP on the cluster network.
- `tapOwner` (`string | null`): optional owner for TAP devices (module default
  `null`).
- `runnersDir` (`path string | null`): optional host directory of regular
  per-VM `microvm-run` wrappers. With it,
  `cluster-ctl steam check` and `cluster-ctl steam warm` do not require
  `--runners-dir` outside a project root. Because these runtime runners do not
  mount `loginStateDir`, `steam check`/`steam warm` against them report saved
  logins as missing; pass `--runners-dir /etc/steampipe/login-runners` instead.
- `loginRunnersDir` (`path string | null`): optional host directory of per-VM
  `microvm-run` wrappers used by `cluster-ctl steam login` (both
  credential-backed GUI login and manual VNC login) outside a project root.
- `loginStateDir` (`path string`): directory containing per-VM Steam login
  state. From schema `2` onward, runners configured with the writable share
  mount `loginStateDir/vm-N` writable at `/home/${vm_user}/.local/share/Steam`.
- `guardDataPath` (`path string | null`): optional path for host-side
  `steam-vent` machine-token storage (added in schema `3`; NixOS module default
  `/var/lib/steampipe/guard/machine_tokens.json`). Presence of data here is
  diagnostic only and is not proof of a GUI-valid Steam login.
- `credentialsPath` (`path string | null`): optional path to the credentials
  TOML or age-encrypted file.
- `sshKey` (`path string | null`): optional path to the SSH private key for
  cluster VMs. `cluster-ctl` uses it as the default
  `--ssh-key` outside a project root.
- `vmUser` (`string | null`): optional in-guest username that owns Steam state
  and runs the game binary. The NixOS module emits `"cluster"`; when
  hand-written JSON omits `vmUser`, the CLI falls back to `"nixos"`.
- `accounts` (`array`): configured Steam usernames, one per VM.
- `accounts[].vm` (`string`): VM name, such as `vm-3`.
- `accounts[].steamUser` (`string`): Steam username for that VM.

`runnersDir`, `loginRunnersDir`, `sshKey`, and `vmUser` are additive optional
fields that older readers ignore. The NixOS module emits `runnersDir` only when
`services.steampipe-cluster.runners.enable = true`, emits `loginRunnersDir`
only when `services.steampipe-cluster.loginRunners.enable = true`, and emits
`sshKey` when either host-level runner kind is enabled.

## `loginStateDir`

The NixOS module keeps Steam state in one subdirectory per `vm-N` under
`/var/lib/steampipe/logins` by default. Runners configured with the writable
share (such as login runners) mount `loginStateDir/vm-N` over writable virtiofs
at `/home/${vm_user}/.local/share/Steam`, so Steam writes persist on the host
between runs.

`loginStateDir/vm-N` contains the Steam state tree directly, with host paths like
`loginStateDir/vm-1/config/loginusers.vdf` and
`loginStateDir/vm-1/config/<steamID>/local.vdf`.

### UID constraint

The host `tapOwner` and guest `vm_user` must have the same numeric UID: guest
`vm_user` defaults to UID `1000`, while `tapOwner` defaults to `null`. Set
`tapOwner` and `tapOwnerUid` to match your host operator user. With a different
`tapOwner` UID, Steam gets `EPERM` on saves and sessions do not persist. The
NixOS module warns at evaluation time if `tapOwner` is `null`, leaving
`loginStateDir` owned by root.

### Schema version

The module currently emits `schemaVersion = 3`, which adds `guardDataPath`.
`cluster-ctl` accepts `1`, `2`, and `3`, warning on `1` and `2`. Historically,
the `1` to `2` change replaced the old mount model with one writable share at
`/home/${vm_user}/.local/share/Steam` without adding or removing fields; the
module also emits the additive `runnersDir`, `loginRunnersDir`, `sshKey`, and
`vmUser` fields. A future `cluster-ctl` release will drop `1` support. Run
`nixos-rebuild switch` with the updated module to regenerate schema-3
`/etc/steampipe/module.json`.

### For downstream consumers

Projects that consume `steampipe` as a flake input should run
`nix flake update steampipe` and then `nixos-rebuild switch` to pick up the
current schema-3 config (which includes the schema-2 writable-share mount model
and `guardDataPath`). The `steampipe.toml` and `steampipe-cluster.*` interfaces
are unchanged, so no project code changes are needed. A pre-schema-2 pin keeps
schema-1 `module.json` and the old mount behaviour without session persistence.

## Discovery precedence

`cluster-ctl` checks these locations in order:

```text
1. --host-config <path>
2. $XDG_CONFIG_HOME/steampipe/host.json
3. /etc/steampipe/host.json
4. /etc/steampipe/module.json    (legacy NixOS-module path)
```

If no config exists at these locations, Steam-group commands keep their
project-root behaviour.

## NixOS module walkthrough

Enabling either `runners` or `loginRunners` requires `sshAuthorizedKey` (the
module asserts if an enabled runner class leaves it empty). Follow the
[two-rebuild installation procedure](../getting-started/installation.md#recommended-nixos-module)
to generate `/var/lib/steampipe/ssh/cluster_key.pub` first, then paste it into
each enabled runner block:

```nix
{
  services.steampipe-cluster = {
    enable = true;
    tapOwner = "can";
    tapOwnerUid = 1000;
    accounts = {
      vm-1 = { steamUser = "alice"; steamPass = config.age.secrets.alice-pw.path; };
      vm-2 = { steamUser = "bob"; steamPass = config.age.secrets.bob-pw.path; };
    };

    # Runtime runners support up outside a project root (they do not mount loginStateDir).
    runners = {
      enable = true;
      sshAuthorizedKey = "ssh-ed25519 AAAA... steampipe-loginrunners@host";
    };
    # Login runners support credential-backed GUI login and manual VNC login
    # outside a project root.
    loginRunners = {
      enable = true;
      sshAuthorizedKey = "ssh-ed25519 AAAA... steampipe-loginrunners@host";
    };
  };
}
```

When `services.steampipe-cluster.runners.enable = true`, the module publishes
the `/etc/steampipe/runners` link farm with one `vm-N/bin/microvm-run` wrapper
per configured VM. It writes
`runnersDir = "/etc/steampipe/runners"` and
`sshKey = "/var/lib/steampipe/ssh/cluster_key"` in
`/etc/steampipe/module.json`, so `cluster-ctl steam check`,
`cluster-ctl steam warm`, and `cluster-ctl up` work outside a project root.
Because these runtime runners do not mount `loginStateDir`,
`steam check`/`steam warm` against them report saved logins as missing; pass
`--runners-dir /etc/steampipe/login-runners` instead.
The option defaults to off: seven runtime VM runners add roughly 7 GiB of
VM closure paths to the host system closure.

For headless runtime VMs, `services.steampipe-cluster.runners.hypervisor`
defaults to `"cloud-hypervisor"`. Login VMs default to `"qemu"` and run the
Steam login UI with sway-headless and Mesa llvmpipe, without virtio-gpu.
`"crosvm"` is a deprecated fallback for older configurations.

When `services.steampipe-cluster.loginRunners.enable = true`, the module
publishes the `/etc/steampipe/login-runners` link farm with one
`vm-N/bin/microvm-run` wrapper per configured VM. It writes
`loginRunnersDir = "/etc/steampipe/login-runners"` and
`sshKey = "/var/lib/steampipe/ssh/cluster_key"` in
`/etc/steampipe/module.json`, so `cluster-ctl steam login` works outside a
project root.

The module installs `cluster-ctl` into the system profile by default through
`services.steampipe-cluster.package`. Override it for a fork, debug build, or
locally patched derivation:

```nix
{
  services.steampipe-cluster.package = inputs.steampipe.packages.${pkgs.system}.default;
}
```

The module installs bash, zsh, and fish completions in the standard NixOS
directories by default. Disable them if you manage completions separately:

```nix
{
  services.steampipe-cluster.completions.enable = false;
}
```

The module owns the login-runner SSH keypair under `/var/lib/steampipe/ssh/`.
The directory is mode `0700`, the private key is mode `0600`, and the public
key is mode `0644`. `tapOwner` owns the files; login runners require `tapOwner`
so the unprivileged user running `cluster-ctl` can read the private key without
`sudo`.

Login VMs default to 4096 MiB each for the Steam GUI. Reduce this only if the
login wizard works reliably on your host:

```nix
{
  services.steampipe-cluster.loginRunners.memory = 3072;
}
```

From `$HOME`, `cluster-ctl steam info` should show the module config and mark
its row as selected:

```text
Host config source: /etc/steampipe/module.json (legacy NixOS-module path; schemaVersion 3)

Discovery trace:
  1. --host-config flag                                (not set)
  2. ~/.config/steampipe/host.json                     (not found)
  3. /etc/steampipe/host.json                          (not found)
  4. /etc/steampipe/module.json                        (selected)
```

Verify that `/etc/steampipe/module.json` records `loginRunnersDir` and that the
symlink target exists:

```bash
jq -r .loginRunnersDir /etc/steampipe/module.json
test -d /etc/steampipe/login-runners
```

## Hand-written walkthrough

1. Create `~/.config/steampipe/host.json` (set `vmUser` explicitly if your VMs
   do not use the CLI fallback `"nixos"`):

   ```json
   { "schemaVersion": 3, "vmCount": 7, "bridge": "br-cluster",
     "subnet": "10.0.100", "prefix": 24, "hostIp": "10.0.100.254",
     "tapOwner": null, "loginStateDir": "/var/lib/steampipe/logins",
     "guardDataPath": null, "credentialsPath": null, "vmUser": "cluster",
     "accounts": [] }
   ```

2. Verify it with `cluster-ctl steam info`.
3. Optional: create a credentials TOML anywhere and set
   `credentialsPath` to point at it.

## Troubleshooting

- If `steam info` shows `(not found)` for every row, check `XDG_CONFIG_HOME`
  or `HOME` and confirm the file exists under the right name (`host.json`
  versus `module.json`).
- For an unsupported `schemaVersion`, regenerate the host config from the
  NixOS module or set `schemaVersion` to a version listed in the error.
- If `--host-config /tmp/foo.json` cannot read the file, check its path and
  permissions with `ls -l /tmp/foo.json`.
