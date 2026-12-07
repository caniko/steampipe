# E2E Tests

`test` builds, deploys, runs, monitors, and reports on end-to-end tests.

## Basic usage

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

## What `test` does

1. **Build** - `cargo build --release -p <cargo_package>` inside the deploy step (skip with `--no-build`, or skip both build and deploy with `--no-deploy`)
2. **Deploy** - `rsync` to all VMs (skip with `--no-deploy`, which also skips the build step)
3. **Start Steam** - with `--network steam`, ensure Steam runs on all VMs
4. **Run loop** - each iteration:
   - Kill leftover game processes on VMs
   - Configure VM core dumps for the game child
   - Launch the game on each VM via SSH (detached, logging to `game.log`)
   - Launch the host player's game locally
   - Monitor heartbeat files every 2s (local) and 10s (VMs)
   - Wait for local process exit or timeout
   - Classify result: PASS, FAIL, or TIMEOUT
   - On failure, collect VM logs, panic sidecars, core dumps, and optional screenshots
5. **Report** - summarize pass/fail/timeout counts
6. **Save** - store results in test history

## Failure artifacts

VM game children run with `ulimit -c unlimited`. Before launch, `cluster-ctl`
sets `kernel.core_pattern` to:

```text
/tmp/cluster-cores/<cluster>/<vm>/<run-id>/core.%e.%p
```

The command keeps per-VM core directories for only the newest three runs.
On failure, it copies back panic sidecars and core files with a bounded timeout:

```text
target/cluster/<run-id>/
├── panics/<vm>/panic-<n>.log
└── cores/<vm>/core.*
```

`<run-id>` is `<cluster>-<YYYYMMDD-HHMMSS>-run-<N>`.

## Configuration flags

| Flag | Default | Description |
|------|---------|-------------|
| `--network` | `lan` | Transport: `lan` or `steam` |
| `--players` | `8` | Player count (2-8, host + N-1 VMs) |
| `--vm-args` | - | Args for game on VMs |
| `--host-args` | - | Args for local (host) game |
| `--max-runs` | `1` | Number of test iterations |
| `--timeout` | `300` | No-progress timeout per run in seconds |
| `--hard-timeout` | `max(1800, 5 × timeout)` | Emergency wall-clock cap per run in seconds (starts when game-process monitoring begins) |
| `--shutdown-timeout` | `5` | Grace period before SIGKILL |
| `--heartbeat-stall-secs` | `30` | Stall threshold in seconds for ongoing heartbeat monitoring |
| `--no-stop-on-failure` | `false` | Continue remaining runs after a failure (stops on first failure by default) |
| `--no-deploy` | `false` | Skip deploy (and the build inside deploy) before testing |
| `--no-build` | `false` | Skip `cargo build` before deploying |
| `--capture-on-failure` | `false` | Screenshot VMs on failure |

## Heartbeat protocol

Your game should write periodic `game_progress_*.json` files under
`STEAMPIPE_HEARTBEAT_DIR`, copying `run_id` from `STEAMPIPE_RUN_ID` alongside
`timestamp_ms` and advancing semantic progress (`progress_seq` or monitored
phase/round/turn fields) as work progresses:

```json
{ "run_id": "<STEAMPIPE_RUN_ID>", "timestamp_ms": 1710700000000, "progress_seq": 1 }
```

Each participating VM must write a current-run heartbeat (matching
`STEAMPIPE_RUN_ID`) within 30 seconds of launch to satisfy launch readiness;
legacy timestamp-only files do not satisfy that check. During the run,
`cluster-ctl` watches these files on the host and VMs and kills a stalled test
if the minimum timestamp across all players stops advancing for
`--heartbeat-stall-secs` (default `30` seconds), or if semantic progress stays
unchanged for `--timeout` even while timestamps keep advancing (up to the
wall-clock cap set by `--hard-timeout`).

## Deploying

```bash
# Build and deploy
cluster-ctl --vm-count 7 deploy

# Deploy without rebuilding
cluster-ctl --vm-count 7 deploy --no-build

# Deploy with checksum verification
cluster-ctl --vm-count 7 deploy --verify
```

Deployment copies the game binary, Steam API library, `steam_appid.txt`, and
assets directory to each VM via `rsync`.
