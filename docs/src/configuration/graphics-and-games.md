# Graphics and games inside VMs

This page covers which graphical workloads work inside steampipe VMs, which
ones use software rendering by design, and where game rendering remains limited.

## Summary

| VM class | What runs | GPU needed? | Default hypervisor |
| --- | --- | --- | --- |
| `services.steampipe-cluster.loginRunners` | Steam login wizard (CEF/GTK); mounts `loginStateDir` (also used for `steam check` / `steam warm` via `--runners-dir /etc/steampipe/login-runners`) | No, uses llvmpipe | QEMU without virtio-gpu |
| `services.steampipe-cluster.runners` | Host-level headless runtime VMs (`cluster-ctl up` outside a project root; does not mount `loginStateDir`) | No (no virtio-gpu; software rendering enabled) | cloud-hypervisor |
| `mkTestCluster` headless flavours | Project test binary, server, simulation, or headless game | No | cloud-hypervisor |
| `mkTestCluster` graphical flavours (`graphics = true`, default) | Project test binary with rendered output, UI, visual fixtures, or games | Optional (QEMU virtio-gpu default; `crosvm` deprecated alternate) | QEMU (with `crosvm` as a deprecated alternate graphics path) |

## Host-module classes: software rendering

The NixOS host-module classes are:

- `services.steampipe-cluster.loginRunners`
- `services.steampipe-cluster.runners`

Neither class runs games: `loginRunners` hosts the Steam login wizard and mounts
`loginStateDir` (so it also backs `steam check` and `steam warm` when passed as
`--runners-dir /etc/steampipe/login-runners`), while `runners` provides
host-level headless runtime VMs for `cluster-ctl up` outside a project root
without mounting `loginStateDir`. Both optimize for reliability over GPU
throughput.

The Steam login wizard (CEF + GTK) renders on Mesa llvmpipe without a GPU
device. `sway` runs with `WLR_BACKENDS=headless` (no DRM device, no
virtio-gpu), and `wayvnc` captures the headless output through wlroots
screencopy.

This follows the 2026-05-26 hypervisor restructure: the QEMU virgl/Venus stack
proved unstable on AMD Mesa under Steam GUI load, rejecting `-display none`
with GL devices before guest boot and segfaulting QEMU under the `egl-headless`
Venus fallback when the next render workload started. Dropping the graphics
device from host-module classes removes that crash surface.

The trade-off is frame rate (~5-10 FPS instead of 60 FPS), which is acceptable
for a one-time login wizard and keeps the path predictable.

## Project-flake graphical flavours: crosvm (deprecated)

`mkTestCluster` defaults `graphics` to `true` and selects QEMU with virtio-gpu
(`microvm.graphics.enable = true`). Project flakes that still need the crosvm
graphics path — such as card-game UI tests, visual fixtures, or render
harnesses — currently opt into the deprecated alternate by pinning:

```toml
[cluster]
hypervisor = "crosvm"
```

That selects steampipe's patched crosvm overlay in `nix/flake/overlay.nix`,
which:

- Installs crosvm's source seccomp policies and pre-compiles them with the
  same `compile_seccomp_policy.py` that crosvm itself uses.
- Widens `common_device.policy` and `gpu_common.policy` to allow
  `PR_SET_NAME` (Rust thread naming on glibc >= 2.40) and `MADV_GUARD_INSTALL`
  (kernel >= 6.13 stack guard pages).
- Adds the `gfxstream` and `aemu` inputs needed for Mesa Venus.

Without those patches, plain `nixpkgs.crosvm` can SIGSYS-crash on hosts with
kernel >= 6.13 and glibc >= 2.40. Upstream PR `NixOS/nixpkgs#517363` is
historical (it closed unmerged after the reported `MADV_GUARD_INSTALL` failure
was fixed upstream). Only drop our policy-install and syscall-widening patches
after verifying at the pinned `nixpkgs` revision that both syscall allowances
(`PR_SET_NAME` and `MADV_GUARD_INSTALL`) and the external seccomp policy-file
behavior work without our overlay. The `gfxstream`/`aemu` inputs and
per-flavour `patchCrosvmGpuParams` rewrite live independently of that PR.

## Known limitation: heavy Vulkan loads

crosvm + virgl + Vulkan is brittle under sustained load. The 2026-05-26 vm-2
incident failed with `vcpu hit unknown error: Bad address` 79 ms after Steam
requested `GLSL feature level 430`.

The crosvm path works for card-game-class workloads (lightweight 2D scenes, UI
fixtures, small visual tests), while heavy 3D or sustained Vulkan loads can hit
intermittent VCPU EFAULT crashes.

Retry failed runs as a workaround; `cluster-ctl` lease and reset handling
tolerates repeated VM teardown and rebuild cycles.

## Deprecation horizon

`[cluster] hypervisor = "crosvm"` is deprecated and marked `REMOVE-AT-0.4` in
`nix/flake/overlay.nix`. The patched overlay stays maintained through the
2026-Q4 nixpkgs window so existing project-flake graphical workloads retain an
escape hatch while upstream graphics stacks settle. At final crosvm
retirement, remove the overlay block, the runner's `--seccomp-policy-dir`
argument, the `patchCrosvmGpuParams` GPU-parameter rewrite, and the `crosvm`
hypervisor selection together.

The graphical path will be re-evaluated after upstream stabilization of:

- virglrenderer + Mesa Venus on AMD (where earlier probes saw failures in
  `virgl_render_server`).
- QEMU 11.x + Mesa 27.x + virgl Venus on headless hosts without a display
  backend.

That evaluation may choose QEMU + Venus, GPU passthrough, or another design;
this page does not pick a successor.

## What if I need heavy 3D now?

Three options exist today, none ideal:

1. Accept occasional crashes and retry. crosvm-virgl handles most
   card-game-class workloads; heavy 3D may fail intermittently.
2. Use manual GPU passthrough outside steampipe's runner model. This gives one
   VM direct device access at the cost of the multi-VM cluster pattern.
3. Disable the virtual graphics device by setting `graphics = false` in
   `steampipe.toml`. Note that `graphics = false` does not automatically enable
   the software-rendering guest profile (which defaults to `false`);
   software-rendered UI requires separate guest setup, and frame rates are
   usually unsuitable for interactive 3D though workable for headless
   game-logic tests.

## See also

- [VM resources](./vm-resources.md)
- [Visual testing](./visual-testing.md)
