# Installation

On NixOS, use the module: it installs the `cluster-ctl` Rust binary and manages
host networking, host config, runner paths, and the optional warm timer. On
other Linux hosts, use the bare binary.

## Recommended: NixOS module

1. Add the flake input to your host flake:

   ```nix
   {
     inputs.steampipe.url = "github:caniko/steampipe";
   }
   ```

2. Import the host module in your NixOS system:

   ```nix
   {
     inputs.steampipe.url = "github:caniko/steampipe";

     outputs = {
       self,
       nixpkgs,
       steampipe,
       ...
     }: {
       nixosConfigurations.myhost = nixpkgs.lib.nixosSystem {
         system = "x86_64-linux";
         modules = [
           steampipe.nixosModules.default
           ({
             services.steampipe-cluster = {
               enable = true;
               tapOwner = "yourhostuser";
               tapOwnerUid = 1000;

               # Bootstrap first; enable after pasting sshAuthorizedKey below.
               loginRunners.enable = false;

               # Runtime VM runners also require sshAuthorizedKey before enabling.
               runners.enable = false;
             };
           })
         ];
       };
     };
   }
   ```

3. Set `yourhostuser` and `tapOwnerUid` to the name and UID of the host user
   that runs `cluster-ctl`. Match the in-VM user's UID, normally `1000`.

4. To bootstrap the cluster keypair, set `loginRunners.enable = false;` and
   `runners.enable = false;` in the initial config, then rebuild:

   ```bash
   sudo nixos-rebuild switch --flake .#myhost
   ```

   The activation script creates the cluster keypair at
   `/var/lib/steampipe/ssh/cluster_key{,.pub}`.

5. Read the generated public key:

   ```bash
   sudo cat /var/lib/steampipe/ssh/cluster_key.pub
   ```

   Paste it into your host config:

   ```nix
   services.steampipe-cluster.loginRunners = {
     enable = true;
     sshAuthorizedKey = "ssh-ed25519 AAAA... steampipe-loginrunners@host";
   };
   # And the same for runners.sshAuthorizedKey if you enabled runners.
   ```

6. Rebuild with the key in the host config:

   ```bash
   sudo nixos-rebuild switch --flake .#myhost
   ```

   This adds the public key to every login runner's authorized_keys.

Pure flake evaluation cannot read `/var/lib/*` from disk. The first rebuild
creates the key on the host; the second embeds the public key in the VM closure.

7. Check the installed binary and host config:

   ```bash
   cluster-ctl --help
   cluster-ctl steam info
   ```

8. Run Steam session checks while VM slots are idle (after `cluster-ctl steam login`
   and before `cluster-ctl up`), from outside a project tree so the CLI uses
   the NixOS module's SSH user and key. Both `steam check` and `steam warm`
   stop existing target VMs before probing:

   - If `loginRunners.enable = true;`, verify saved Steam logins against the
     login runners that mount `loginStateDir`:

     ```bash
     cluster-ctl steam check --runners-dir /etc/steampipe/login-runners
     ```

   - To pre-warm Steam updates while slots are idle, pass a runner directory
     that mounts the saved `loginStateDir` share (stock runtime runners do not
     mount it):

     ```bash
     cluster-ctl steam warm --runners-dir /etc/steampipe/login-runners
     ```

   - Once verification is done, if `runners.enable = true;`, start the runtime
     cluster:

     ```bash
     cluster-ctl up
     ```

`nixos-rebuild switch` sets up:

- `cluster-ctl` on `PATH` at `/run/current-system/sw/bin/cluster-ctl`.
- Bash, zsh, and fish shell completions unless
  `services.steampipe-cluster.completions.enable = false;`.
- Bridge `br-cluster`, TAP devices, and NAT rules through NetworkManager.
- `/etc/steampipe/module.json`, so `cluster-ctl` works from any directory.
- `/etc/steampipe/login-runners/` when `loginRunners.enable = true;`.
- `/etc/steampipe/runners/` when `runners.enable = true;`.

By default, the module uses QEMU without virtio-gpu for login runners (which
mount `loginStateDir` for `steam login` and `steam check --runners-dir
/etc/steampipe/login-runners`) and cloud-hypervisor for headless runtime
runners.

To pin a different binary derivation, set `services.steampipe-cluster.package`.
See [Global host config](../configuration/host-config.md) for the host-config
schema and module walkthrough.

## Bare binary

For non-NixOS hosts:

```bash
nix run github:caniko/steampipe -- --help
nix profile install github:caniko/steampipe
```

With Cargo:

```bash
cargo install --path /path/to/steampipe
```

Unlike the NixOS module, the bare binary does not configure the host. Create
either `~/.config/steampipe/host.json` or a system-wide `/etc/steampipe/host.json`,
then run `net-up` from **outside a project tree** (so a discovered
`steampipe.toml` does not supply network settings), passing the absolute path
to whichever JSON file you created and an explicit `--lock-dir /run/steampipe`
(under default `sudo` settings, omitting `--host-config` looks in root's config
and `sudo` usually strips `XDG_RUNTIME_DIR`, which `--host-config` does not
replace):

```bash
# If you created ~/.config/steampipe/host.json:
sudo cluster-ctl --host-config "$HOME/.config/steampipe/host.json" --lock-dir /run/steampipe net-up

# If you created /etc/steampipe/host.json:
sudo cluster-ctl --host-config /etc/steampipe/host.json --lock-dir /run/steampipe net-up
```

Pass runner directories explicitly where required: `up`, `steam check`, and
`steam warm` use `runnersDir`/`--runners-dir <path>`; `steam login` uses
`loginRunnersDir`/`--login-runners-dir <path>`; `steam info` needs neither.

## Naming

Three names refer to the same toolchain:

- `steampipe` is the flake and repository name. Use it as
  `inputs.steampipe.url = "github:caniko/steampipe";`.
- `cluster-ctl` is the binary name. On a module-managed host,
  `which cluster-ctl` returns `/run/current-system/sw/bin/cluster-ctl`.
- `services.steampipe-cluster` is the NixOS module option namespace. The
  `-cluster` suffix comes from the original test-cluster name.

## Prerequisites

`cluster-ctl` is a host-side tool that orchestrates NixOS microVMs. You need:

- **Linux host** - tested on NixOS; should work on any distro with the
  dependencies below
- **NixOS microVM runners** - pre-built VM images with your game's runtime
  dependencies
- **SSH key pair** - the VMs must accept passwordless SSH
- **sudo** - required for `net-up`/`net-down` (bridge + NAT setup) and
  `netem` (traffic shaping)
- **Steam** - installed inside each VM image
- **nftables** (`nft`) - for NAT rules
- **Optional:** `grim` (Wayland screenshot tool) inside VMs for screenshot
  capture. `wayvnc` + `sway` for interactive Steam login.
