# Fixture diagnostics

The fixture diagnostic ladder probes the in-tree fixture cluster's graphics and
capture path. It exists for contributors who need to decide whether a failure is
in the VM boot path, sway readiness, GPU/Vulkan setup, grim capture, wayvnc
capture, or the committed golden image.

The diagnostic requires an active `br-cluster` bridge and an available,
operator-accessible slot in the `tap-vm-*` pool. Stop any other cluster sharing
`br-cluster` first. On hosts without `services.steampipe-cluster`, set
`tap_owner = "<your-user>"` under `[network]` in `tests/fixture/steampipe.toml`
before running `sudo nix run ./tests/fixture#cluster-fixture-net-up`.

Git tracks `tests/fixture/cluster_key` with mode `0644`, which OpenSSH rejects;
tighten its permissions once in a fresh checkout, then run from the repository
root. Both the default QEMU run and `--flavor uifull` compare captures against
the committed `uifull` golden; pass `--flavor uifull` to select the matching
capture environment (a healthy default QEMU run can still fail golden
comparison):

```bash
chmod 600 tests/fixture/cluster_key
just diag-fixture --flavor uifull       # matching uifull capture environment for the committed golden
just diag-fixture                       # default QEMU flavor (still compares against the uifull golden)
just diag-fixture-keep
just diag-fixture --no-vnc              # skips step 4; GREEN here does not validate VNC
```

Output is written under `tests/fixture/diagnose/_run-<UTC-timestamp>/`.
`summary.md` is the human-readable report, and `verdict.json` is the
machine-readable result. `verdict.json.leased_vm` records the VM slot and IP
that were used.

## Verdicts

| Verdict | Exit | Contributor action |
| --- | ---: | --- |
| `GREEN` | 0 | All enabled steps passed (the graphics stack, grim capture, golden comparison, and VNC capture unless `--no-vnc` skipped step 4). |
| `VNC_CLIENT_BUG` | 11 | Grim matches the golden while VNC differs. Inspect `04-vnc.*` artifacts and the VNC capture path. |
| `COMPOSITOR_NOT_READY` | 12 | Sway did not expose an active output or the workload window was absent. Inspect `02-compositor.*` and the guest compositor logs. |
| `GPU_BROKEN` | 13 | DRI, `virtio_gpu`, Vulkan, `vkcube`, or `wayland-info` failed. Inspect `05-gpu.*` first. |
| `COMPOSITOR_REGRESSION` | 14 | Grim and VNC both differ from the golden. The workload, Mesa stack, compositor, or golden fixture changed. |
| `MIXED` | 15 | Multiple buckets failed. Start with the earliest failed step. |
| `WAYVNC_LOG_WARN` | 16 | Capture passed, but `wayvnc.log` contains a known warning signature. Inspect `06-wayvnc-log.*`. |
| `NO_GOLDEN` | 17 | Capture succeeded but no committed golden exists. Restore the committed PNG if missing, or follow the same-flavor `uifull` refresh in `tests/fixture/README.md` for a deliberate update (avoid running the QEMU regenerator on an active shared bridge). |
| `CLASSIFIER_BROKEN` | 99 | The classifier crashed. The step artifacts are still useful. |

## Steps

1. `01-boot.sh` verifies bridge presence, SSH reachability, and workload
   startup.
2. `02-compositor.sh` checks sway IPC for at least one active output and a
   workload window in the tree.
3. `03-grim.sh` captures with `grim` inside the VM and compares to the golden.
4. `04-vnc.sh` captures through `cluster-ctl screenshot --screenshot-backend
   vnc` and compares to the golden.
5. `05-gpu.sh` checks DRI nodes, `virtio_gpu`, `vulkaninfo --summary`,
   `vkcube --c 1`, and `wayland-info`.
6. `06-wayvnc-log.sh` scans `wayvnc.log` for known error signatures.
7. `07-classify.py` reads the step exit files and emits `summary.md` plus
   `verdict.json`.

## Reproduction notes

The verdict mapping is only useful when each non-green bucket is reachable on a
healthy fixture:

| Verdict | How to provoke |
| --- | --- |
| `COMPOSITOR_NOT_READY` | Read `verdict.json.leased_vm.ip`, then stop the workload inside that VM before invoking the compositor step. |
| `GPU_BROKEN` | Inside the VM, remove or break `virtio_gpu`; this may freeze sway. |
| `NO_GOLDEN` | Move `tests/fixture/golden/foot-banner-1280x720.png` out of the way and re-run. |
| `COMPOSITOR_REGRESSION` | Replace the golden PNG with an unrelated image. |
| `VNC_CLIENT_BUG` | Hard to provoke artificially; use the `03-grim.*` and `04-vnc.*` artifacts to isolate capture-side drift. |

Steps 3 and 4 normalize PNGs through RGBA bytes before hashing. This avoids PNG
metadata noise, but the comparison is still exact-pixel equality and can drift
across Mesa, compositor, or font changes. When that happens, inspect the
captured image before blessing a new golden.
