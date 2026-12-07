# Steam Credentials

> Set `credentialsPath` in the [Global host config](./host-config.md) to give
> `cluster-ctl` a `--credentials` fallback.

## Credentials file format

```toml
[vm.vm-1]
steam_user = "testaccount1"
steam_pass = "password1"
game_key = "XXXXX-XXXXX-XXXXX"   # optional

[vm.vm-2]
steam_user = "testaccount2"
steam_pass = "password2"
```

For age-encrypted files (`.age`), `cluster-ctl` decrypts by trying `rage -d`
and falling back to `age -d` (it does not pass `-i`, so agent-only SSH
decryption is not guaranteed).

## Credential-backed GUI login

```bash
cluster-ctl steam login
```

Login skips VMs whose persisted host-side session is `OK` unless `--force` is
passed, and attempts other selected VMs. If login state cannot be read, it
attempts all selected VMs.

`steam login` always resolves a login runner (`loginRunnersDir` from the
discovered host config or `--login-runners-dir`) before choosing
credential-backed or manual login. For each VM with configured credentials, the
command:

1. Reads the Steam username and password from the configured credentials TOML
   or age-encrypted file.
2. Boots or reuses the login VM and starts Steam under sway.
3. Types the credentials into the real Steam GUI.
4. Gets a one-time Steam Guard code when Steam requires one, via the host
   dialog, `--code`, or `STEAMPIPE_GUARD_CODE`.
5. Accepts the session only after validating GUI login evidence inside the
   guest Steam directory; this check does not itself prove host persistence,
   which requires the writable `loginStateDir` share to be mounted into the VM.

Host-side Steam Vent/JWT artifacts are diagnostic only. They do not make
`steam accounts` report `OK`; the VM client must produce both
`loginusers.vdf` and Steam GUI cache evidence.

Target specific VMs:

```bash
# Login only vm-3
cluster-ctl steam login vm-3

# Login vm-3 through vm-7
cluster-ctl steam login vm-3 -+
```

The guest Steam client writes session state directly to the mounted writable
`loginStateDir/vm-N` share. Because that share is the VM's actual
`~/.local/share/Steam`, later Steam client writes survive `cluster-ctl down` /
`up` cycles whenever the runner mounts the same share, without copying state
out or regenerating it at boot.

## Automated login

```bash
cluster-ctl --vm-count 7 --credentials secrets/steam-creds.toml steam login --login-runners-dir ./result-login
```

Pass `--vm-count` unless a discovered host config supplies the pool size.
Automated `steam login` boots or reuses each selected login VM, types
credentials into the Steam GUI, and lets Steam write GUI-valid session
artifacts to the mounted `loginStateDir` share. Configure `loginStateDir` in
the discovered host JSON and ensure the login runner mounts the same directory.
It skips `OK` sessions by default; `--force` logs in every selected VM again. A
VM without configured credentials falls back to manual VNC login.

The host dialog handles Steam Guard prompts one at a time so the same prompt
can show a rejected code and ask for a retry.

## Login VM lifecycle

Login-class runners share `/var/lib/steampipe/logins/vm-N` over writable
virtiofs so Steam client state stays on the host across `down`/`up` cycles.

`cluster-ctl` parses `[program:*]` commands from the supervisord config for the
runner farm's `bin/virtiofsd-run`. It starts each virtiofsd helper directly as
the non-root operator, bypassing supervisord and its `user=root` setting, and
records all helper PIDs in `<vm>.virtiofsd.pid`. It runs `bin/microvm-run`
(QEMU by default) only after every declared `*-virtiofs-*.sock` appears in the
VM's state directory. On timeout, it includes the tail of `virtiofsd.log` in
the error.

For shutdown, `cluster-ctl down` normally asks the guest to run
`systemctl poweroff` and force-stops on `--force`, unreachability, or timeout.
Backend cleanup then stops recorded virtiofsd helpers before cleaning up the
hypervisor PID, `<vm>.virtiofsd.pid`, `<vm>.pid`, and leftover sockets (on a
graceful shutdown, the VM has already exited).

The operator (`services.steampipe-cluster.tapOwner`) must belong to `kvm` for
virtiofsd's `--socket-group=kvm` chgrp call to succeed. The NixOS module warns
during `nixos-rebuild` if the user is not in `kvm`. Add the user to the group:

```nix
users.users."${tapOwner}".extraGroups = [ "kvm" ];
```

After adding `kvm` and rebuilding, start a fresh operator login/session and
verify `id` includes `kvm` before running `steam login`.

Both credential-backed GUI login and manual VNC login use this login-runner
lifecycle, as do runtime Steam operations that boot VMs with virtiofs shares.

## Manual VNC fallback

When a VM has no configured credentials (or you omit `--credentials` and
`credentialsPath`), `steam login` runs the manual interactive VNC login for one
VM at a time:

```bash
cluster-ctl --vm-count 7 steam login --login-runners-dir ./result-login
```

The fallback boots the 4 GiB login VM, mounts `loginStateDir/vm-N` at
`/home/${vm_user}/.local/share/Steam`, starts `sway` and `wayvnc`, and waits on
stdin until you press Enter. Run `vncviewer 10.0.100.N:5900`, complete login
and Steam Guard in the window, press Enter in the CLI so `cluster-ctl` stops
the login VM (it attempts a graceful Steam exit, then stops the hypervisor),
then verify while the slot is idle with
`cluster-ctl --vm-count 7 steam check <vm> --runners-dir ./result-login` (using
the same cluster/lock settings and a runner that mounts the saved
`loginStateDir` share). If stdin reaches EOF or is nonblocking, `cluster-ctl`
returns with the VM left running—tear it down later with the same cluster and
lock settings (for example `cluster-ctl --vm-count 7 down`). Manual VNC bypasses
the Guard prompt provider, so its stdin wait is not disabled by
`--non-interactive`.

## Steam Guard dialog helper

When Steam requests a Guard code during credential-backed login and neither
`--code` nor `STEAMPIPE_GUARD_CODE` supplies one, `cluster-ctl` chooses a
prompt provider:

- On an interactive host with a display (and without `--no-gui`), it launches
  `cluster-guard-prompt`, a small iced GUI that prints the entered code to
  stdout for the parent process, never to logs or files.
- On an interactive host with a stdin TTY and no display (or `--no-gui`), it
  prompts on stdin.
- Under `--non-interactive`, under MCP-launched commands (which force
  non-interactive selection), or without a usable GUI or stdin TTY, the
  Guard prompt provider fails fast without launching the GUI or waiting for
  stdin (this no-stdin guarantee applies to credential-backed Guard prompts,
  not manual VNC fallback): when Steam requests a Guard code, the login CLI
  prints `STEAM_GUARD_CODE_NEEDED:` and exits `3` (`GuardCodeNeeded`). (The MCP
  server itself does not exit `3`. Cached `OK` sessions skip login,
  unchallenged logins can succeed without needing a code, and earlier runner
  failures return their own error.)

Packaging `cluster-guard-prompt` as a separate binary keeps iced, winit,
Wayland, X11, and renderer libraries out of the Rust `cluster-ctl` binary's
direct linkage. The packaged Nix `cluster-ctl` derivation still wraps
`cluster-ctl` with `weston` and `cluster-guard-prompt` on `PATH` so the helper
is discoverable at runtime. Both the helper wrapper and the dev shell supply
the GUI libraries that iced/winit loads dynamically on NixOS: Wayland,
libxkbcommon, libGL/libglvnd, the Vulkan loader, fontconfig/freetype, and X11
libraries.

If a display socket exists but the libraries are missing, the helper exits
`12` with an actionable error rather than panicking while winit creates the
event loop. It also exits `12` for a missing display, `11` on timeout, and
`10` on cancel. Both iced renderers stay enabled (`wgpu` and `tiny-skia`).
The previous host-dialog failure came from Wayland client-library discovery,
not the GPU or renderer.

## Checking Steam health

```bash
cluster-ctl --vm-count 7 steam check --runners-dir ./result-login
```

The check stops each target VM before booting its probe one at a time, checks
that `loginusers.vdf` contains a 17-digit SteamID (a missing `PersonaName` is
accepted), waits for Steam connection-log evidence that the client reached the
logged-on state, and stops the VM via `stop_instance`. Run `steam check` while
slots are idle—before starting the runtime cluster—so it does not stop live
runtime VMs.

After a successful login, `cluster-ctl steam check` continues to pass across
`down`/idle checks only when the runner mounts the same `loginStateDir/vm-N`
share (the NixOS module mounts `loginStateDir` on `loginRunners`, not on its
default `runners`).

## Warming sessions

```bash
cluster-ctl --vm-count 7 steam warm --runners-dir ./result-login
```

`steam warm [target]` stops each target VM before booting it and requires a
runner that mounts `loginStateDir` (for example `./result-login` from a flake
build or `/etc/steampipe/login-runners` from the NixOS module), so run it while
slots are idle. It no longer creates or refreshes GUI-valid sessions; run
`cluster-ctl steam login <vm> --force` when `steam accounts` reports a VM as
not GUI-valid.

Use the same VM targets as for login:

```bash
cluster-ctl --vm-count 7 steam warm vm-3 --runners-dir ./result-login
cluster-ctl --vm-count 7 steam warm -+ vm-3 --runners-dir ./result-login
```

Check GUI session state with `cluster-ctl steam accounts`. If it shows
JWT-only Steam Vent state as not GUI-valid, repair it with
`cluster-ctl steam login <vm> --force`.

## Viewing account status

```bash
cluster-ctl --vm-count 7 steam accounts
```

The command reads the host `loginStateDir` directly and shows:

- `Login`: whether `loginusers.vdf` contains a logged-in SteamID.
- `Account`: the Steam persona name, falling back to the configured username.
- `SteamID`: the 17-digit SteamID found in `loginusers.vdf`.
- `RefreshAge`: days since the GUI cache artifact was last modified.
- `ExpiresIn`: retained for legacy output; the active GUI-cache classifier
  leaves it unset and does not derive status from a JWT expiry.
- `Status`: `OK`, `NO_TOKEN`, or `UNKNOWN`.

`steam accounts` exits non-zero whenever any listed VM lacks GUI-valid
evidence:

```bash
cluster-ctl --vm-count 7 steam accounts --warn-within-days 30
```

The legacy `--warn-within-days N` threshold only compares against
`ExpiresIn` when present and does not predict GUI-session expiry for active
GUI-cache sessions.

## Session model: why this works

- **Refresh tokens rotate on use, not on a fixed schedule.** Steam issues a
  new token on successful authentication and invalidates the old one. Sessions
  can fail sooner if a VM dies before flushing rotated state to disk. Paths
  that exit an interactive or automated login session cleanly use
  `graceful_stop_steam` (sends `steam -shutdown`, polls `pgrep`, then SIGTERM,
  then SIGKILL) rather than a bare `pkill`, whereas `steam check` tears down
  the VM directly via `stop_instance`.
- **Keep one writer per `loginStateDir/vm-N`.** The per-`vm-N` virtiofs share
  spans `--cluster` names, so two clusters or operations targeting the same
  `vm-N` slot write to the same host directory. Do not overlap logins, snapshot
  restores, or manual writes to the same slot: the lease claim file in
  `src/vm/lease.rs` alone does not serialize all of these paths (direct login
  can reuse a reachable VM without acquiring a new reservation, and
  `write_claim` writes the claim after startup).

Keep the recovery path in `ensure_steam_script` (SIGTERM-then-SIGKILL without
`steam -shutdown`) separate from `graceful_stop_steam`. It runs when Steam is
wedged and waiting for a graceful exit would delay recovery.

## Non-NixOS manual fallback

On NixOS, prefer `services.steampipe-cluster.loginRunners.enable = true` so
the module publishes `loginRunnersDir` in the discovered host config. Without
the module, pass the login runner directory explicitly (with `--credentials` for
credential-backed GUI login, or without credentials for manual VNC login):

```bash
cluster-ctl --vm-count 7 steam login --login-runners-dir ./result-login
```
