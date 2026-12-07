# VM resources

Steampipe sizes VM memory and disks by runner class. Host controls help keep
memory use within budget; operator tools let you inspect usage and recover.

## Memory contract

| VM class | Hypervisor class | mem (MiB) | initial balloon (MiB) | balloon | deflate-on-OOM |
| --- | --- | ---: | ---: | --- | --- |
| Login (graphical, Steam GUI) | QEMU | 4096 | 0 | yes | yes |
| Login (cloud-hypervisor escape hatch) | cloud-hypervisor | 4096 | 1024 | yes | yes |
| Runtime (headless) | cloud-hypervisor | 2048 | 512 | yes | yes |

The pinned microvm.nix QEMU runner rejects non-zero
`microvm.initialBalloonMem`, so QEMU login runners enable virtio-balloon and
`deflateOnOOM` without an initial claim. cloud-hypervisor supports an initial
balloon: runtime runners claim 512 MiB and login runners claim 1024 MiB.

This memory contract excludes the `crosvm` escape hatch: its pinned microvm.nix
runner lacks `initialBalloonMem`, and crosvm remains deprecated for graphical use.

## Why Ballooning

Ballooning with `deflateOnOOM` lets the host reclaim idle pages and return memory
to a guest under pressure before its OOM-killer fires. This protects guests
without the added failure modes of virtio-mem hotplug.

## Host Requirement

Enable `hardware.ksm.enable = true;` on the NixOS host. KSM deduplicates
identical pages across similar guests, including Mesa, libc, and kernel image
pages. Without KSM, the cluster still runs but uses more resident memory than
the budget assumes.

## Disk

- Login-runner home image: 2 GiB. Holds residual home config and login state.
- Runtime-runner home image: 8 GiB. Holds game content the harness deploys.

Existing home images do not shrink. Use the reset helper to recreate them at
the runner's current default size.

## Operator Tools

### `cluster-ctl reset <vm> --home`

Deletes the on-disk home image for `<vm>` unless the slot has a live lease.

Example:

```bash
cluster-ctl --vm-count 7 reset vm-1 --home
```

This deletes `$XDG_STATE_HOME/steampipe/<cluster>/vm-1/vm-1-home.img`. On the
next boot, the runner creates a fresh image at its current default size.

### `cluster-ctl admission status`

Shows the host memory admission gate's current sample and configured high/low
watermarks. During `up`, `cluster-ctl` first runs `resources::check_ram` (which
refuses startup if `/proc/meminfo` cannot be read or available RAM is
insufficient), then waits for the admission gate, then starts the runner. The
gate reads `/proc/meminfo`, blocks new admissions when available host memory
falls below the high watermark, and resumes when it rises above the low
watermark.

Example:

```bash
cluster-ctl admission status
```

Only the admission throttle disengages on `/proc/meminfo` provider failure
(it is defense in depth, not a hard ceiling); `resources::check_ram` still
blocks `up` when host RAM cannot be read.

## Failure Modes

- **Guest OOM**: the balloon deflates first. If pressure persists, the
  guest's OOM-killer fires and `vm.log` shows
  `Out of memory: Killed process ...`.
- **Host OOM**: parallel VM startup can exhaust host memory, and the host
  OOM-killer can kill a hypervisor process. The memory admission gate is the
  primary defense.
- **KSM disabled**: the budget's host-reclaim assumption is overstated. The
  cluster uses more resident memory than projected.

## See Also

- [VM lifecycle](./vm-lifecycle.md)
- [Graphics and games inside VMs](./graphics-and-games.md)
