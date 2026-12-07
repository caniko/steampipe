# In-tree cluster fixture

This minimal in-tree fixture uses `steampipe.lib.mkTestCluster` to boot a
known-good graphics-enabled microVM for `cluster-ctl` smoke tests. It reserves
one free VM from the usable fixture runner pool (`vm-1` through `vm-7`; note
that `tests/fixture/steampipe.toml` declares eight slots while `mkTestCluster`
builds wrappers only for `vm-1` through `vm-7`, so leasing `vm-8` fails with
`Runner not found`); use `uifull` for crosvm-based UI parity checks.

The fixture needs no downstream game checkout, Steam credentials, or
deployment payloads. It has no game build or deploy target and no Steam login
flow. It does not replace downstream scene scripting or golden capture.

## Boot

Bring the bridge up first:

```sh
sudo nix run ./tests/fixture#cluster-fixture-net-up
```

Boot the default fixture VM:

```sh
nix run ./tests/fixture#cluster-1v1-up
```

Boot the higher-memory UI-full flavor instead:

```sh
nix run ./tests/fixture#cluster-1v1-uifull-up
```

Check status with the repo binary (the default flavor leases under cluster
`fixture`; pass `--cluster fixture-uifull` when you booted
`cluster-1v1-uifull-up`):

```sh
cargo run --release -- --project-root tests/fixture --vm-count 1 status
# For the uifull flavor:
cargo run --release -- --project-root tests/fixture --cluster fixture-uifull --vm-count 1 status
```

`up` prints the lease (for example, `Reserved: vm-4`). `status` (with the
matching `--cluster`) shows the same slot and its IP. Both can vary between
runs as other clusters hold leases.

SSH directly (add `--cluster fixture-uifull` to the `status` command for the
`uifull` flavor; Git tracks `tests/fixture/cluster_key` with mode `100644`, so
run `chmod 600 tests/fixture/cluster_key` in a fresh checkout before direct SSH):

```sh
chmod 600 tests/fixture/cluster_key
VM_IP="$(cargo run --release -- --project-root tests/fixture --vm-count 1 status \
  | awk '/^vm-[0-9]+/ { print $2; exit }')"
ssh -i tests/fixture/cluster_key \
  -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null \
  "fixture@$VM_IP"
```

## Teardown

```sh
# Default flavor:
cargo run --release -- --project-root tests/fixture --vm-count 1 down
# Or for the uifull flavor:
nix run ./tests/fixture#cluster-1v1-uifull-down
```

Only if this fixture created the isolated network **and** no other cluster uses
it, tear down the bridge and remove `tap-vm-1` (`down` releases the claim before
`net-down`, so `net-down` leaves `tap-vm-1` behind):

```sh
sudo cargo run --release -- --project-root tests/fixture --vm-count 1 net-down
sudo ip tuntap del dev tap-vm-1 mode tap
```

By default, cluster state lives under `$XDG_STATE_HOME/steampipe/fixture/`.
The flake apps embed runner store paths. Inspect them with
`nix build ./tests/fixture#cluster-1v1-up.program --no-link --print-out-paths`.

## Workloads

The fixture VM provides three deterministic graphical workloads and three
guest-side controls:

- `workload-run NAME`
- `workload-stop`
- `workload-current`

Supported workload names:

- `foot-banner`:
  title/app-id `workload-foot-banner`, fullscreen `foot`, fixed ASCII banner
- `vkcube-frozen`:
  `vkcube` on Wayland at `1280x720`; a tight loop relaunches it with `--c 1`
  because its one-frame surface disappears on exit
- `wgpu-checker`:
  title `workload-wgpu-checker`, fixed `16x16` checkerboard rendered through
  `wgpu`/Wayland/Vulkan at `1280x720`

Once the fixture bridge and VM are up:

```sh
VM_IP="$(cargo run --release -- --project-root tests/fixture --vm-count 1 status \
  | awk '/^vm-[0-9]+/ { print $2; exit }')"

ssh -i tests/fixture/cluster_key \
  -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null \
  "fixture@$VM_IP" 'workload-run foot-banner'

ssh -i tests/fixture/cluster_key \
  -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null \
  "fixture@$VM_IP" 'workload-current'

ssh -i tests/fixture/cluster_key \
  -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null \
  "fixture@$VM_IP" 'export XDG_RUNTIME_DIR=/tmp/runtime-fixture WAYLAND_DISPLAY=wayland-1; swaymsg -t get_tree | grep -E "\"(title|app_id)\""'

ssh -i tests/fixture/cluster_key \
  -o StrictHostKeyChecking=no \
  -o UserKnownHostsFile=/dev/null \
  "fixture@$VM_IP" 'workload-stop'
```

Smoke-test each workload:

```sh
VM_IP="$(cargo run --release -- --project-root tests/fixture --vm-count 1 status \
  | awk '/^vm-[0-9]+/ { print $2; exit }')"
ssh -i tests/fixture/cluster_key "fixture@$VM_IP" 'workload-run foot-banner'
ssh -i tests/fixture/cluster_key "fixture@$VM_IP" 'workload-run vkcube-frozen'
ssh -i tests/fixture/cluster_key "fixture@$VM_IP" 'workload-run wgpu-checker'
```

Determinism check for `foot-banner` on the same boot:

```sh
VM_IP="$(cargo run --release -- --project-root tests/fixture --vm-count 1 status \
  | awk '/^vm-[0-9]+/ { print $2; exit }')"
ssh -i tests/fixture/cluster_key "fixture@$VM_IP" '
  export XDG_RUNTIME_DIR=/tmp/runtime-fixture WAYLAND_DISPLAY=wayland-1
  workload-run foot-banner
  grim /tmp/foot-a.png
  grim /tmp/foot-b.png
  pngcrush -q -ow -rem alla /tmp/foot-a.png
  pngcrush -q -ow -rem alla /tmp/foot-b.png
  sha256sum /tmp/foot-a.png /tmp/foot-b.png
'
```

Workload metadata for scene scripts (requested workload sizes; actual captured
golden dimensions and SHA-256 hashes are recorded in
`tests/fixture/golden/MANIFEST.toml`):

- `foot-banner`: title `workload-foot-banner`, app-id `workload-foot-banner`,
  fullscreen inside the Sway output configured at `1280x1024` (matching the
  committed `1280x1024` golden captured on `uifull`; `1280x720` is printed in
  the banner text rather than requested as the Sway output mode)
- `vkcube-frozen`: app-id `vkcube`, requested resolution `1280x720`
- `wgpu-checker`: title `workload-wgpu-checker`, requested resolution `1280x720`

## Golden images

Visual assertions use known-good fixture VM frames from `tests/fixture/golden/`
and their metadata in `tests/fixture/golden/MANIFEST.toml`. Do not edit these
images in place.

For a **same-flavor `uifull` golden refresh** (matching the committed crosvm
`uifull` `1280x1024` baseline), run `just diag-fixture --flavor uifull` (after
`chmod 600 tests/fixture/cluster_key`) and inspect the `03-grim.png` artifact
under `tests/fixture/diagnose/_run-<UTC-timestamp>/` as the candidate before
promoting it and updating `tests/fixture/golden/MANIFEST.toml`.

The standalone regenerator below is **QEMU-only** and cannot reproduce the
committed crosvm `uifull` golden; promoting its captures is an intentional
baseline change. It requires `oxipng` available as a host command on `PATH`
(the dev shell does not provide it), a clean checkout with a committed
`flake.lock`,
`chmod 600 tests/fixture/cluster_key` (Git tracks `100644`, which OpenSSH can
reject in a fresh checkout), passwordless `sudo`, an isolated fixture network
with no pre-existing `br-cluster` bridge, `tap-vm-1` interface, or `ip cluster`
nftables table (the regenerator runs network teardown on exit even if network
setup failed, so it can tear down another cluster's network, and leaves
`tap-vm-1` behind after `down`/`net-down` unless removed with
`sudo ip tuntap del dev tap-vm-1 mode tap` on that isolated network), and
`vm-1` (`10.0.100.1`) available because the Rust regenerator currently targets
`10.0.100.1` directly rather than a dynamically leased slot.

Regenerate QEMU-only candidates (prefer the wrapper, or pass `--project-root .`
from the repository root):

```sh
./tests/fixture/golden/regenerate.sh
# Equivalent raw command from the repo root:
cargo run --features fixture-tools -- --project-root . fixture golden regenerate
```

The command writes fresh captures to `tests/fixture/golden/.candidate/` without
overwriting committed PNGs. Review every candidate by eye before promotion:

- the file opens cleanly
- the image dimensions and capture flavor match `tests/fixture/golden/MANIFEST.toml`
  (explicitly review any change to dimensions, such as `1280x1024` vs `1280x720`,
  or flavor)
- the expected workload is visible
- the capture has no cursor or partial-frame artifact

After review, promote the PNGs manually, update
`tests/fixture/golden/MANIFEST.toml` with the new sha256 values and capture
metadata, then verify the promoted set:

```sh
./tests/fixture/golden/golden-verify.sh
# Equivalent raw command from the repo root:
cargo run --features fixture-tools -- --project-root . fixture golden verify
```

For a deliberate **QEMU-only** baseline change (for a same-flavor `uifull`
refresh, use `just diag-fixture --flavor uifull` and inspect its `03-grim.png`
instead), follow this order:

1. run `./tests/fixture/golden/regenerate.sh` (or `cargo run --features fixture-tools -- --project-root . fixture golden regenerate`)
2. review the new candidate images by eye against `MANIFEST.toml` dimensions and flavor
3. replace the committed PNGs deliberately
4. update `MANIFEST.toml`
5. run `./tests/fixture/golden/golden-verify.sh` (or `cargo run --features fixture-tools -- --project-root . fixture golden verify`)

Never edit committed PNGs directly: that bypasses capture and review.

The `tests/fixture/golden/regenerate.sh` and
`tests/fixture/golden/golden-verify.sh` scripts wrap the feature-gated Rust
commands with `--project-root .`.

## Flavors

- `default`: QEMU (`mkTestCluster` default when `graphics = true`),
  `microvm.graphics.enable = true`, base graphics tooling from
  `cluster-vm-base` and `vm-graphics`
- `uifull`: crosvm (opt-in deprecated graphical escape hatch), 4 GiB RAM,
  Vulkan-first virtio-gpu path, scripted initrd (`use_systemd_stage1 = false`)
  to match the current downstream UI-full setup

## Test key disclaimer

The repo intentionally includes `cluster_key`. It authorizes SSH only to
ephemeral VMs on the host-private fixture bridge and grants no other access.
The flake wrappers copy it to a temporary runtime project root with mode `0600`
so OpenSSH accepts it.
