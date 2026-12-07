# cluster-ctl

<!-- simit:badges:start -->

![CI](https://img.shields.io/badge/CI-managed-2088ff) [![Nix](https://img.shields.io/badge/Nix-drift-5277c3)](flake.nix) [![docs](https://img.shields.io/badge/docs-enabled-6f42c1)](docs) ![artifacts](https://img.shields.io/badge/artifacts-configured-2ea44f)

<!-- simit:badges:end -->

A NixOS microVM cluster orchestrator for automated multiplayer game testing.

Originally built as an internal tool for an online
multiplayer chess game built with Rust and Steamworks, `cluster-ctl` manages
lightweight NixOS VMs on one host, handles Steam authentication on each VM,
deploys game binaries, and coordinates end-to-end tests with heartbeat
monitoring, failure capture, and historical reporting.

The defaults reflect chessbender's setup, but every game-specific value is
configurable in `steampipe.toml`, so `cluster-ctl` can automate multi-peer
testing for any Steam-based multiplayer game.

---

## Table of contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Quick start](#quick-start)
4. [Project configuration](#project-configuration)
5. [Networking](#networking)
6. [VM lifecycle](#vm-lifecycle)
7. [Steam setup](#steam-setup)
8. [Deploying your game](#deploying-your-game)
9. [Running the game](#running-the-game)
10. [End-to-end testing](#end-to-end-testing)
11. [Network simulation](#network-simulation)
12. [Live monitoring](#live-monitoring)
13. [Snapshots](#snapshots)
14. [Diagnostics](#diagnostics)
15. [Shell completions](#shell-completions)
16. [Multiple clusters](#multiple-clusters)
17. [Architecture overview](#architecture-overview)
18. [Full command reference](#full-command-reference)

---

## Prerequisites

To run `cluster-ctl` on the host, you need:

- **Linux host** (tested on NixOS, should work on any distro with the
  dependencies below)
- **NixOS microVM runners** — pre-built VM images with your game's runtime
  dependencies. Chessbender defines them in `nix/test-cluster/` and builds
  them with `nix build .#vm-runners`.
  Each VM gets a runner at `<runners-dir>/vm-N/bin/microvm-run`.
- **SSH key pair** — the VMs must accept passwordless SSH. Default location:
  `<project-root>/nix/test-cluster/cluster_key`
- **sudo** — required for `net-up`/`net-down` (bridge + NAT setup) and
  `netem` (traffic shaping)
- **Steam** — installed inside each VM image
- **nftables** (`nft`) — for NAT rules
- **Optional:** `grim` (Wayland screenshot tool) inside VMs for the
  `screenshot` and `--capture-on-failure` features. `wayvnc` + `sway` for
  interactive Steam login.

### How chessbender provides these

Simplified layout of how chessbender defines its NixOS VM images as a Nix flake
output:

```
chessbender/
├── flake.nix                        # builds the game + VM images
├── nix/
│   └── test-cluster/
│       ├── default.nix              # NixOS module for VM configuration
│       ├── cluster_key              # SSH private key (stays on host)
│       └── cluster_key.pub          # matching public key (baked into VMs)
├── steampipe.toml                   # cluster-ctl configuration
├── vendor/
│   └── steamworks-rs/...            # Steam SDK
├── assets/                          # game assets deployed to VMs
├── steam_appid.txt                  # Steam application ID
└── tools/
    └── steampipe/                   # this crate (or used as a dependency)
```

The flake exposes runner packages:

```nix
# Simplified — each vm-N gets its own runner derivation
packages.vm-runners = buildMicroVMRunners {
  count = 7;
  sshKey = ./nix/test-cluster/cluster_key.pub;
  vmUser = "chessbender";
  # ... NixOS module with Steam, weston, game deps
};
```

`nix build .#vm-runners` creates a result directory with
`vm-1/bin/microvm-run` through `vm-7/bin/microvm-run`.

---

## Installation

### With Nix (recommended)

```bash
# Run directly from the flake
nix run github:user/steampipe -- --help

# Or add to your flake inputs
{
  inputs.steampipe.url = "github:user/steampipe";
  # ...
  # Then use: steampipe.packages.${system}.default
}
```

### With Cargo

```bash
cargo install --path /path/to/steampipe
```

This installs `cluster-ctl`.

---

## Quick start

Set up, run, and tear down an 8-player test.

### 1. Generate a config file

A fresh project has no `steampipe.toml` root marker yet, so pass
`--project-root .`:

```bash
cd /path/to/your-game
cluster-ctl --project-root . init
```

Edit the generated `steampipe.toml` to match your project (at minimum the four
required fields `binary_name`, `cargo_package`, `vm_user`, and `remote_dir`):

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

### 2. Set up networking (manual / non-NixOS hosts only)

On a NixOS host managed by `services.steampipe-cluster`, **skip `net-up` and
`net-down`**: the NixOS module already manages `br-cluster`, TAP devices, and
NAT (`net-up` fails on an existing bridge and `net-down` can delete it). For a
manually managed network:

```bash
sudo cluster-ctl --vm-count 7 net-up
```

This creates:
- A bridge interface `br-cluster` at `10.0.100.254/24`
- TAP devices `tap-vm-1` through `tap-vm-7`
- nftables NAT rules so VMs can reach the internet

### 3. Log into Steam on each VM (on idle slots)

Run Steam login while VM slots are idle (before starting runtime VMs), because
credential-backed login reuses any SSH-reachable target without checking that
it is a login runner or mounts the writable Steam share. Any runtime runner
that uses the persisted Steam session must mount the same writable
`loginStateDir` share (the default NixOS runtime runners in `nix/module.nix` do
not mount it).

#### Recommended: NixOS host

Follow the
[two-rebuild installation procedure](docs/src/getting-started/installation.md#recommended-nixos-module)
to bootstrap `/var/lib/steampipe/ssh/cluster_key.pub`, enable
`services.steampipe-cluster.loginRunners.enable = true` with
`loginRunners.sshAuthorizedKey`, and run `nixos-rebuild switch` (see also the
[NixOS module walkthrough](docs/src/configuration/host-config.md#nixos-module-walkthrough)).
Then run these commands from outside a project tree (so the CLI uses the NixOS
module's SSH user and key rather than a project config):

```bash
cluster-ctl steam login           # all VMs (default)
cluster-ctl steam login vm-3      # single VM
cluster-ctl steam login vm-3 -+   # vm-3..vm-N
```

The host config supplies the VM count, SSH key, credentials path, login state
directory, and login-runner directory, so no flags are needed. If you
configure credentials, login boots or reuses the login VM, drives the Steam GUI
under sway, and lets Steam save GUI-valid session artifacts in the mounted
`loginStateDir` share; a VM without configured credentials uses manual VNC
(finish any manual VNC sessions before continuing).

#### Fallback: project flake (non-NixOS hosts)

Without the NixOS module, configure `loginStateDir` in your discovered host
JSON, ensure your login runners (and any runtime runners using that session)
mount that same directory, and pass `--login-runners-dir` for both
credential-backed GUI login and manual VNC login:

```bash
# Credential-backed GUI login
cluster-ctl --vm-count 7 --credentials secrets/steam-creds.toml \
  steam login --login-runners-dir ./result-login

# Manual VNC login (applies only when neither --credentials nor host JSON
# credentialsPath supplies credentials for the target VM)
cluster-ctl --vm-count 7 steam login \
  --login-runners-dir ./result-login
```

The credentials file format:

```toml
[vm.vm-1]
steam_user = "testaccount1"
steam_pass = "password1"
game_key = "XXXXX-XXXXX-XXXXX"   # optional

[vm.vm-2]
steam_user = "testaccount2"
steam_pass = "password2"
```

`cluster-ctl` decrypts age-encrypted credentials files (`.age` extension) by
trying `rage -d` and falling back to `age -d` (without passing `-i`, so
agent-only SSH decryption is not guaranteed).

### 4. Optionally verify Steam sessions

On a NixOS host (still outside a project tree so the CLI uses the NixOS
module's SSH user and key):

```bash
cluster-ctl steam check --runners-dir /etc/steampipe/login-runners
```

Or on a non-NixOS host with a project runner that mounts the saved
`loginStateDir` share:

```bash
cd /path/to/your-game
cluster-ctl --vm-count 7 steam check --runners-dir ./result
```

Boots each VM to check that `loginusers.vdf` contains a 17-digit SteamID and
Steam reaches the logged-on state in its connection logs, stopping any active
VMs and shutting down its own probes afterward. The runner passed via
`--runners-dir` must itself mount the saved `loginStateDir` share (stock NixOS
runtime runners do not mount it and `mkTestCluster` disables `nixosIntegration`
by default, so a runner without that mount reports a valid login as missing).

### 5. Start VMs

Return to your game checkout before starting project VMs:

```bash
cd /path/to/your-game
cluster-ctl --vm-count 7 up --runners-dir ./result
```

`cluster-ctl` boots each VM and waits for SSH.

### 6. Deploy and test

```bash
# Deploy game binary + assets
cluster-ctl --vm-count 7 deploy

# Run an 8-player LAN test (host + 7 VMs)
cluster-ctl --vm-count 7 test --players 8 --network lan --max-runs 5
```

### 7. Tear down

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

---

## Project configuration

`cluster-ctl` walks up from CWD to find `steampipe.toml` (or uses
`--project-root`).

Four project-identity fields are required: `vm_user`, `remote_dir`,
`binary_name`, and `cargo_package`. Other fields are optional and fall back to
built-in defaults.

```toml
# ─── Game identity ───
binary_name = "chessbender"        # name of the release binary
cargo_package = "chessbender"      # cargo -p package name
steam_appid_file = "steam_appid.txt"

# ─── VM environment ───
vm_user = "chessbender"            # SSH user inside VMs
remote_dir = "/home/chessbender/chessbender"  # deployment target
ssh_key = "nix/test-cluster/cluster_key"      # relative to project root
max_vms = 7                        # upper bound (1-7)

# ─── Deployment artifacts ───
steam_api_lib = "vendor/steamworks-rs/.../libsteam_api.so"
assets_dir = "assets"              # synced to VMs alongside the binary
log_file = "game.log"              # game log filename on VMs

# ─── Network ───
[network]
bridge = "br-cluster"
subnet = "10.0.100"                # vm-N gets .N within the pool
prefix = 24
host_ip = "10.0.100.254"
udp_port = 27100

# ─── Cluster identity (for multi-cluster setups) ───
[cluster]
name = "default"
```

### Configuration priority

Precedence: **CLI flags > steampipe.toml > built-in defaults**.

`--project-root` overrides auto-detection. `--ssh-key` overrides the
config file value. `--cluster` overrides the `[cluster].name` field.

---

## Networking

### Setting up the cluster network

```bash
sudo cluster-ctl --vm-count 7 net-up
```

The command sets up this bridge topology:

```
 Host (10.0.100.254)
       │
  ┌────┴────┐  br-cluster
  │ Bridge  │
  ├─────────┤
  │tap-vm-1 │──── vm-1 (10.0.100.1)
  │tap-vm-2 │──── vm-2 (10.0.100.2)
  │   ...   │
  │tap-vm-7 │──── vm-7 (10.0.100.7)
  └─────────┘

  NAT: 10.0.100.0/24 → masquerade via default interface
```

Each VM's MAC address is deterministic (`52:54:00:cb:00:0N`).

### Tearing down

Stop all VMs using the network first, then follow the guarded teardown
instructions in [Tear down](#7-tear-down) (and
[Cluster Network](docs/src/networking/cluster-network.md#tearing-down)). Skip
`net-down` on NixOS hosts managed by `services.steampipe-cluster` because it can
delete the module-managed bridge and independently attempts to delete the
`ip cluster` nftables table if present.

### Custom nft path

If `nft` isn't on PATH:

```bash
sudo cluster-ctl --vm-count 7 net-up --nft /run/current-system/sw/bin/nft
```

---

## VM lifecycle

### Starting VMs

```bash
cluster-ctl --vm-count 7 up --runners-dir ./result
```

`up` reserves `N` free slots from the pool and prints their names, for example
`Reserved: vm-2, vm-4`. Commands on an existing cluster (such as `status` and
`deploy`) operate on those claimed slots; Steam `login`, `warm`, and `check`
resolve targets separately.

For each VM:
1. Stops any existing instance (PID file + orphan cleanup)
2. Checks available host RAM and waits on the host memory admission gate
3. Launches `<runners-dir>/vm-N/bin/microvm-run`
4. Records PID in `$XDG_STATE_HOME/steampipe/<cluster>/vm-N.pid`
5. Waits for SSH readiness (30s timeout with exponential backoff)

### Stopping VMs

```bash
cluster-ctl --vm-count 7 down
```

Normally asks each guest to run `systemctl poweroff` (falling back to
force-stop on `--force`, unreachability, or timeout), then runs backend cleanup
to stop recorded virtiofsd helpers, reap orphaned `microvm@vm-N` processes, and
remove leftover socket files.

### Restarting specific VMs

```bash
# Restart all VMs
cluster-ctl --vm-count 7 restart --runners-dir ./result

# Restart only vm-3
cluster-ctl --vm-count 7 restart vm-3 --runners-dir ./result
```

### Checking status

```bash
cluster-ctl --vm-count 7 status
```

```
VM       IP             Held By          PID    VM     SSH    Steam    Game
────────────────────────────────────────────────────────────────────────
vm-2     10.0.100.2     fixture          4242   UP     OK     OK       OK
vm-4     10.0.100.4     fixture          4249   UP     OK     OK       ─
```

`status` checks VMs in parallel and shows only those this cluster currently
holds, omitting free slots and slots leased by other clusters.

---

## Steam setup

Before testing, use one of the two `cluster-ctl` methods below to authenticate
Steam on each VM.

### Recommended: NixOS host

Follow the
[two-rebuild installation procedure](docs/src/getting-started/installation.md#recommended-nixos-module)
to bootstrap `/var/lib/steampipe/ssh/cluster_key.pub`, enable
`services.steampipe-cluster.loginRunners.enable = true` with
`loginRunners.sshAuthorizedKey`, and run `nixos-rebuild switch` (see also the
[NixOS module walkthrough](docs/src/configuration/host-config.md#nixos-module-walkthrough)).
Then run these commands from outside a project tree (so the CLI uses the NixOS
module's SSH user and key rather than a project config):

```bash
cluster-ctl steam login           # all VMs (default)
cluster-ctl steam login vm-3      # single VM
cluster-ctl steam login vm-3 -+   # vm-3..vm-N
```

The host config supplies the VM count, SSH key, credentials path, login state
directory, and login-runner directory, so no flags are needed. If you
configure credentials, login boots or reuses the login VM, drives the Steam GUI
under sway, and lets Steam save GUI-valid session artifacts in the mounted
`loginStateDir` share; a VM without configured credentials uses manual VNC.

### Fallback: project flake (non-NixOS hosts)

Without the NixOS module, configure `loginStateDir` in your discovered host
JSON, ensure your login runners mount that same directory, and pass
`--login-runners-dir`:

Target specific VMs or start at a given VM and continue through the rest:

```bash
# Login only vm-3
cluster-ctl --vm-count 7 steam login vm-3 \
  --login-runners-dir ./result-login

# Login vm-3 through vm-7
cluster-ctl --vm-count 7 steam login vm-3 -+ \
  --login-runners-dir ./result-login
```

#### Credential-backed GUI login (credentials file)

```bash
cluster-ctl --vm-count 7 \
  --credentials secrets/steam-creds.toml \
  steam login --login-runners-dir ./result-login
```

Boots or reuses each selected login VM, enters credentials in the Steam GUI,
and lets Steam save GUI-valid session artifacts in the mounted `loginStateDir`
share. If Steam requires a Guard code, use the host dialog, `--code`, or
`STEAMPIPE_GUARD_CODE`.

#### Manual fallback (VNC)

```bash
cluster-ctl --vm-count 7 steam login \
  --login-runners-dir ./result-login
```

When a VM has no configured credentials, `steam login` boots a 4GB login VM,
starts `sway` and `wayvnc`, and waits on stdin until you press Enter. Complete
Steam login over VNC, press Enter in the CLI so `cluster-ctl` stops the login
VM (attempting a graceful Steam exit, then stopping the hypervisor), then
verify while the slot is idle with
`cluster-ctl --vm-count 7 steam check <vm> --runners-dir ./result-login` (using
the same cluster/lock settings and a runner that mounts the saved
`loginStateDir` share). If stdin hits EOF or is nonblocking, the command returns
with the VM left running—clean it up using the same cluster and lock settings
(for example `cluster-ctl --vm-count 7 down`). Manual VNC bypasses the Guard
prompt provider, so its stdin wait is not disabled by `--non-interactive`.

### Checking Steam health

Run `steam check` only on idle slots: it stops each target VM before booting
its probe. Point `--runners-dir` at a login or runtime runner directory that
mounts the saved `loginStateDir` share (such as `./result-login`):

```bash
cluster-ctl --vm-count 7 steam check --runners-dir ./result-login
```

Boots VMs one at a time and checks that:
- `loginusers.vdf` exists with a 17-digit SteamID (a missing `PersonaName` is accepted)
- Steam starts and reaches the logged-on state in its connection logs

### Viewing account status

```bash
cluster-ctl --vm-count 7 steam accounts
```

```
VM       Login  Account              SteamID
────────────────────────────────────────────────────────
vm-1     OK     player_one           76561198000000001
vm-2     OK     player_two           76561198000000002
vm-3     ─      ─                    ─

  2/3 VMs have GUI-valid Steam sessions (1 need login)
  Run `cluster-ctl steam login <vm> --force` for each VM that is not GUI-valid
```

The account listing also warns about duplicates.

---

## Deploying your game

```bash
# Build and deploy
cluster-ctl --vm-count 7 deploy

# Deploy without rebuilding (binary already built)
cluster-ctl --vm-count 7 deploy --no-build

# Deploy with post-deploy checksum verification
cluster-ctl --vm-count 7 deploy --verify
```

Deployment syncs these files to each VM via `rsync`:
1. `target/release/<binary_name>` — the game binary
2. The Steam API shared library
3. `steam_appid.txt`
4. The `assets/` directory

Configure these paths in `steampipe.toml`.

### Verification

`--verify` compares the local binary's SHA-256 checksum with `sha256sum` on
each VM to catch partial transfers or corruption.

```
==> Verifying deployments (binary SHA-256: a1b2c3d4e5f6...)
  vm-1: OK
  vm-2: OK
  vm-3: MISMATCH (remote: f6e5d4c3b2a1...)
```

---

## Running the game

### Start on all VMs

```bash
cluster-ctl --vm-count 7 run -- --mode lan --port 27100
```

Starts sway, Steam, and your game binary on each VM and passes trailing
arguments to the game. `--display weston` enables experimental Weston support.

### Stop the game

```bash
cluster-ctl --vm-count 7 stop-game
```

### Start only Steam (without the game)

```bash
cluster-ctl --vm-count 7 steam start
```

---

## End-to-end testing

`test` automates the full test cycle.

### Basic usage

For all `--network steam` runs (even with custom `--vm-args` or `--host-args`),
the **host operator** must be logged into Steam as well (VM sessions alone do
not satisfy the host SteamID lookup).

```bash
# 8-player LAN test (host + 7 VMs), single run
cluster-ctl --vm-count 7 test --players 8 --network lan

# 10 consecutive runs over Steam networking (stops on first failure by default;
# pass --no-stop-on-failure to keep running)
cluster-ctl --vm-count 7 test \
  --players 4 \
  --network steam \
  --max-runs 10
```

### What `test` does

1. **Build** — `cargo build --release -p <cargo_package>` inside the deploy
   step (skip with `--no-build`, or skip both build and deploy with
   `--no-deploy`)
2. **Deploy** — rsync to all VMs (skip with `--no-deploy`, which also skips the
   build step)
3. **Start Steam** — if `--network steam`, ensures Steam is running on all VMs
4. **Run loop** — for each iteration:
   - Kill any leftover game processes on VMs
   - Configure VM core dumps for the game child (`ulimit -c unlimited` and
     `/tmp/cluster-cores/<cluster>/<vm>/<run-id>/core.%e.%p`)
   - Launch game on each VM via SSH (detached, logging to `game.log`)
   - Launch game locally (host player)
   - **Monitor** — poll heartbeat files (`game_progress_*.json`) every 2s
     (local) and 10s (VMs). If a heartbeat stalls for `--heartbeat-stall-secs`
     (default 30s), kill everything.
   - Wait for local process exit or timeout
   - Classify result: PASS (exit 0), FAIL (non-zero exit), TIMEOUT
   - Collect VM logs, panic sidecars, and core dumps on failure
   - Optionally capture screenshots on failure
5. **Report** — summary with pass/fail/timeout counts
6. **Save** — write results to test history

### Failure artifacts

On each VM launch, `cluster-ctl` creates a run-specific core directory under
`/tmp/cluster-cores/<cluster>/<vm>/<run-id>/`, sets `kernel.core_pattern` to
`core.%e.%p` in that directory, and keeps only the newest three per-VM core
directories. It runs `ulimit -c unlimited` before launching the game child.

When a run fails, teardown stages panic sidecars and core files with a bounded
copy timeout and downloads them under:

```text
target/cluster/<run-id>/
├── panics/<vm>/panic-<n>.log
└── cores/<vm>/core.*
```

`<run-id>` is `<cluster>-<YYYYMMDD-HHMMSS>-run-<N>` with path-unsafe
characters replaced by `-`.

### Test configuration flags

| Flag | Default | Description |
|------|---------|-------------|
| `--network` | `lan` | Transport: `lan` or `steam` |
| `--players` | `8` | Player count (2-8, host + N-1 VMs) |
| `--vm-args` | — | Args for game on VMs |
| `--host-args` | — | Args for local (host) game |
| `--max-runs` | `1` | Number of test iterations |
| `--timeout` | `300` | No-progress timeout per run in seconds |
| `--hard-timeout` | `max(1800, 5 × timeout)` | Emergency wall-clock cap per run in seconds (starts when game-process monitoring begins) |
| `--shutdown-timeout` | `5` | Grace period before SIGKILL |
| `--heartbeat-stall-secs` | `30` | Stall threshold in seconds for ongoing heartbeat monitoring |
| `--no-stop-on-failure` | `false` | Continue remaining runs after a failure (stops on first failure by default) |
| `--no-deploy` | `false` | Skip deploy (and the build inside deploy) before testing |
| `--no-build` | `false` | Skip `cargo build` before deploying |
| `--filter-pattern` | (built-in) | Regex for output filtering |
| `--output-file` | — | Write full output to file |
| `--capture-on-failure` | `false` | Screenshot VMs on failure |

### Exit code labels

Chessbender's exit codes illustrate how the test harness maps game exit codes
to labels:

| Code | Label |
|------|-------|
| 0 | SUCCESS |
| 10 | PHASE_WATCHDOG |
| 11 | DAG_VIOLATION |
| 12 | DESYNC |
| 13 | CONNECTION_LOST |
| 14 | INVARIANT_VIOLATION |
| 15 | COMMITMENT_FAILURE |
| 16 | FORMATION_WATCHDOG |
| 17 | MOVE_RESEND_WATCHDOG |
| 18 | PEER_READY_TIMEOUT |

### Heartbeat protocol

Your game should write periodic `game_progress_*.json` files under
`STEAMPIPE_HEARTBEAT_DIR`, copying `run_id` from `STEAMPIPE_RUN_ID` alongside
`timestamp_ms` and advancing semantic progress (`progress_seq` or monitored
phase/round/turn fields) as work progresses:

Example `game_progress_player1.json`:

```json
{ "run_id": "<STEAMPIPE_RUN_ID>", "timestamp_ms": 1710700000000, "progress_seq": 1 }
```

Each participating VM must write a current-run heartbeat (matching
`STEAMPIPE_RUN_ID`) within 30 seconds of when monitoring begins to satisfy
launch readiness; timestamp-only legacy files do not satisfy that check. During
the run, `cluster-ctl` tracks host and VM heartbeats separately and kills a
stalled test if either stops advancing for `--heartbeat-stall-secs` (default 30
seconds), or if semantic progress stays unchanged for `--timeout` even while
timestamps keep advancing (up to the wall-clock cap set by `--hard-timeout`).

### Test history

The harness automatically saves results to `$XDG_STATE_HOME/steampipe/<cluster>/test_history.json`.

```bash
# View history
cluster-ctl --vm-count 7 history

# Show last 5 sessions
cluster-ctl --vm-count 7 history -n 5

# Clear history
cluster-ctl --vm-count 7 history --clear
```

```
Timestamp            Net     P    VMs  Pass   Fail   T/O    Result
──────────────────────────────────────────────────────────────────────
2026-03-17T14:30:00  lan     8    7    5      0      0      PASS
2026-03-17T15:00:00  steam   4    3    3      2      1      FAIL

  2 session(s), 10 run(s): 8 passed, 2 failed (80.0% pass rate)

  Failure breakdown:
    exit 12 (DESYNC): 1x
    exit -1 (TIMEOUT): 1x
```

---

## Network simulation

Simulate real-world network conditions on VM TAP devices using `tc netem`.
Requires sudo.

```bash
# Add 80ms latency with 10ms jitter to vm-3
sudo cluster-ctl --vm-count 7 netem vm-3 --latency 80 --jitter 10

# Add 2% packet loss to all VMs
sudo cluster-ctl --vm-count 7 netem all --loss 2

# Limit bandwidth to 1000 kbit/s on vm-1
sudo cluster-ctl --vm-count 7 netem vm-1 --rate 1000

# Combine everything
sudo cluster-ctl --vm-count 7 netem all --latency 50 --jitter 20 --loss 1 --rate 5000

# Check what's applied
cluster-ctl --vm-count 7 netem-show

# Clear all rules
sudo cluster-ctl --vm-count 7 netem-reset
```

Test how your netcode handles packet loss, high latency, and limited
bandwidth, alone or in combination.

---

## Live monitoring

### TUI dashboard

```bash
cluster-ctl --vm-count 7 watch
```

The full-screen terminal UI shows live status for all VMs (running, SSH,
Steam, game) and refreshes every 5 seconds.

Controls:
- `q` — quit
- `r` — force refresh
- `Ctrl+C` — quit

Custom refresh interval:

```bash
cluster-ctl --vm-count 7 watch --interval 2
```

### Live log streaming

```bash
# Stream game logs from all VMs with color-coded prefixes
cluster-ctl --vm-count 7 logs --follow

# Show last 50 lines initially
cluster-ctl --vm-count 7 logs --follow -n 50
```

Example output:

```
[vm-1] Player connected: 76561198000000001
[vm-2] Player connected: 76561198000000002
[vm-1] Game started: 8 players
[vm-3] Received move: e2e4
```

Each VM gets a different color. Press `Ctrl+C` to stop.

### Collecting logs (one-shot)

```bash
# Collect to logs/cluster-<timestamp>/
cluster-ctl --vm-count 7 logs

# Collect to custom directory
cluster-ctl --vm-count 7 logs -o ./my-logs
```

### Screenshots

```bash
# Capture from all VMs
cluster-ctl --vm-count 7 screenshot

# Custom output directory
cluster-ctl --vm-count 7 screenshot -o ./captures
```

Install `grim` in the VMs and run sway (weston is experimental).

---

## Snapshots

Save and restore VM-local state directories when iterating:

```bash
# Save current VM-local state
cluster-ctl --vm-count 7 snapshot-save after-login

# List snapshots
cluster-ctl --vm-count 7 snapshot-list

# Delete a snapshot
cluster-ctl --vm-count 7 snapshot-delete old-snapshot
```

Snapshots cover VM-local state only. A Steam session on a writable virtiofs
`loginStateDir/vm-N` share survives through the separate host share and is not
rolled back by snapshot restore.

> **Warning:** Snapshots of running VMs may be inconsistent, and do not restore
> snapshots onto running VMs. Note that `cluster-ctl down` releases the
> cluster's VM claims while `snapshot-restore` rejects a cluster with no
> claimed VMs, so the current CLI cannot restore a snapshot after `down`.

---

## Diagnostics

```bash
# Check cluster health
cluster-ctl --vm-count 7 doctor

# Auto-fix what can be fixed
cluster-ctl --vm-count 7 doctor --fix
```

Checks:
- State directory exists
- PID files reference live processes (removes stale ones with `--fix`)
- No orphaned `microvm@vm-N` processes (kills them with `--fix`)
- No leftover `.sock`/`.vsock` files (removes with `--fix`)
- Bridge interface exists
- TAP devices exist
- SSH key exists
- nftables cluster table exists

```
  [OK   ] state directory: /home/user/.local/state/steampipe
  [FIXED] pid:vm-1: removed stale PID file (was 12345)
  [OK   ] orphan:vm-1: no orphans
  [WARN ] sockets:vm-2: 1 stale socket file(s)
  [OK   ] bridge: br-cluster exists
  [OK   ] ssh key: /path/to/cluster_key
  [WARN ] nftables: no cluster table (NAT may not be configured)

==> 2 warning(s), 1 fixed — no errors
```

---

## Shell completions

```bash
# Bash
cluster-ctl completions bash > ~/.local/share/bash-completion/completions/cluster-ctl

# Zsh
cluster-ctl completions zsh > ~/.zfunc/_cluster-ctl

# Fish
cluster-ctl completions fish > ~/.config/fish/completions/cluster-ctl.fish
```

---

## Multiple clusters

Run independent clusters simultaneously on one shared bridge and slot pool with
the `--cluster` flag (`--cluster` separates state directories and slot claims,
not networking). Run both commands against a project root with `steampipe.toml`
configured for a seven-slot pool (`max_vms = 7`) and the pool's shared,
operator-writable absolute `--lock-dir` (reusing that same `--lock-dir` for
`status` and `down`; in host-config-only mode without project configuration,
`--vm-count 3` caps the lease search to `vm-1` through `vm-3`, so the second
cluster cannot lease `vm-5` through `vm-7`). Reuse the pool's existing lock
directory if one is already configured—pointing a second cluster at a different
lock directory hides live claims and can let `up` stop a running VM on the same
slot; only provision a new shared directory when the pool is idle and every
user of the pool switches to it. Set up the shared network once (skip `net-up`
on NixOS hosts managed by `services.steampipe-cluster`), build each runner
directory to cover all seven leaseable slots (`vm-1` through `vm-7`), wait for
the first `up` to finish, and verify with `status` that it claimed all four
slots before starting the second (`up` writes slot claims after VM startup and
can return successfully after a partial start):

```bash
# Default pool lock dir (substitute the actual path if the pool uses a custom lock dir):
LOCK_DIR="${XDG_RUNTIME_DIR:-/tmp}/steampipe"
mkdir -p "$LOCK_DIR"

# Set up the shared 7-slot bridge once (manual hosts only)
sudo cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 7 net-up

# Start a "nightly" cluster using 4 slots, then verify all 4 slots are claimed
cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 4 --cluster nightly up --runners-dir ./result
cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 7 --cluster nightly status

# Start a "feature" cluster using the remaining 3 slots (reuse --lock-dir for status/down too)
cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 3 --cluster feature up --runners-dir ./result-feature
```

Each cluster has its own state directory
(`$XDG_STATE_HOME/steampipe/<cluster-name>/`) and slot claims, while sharing
`br-cluster` and the `tap-vm-*` pool (plus the `ip cluster` nftables table when
created manually with `net-up`; the NixOS module uses NetworkManager shared
mode for NAT).

Set the default cluster name in `steampipe.toml`:

```toml
[cluster]
name = "dev"
```

---

## Architecture overview

### Typestate pattern

`ClusterConfig` uses compile-time typestate to ensure operations such as
starting VMs or Steam login/check run only after network bridge verification:

```rust
ClusterConfig<Unchecked>           // from ::from_vm_count()
    │
    ├── with_vm_ids(list_cluster_vms(...))? // existing-cluster commands
    ├── status(), down(), deploy()          // work on any state
    │
    └── reserve_n(...) + with_vm_ids(...)   // choose actual slots for `up`
        │
        └── validate_bridge()?              // checks bridge exists
            │
            └── ClusterConfig<BridgeReady>
                │
                └── up(), restart(), steam_login(), steam_check()
```

The states have identical memory layouts because `PhantomData` is zero-sized.
There is no runtime cost.

### Parallel operations

Most multi-VM operations use `par_each_vm()`, a helper that spawns one
tokio task per VM and collects results:

```rust
let results = par_each_vm(&config.vms, |vm| {
    let ssh = ssh.clone();
    async move {
        ssh.run(&vm.ip, "some command").await
    }
}).await?;
```

### State management

Each cluster stores runtime state under `$XDG_STATE_HOME/steampipe/`
(typically `~/.local/state/steampipe/`):

```
steampipe/
└── nightly/
    ├── vm-2.pid            # PID files for the leased set
    ├── vm-4.pid
    ├── vm-2/
    │   ├── vm.log          # microVM stdout/stderr
    │   └── *.sock          # VM socket files (auto-cleaned)
    ├── vm-4/
    │   └── ...
    ├── test_history.json   # test result history
    └── snapshots/
        └── after-login/    # named snapshots
            ├── snapshot.json
            ├── vm-2/
            └── vm-4/
```

Snapshots use the leased VM names, so a one-VM cluster may store state under
`vm-7/` rather than `vm-1/`.

### SSH transport

All VM communication uses the system `ssh` binary, not libssh. Hardcoded
connection options favor speed and non-interactive use:

- `ConnectTimeout=2` — fast failure
- `StrictHostKeyChecking=no` — VMs are ephemeral
- `IdentitiesOnly=yes` — use only the specified key
- Exponential backoff on `wait_ready()` (500ms → 4s)

File transfers use `rsync -az --delete`.

---

## Full command reference

```
cluster-ctl [OPTIONS] <COMMAND>

Options:
  --project-root <PATH>    Project root (auto-detected)
  --ssh-key <PATH>         SSH key override
  --vm-count <N>           Number of VMs (required, 1-7)
  --credentials <PATH>     Steam credentials TOML file
  --cluster <NAME>         Cluster name for multi-cluster

VM Lifecycle:
  status                   Show VM status table
  up --runners-dir <DIR>   Start VMs
  down                     Stop all VMs
  restart [TARGET] --runners-dir <DIR>  Restart VMs

Networking:
  net-up [--nft PATH]      Create bridge + TAP + NAT (sudo)
  net-down [--nft PATH]    Tear down networking (sudo)

Deployment:
  deploy [--no-build] [--verify]  Build and deploy to VMs

Steam (grouped under `cluster-ctl steam <subcommand>`):
  steam login [TARGET] [--login-runners-dir <DIR>] Interactive login; flag overrides/fallbacks
  steam guard <VM> [--code CODE]                   Submit Steam Guard code
  steam check [TARGET] --runners-dir <DIR>         Verify logins
  steam start [TARGET]                             Start sway + Steam (--display weston for experimental)
  steam accounts                                   Show Steam account status
  steam clean-logins [TARGET]                      Remove persisted login state

Game:
  run [-- ARGS...]         Start game on all VMs
  stop-game                Kill game on all VMs

Testing:
  test [OPTIONS]           Full E2E test pipeline
  history [-n N] [--clear] Test result history

Monitoring:
  logs [-o DIR] [-f] [-n N]  Collect or stream logs
  watch [-i SECS]          Live TUI dashboard
  screenshot [-o DIR]      Capture VM screenshots

Network Simulation:
  netem <TARGET> [--latency MS] [--jitter MS] [--loss %] [--rate KBIT]
  netem-show               Show current rules
  netem-reset [TARGET]     Clear rules

State Management:
  snapshot-save <NAME>     Save VM state
  snapshot-restore <NAME>  Restore VM state
  snapshot-list            List snapshots
  snapshot-delete <NAME>   Delete snapshot

Diagnostics:
  doctor [--fix]           Health check and repair

Setup:
  init                     Generate steampipe.toml
  completions <SHELL>      Generate shell completions
```

## CI

CI and native prebuild workflows in `.github/workflows/` run on pull requests
and pushes to `trunk` or `simit/update/**` (with per-workflow path filtering;
native prebuild also supports manual dispatch), covering `cargo build`,
`cargo test`, `cargo clippy`, and the workflow's formatter check. Separately,
Pages builds run on pushes to `trunk` or manual dispatch, and version-tag
pushes trigger crate build workflows which then trigger the trusted publisher.
End-to-end tests that require microVMs run locally, not in CI.
