# Cluster Network

## Setting up the cluster network

```bash
sudo cluster-ctl --vm-count 7 net-up
```

This creates a bridge topology:

```
 Host (10.0.100.254)
       |
  +----+----+  br-cluster
  | Bridge  |
  +---------+
  |tap-vm-1 |---- vm-1 (10.0.100.1)
  |tap-vm-2 |---- vm-2 (10.0.100.2)
  |   ...   |
  |tap-vm-7 |---- vm-7 (10.0.100.7)
  +---------+

  NAT: 10.0.100.0/24 -> masquerade via default interface
```

Each VM's MAC address is deterministic (`52:54:00:cb:00:0N`).

## Tearing down

Stop all VMs using the network first. Run `net-down` **only** on a network you
created manually with `net-up` when no other cluster uses it (skip on NixOS
hosts managed by `services.steampipe-cluster`, where `net-down` can delete the
module-managed bridge and independently attempts to delete the `ip cluster`
nftables table if present):

```bash
sudo cluster-ctl --vm-count 7 net-down
```

`net-down` removes currently claimed TAP devices, the bridge, and the manual
`ip cluster` nftables table if present. Because `down` releases slot claims
before `net-down` runs, delete only the TAP devices created by that manual
setup once you confirm the network is idle:

```bash
for i in 1 2 3 4 5 6 7; do sudo ip tuntap del dev "tap-vm-$i" mode tap; done
```

## Custom nft path

```bash
sudo cluster-ctl --vm-count 7 net-up --nft /run/current-system/sw/bin/nft
```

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
# Reuse the pool's existing operator-writable lock dir, or create one when the pool is idle:
LOCK_DIR="${XDG_RUNTIME_DIR:-/tmp}/steampipe-locks"
mkdir -p "$LOCK_DIR"

# Set up the shared 7-slot bridge once (manual hosts only)
sudo cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 7 net-up

# Start a "nightly" cluster using 4 slots, then verify all 4 slots are claimed
cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 4 --cluster nightly up --runners-dir ./result
cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 7 --cluster nightly status

# Start a "feature" cluster using the remaining 3 slots (reuse --lock-dir for status/down too)
cluster-ctl --project-root /path/to/project --lock-dir "$LOCK_DIR" --vm-count 3 --cluster feature up --runners-dir ./result-feature
```

Each cluster gets its own state directory
(`$XDG_STATE_HOME/steampipe/<cluster-name>/`) and slot claims, while sharing
`br-cluster` and the `tap-vm-*` pool (plus the `ip cluster` nftables table when
created manually with `net-up`; the NixOS module uses NetworkManager shared
mode for NAT).
