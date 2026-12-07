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
module-managed bridge and the shared `ip cluster` nftables table):

```bash
sudo cluster-ctl --vm-count 7 net-down
```

`net-down` removes currently claimed TAP devices, the bridge, and the shared
`ip cluster` nftables table. Because `down` releases slot claims before
`net-down` runs, delete only the TAP devices created by that manual setup once
you confirm the network is idle:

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
not networking). Set up the shared network once (skip `net-up` on NixOS hosts
managed by `services.steampipe-cluster`), and build each runner directory to
cover all seven leaseable slots (`vm-1` through `vm-7`) so leased slot IDs match
available runners:

```bash
# Set up the shared 7-slot bridge once (manual hosts only)
sudo cluster-ctl --vm-count 7 net-up

# Start a "nightly" cluster using 4 slots
cluster-ctl --vm-count 4 --cluster nightly up --runners-dir ./result

# Start a "feature" cluster using the remaining 3 slots
cluster-ctl --vm-count 3 --cluster feature up --runners-dir ./result-feature
```

Each cluster gets its own state directory
(`$XDG_STATE_HOME/steampipe/<cluster-name>/`) and slot claims, while sharing
`br-cluster`, the `tap-vm-*` pool, and the `ip cluster` nftables table.
