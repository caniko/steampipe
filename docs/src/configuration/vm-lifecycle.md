# VM Lifecycle

## Starting VMs

```bash
cluster-ctl --vm-count 7 up --runners-dir ./result
```

For each VM:

1. Stops any existing instance using its PID file and cleans up orphans
2. Checks available host RAM (refuses startup on `/proc/meminfo` read failure or insufficient RAM)
3. Waits for the host memory admission gate
4. Launches `<runners-dir>/vm-N/bin/microvm-run`
5. Records PID in `$XDG_STATE_HOME/steampipe/<cluster>/vm-N.pid`
6. Waits for SSH readiness (30s timeout with exponential backoff)

The admission gate is silent under normal load. See [VM resources](./vm-resources.md)
for the memory contract, admission status command, and guest ballooning.

## Stopping VMs

```bash
cluster-ctl --vm-count 7 down
```

`down` normally asks each guest to run `systemctl poweroff`, falling back to a
force-stop on `--force`, unreachability, or timeout. Backend cleanup then stops
recorded virtiofsd helpers before cleaning up the hypervisor PID, orphaned
`microvm@vm-N` processes, and leftover sockets (on a graceful shutdown, the VM
has already exited).

## Restarting

```bash
# Restart all VMs
cluster-ctl --vm-count 7 restart --runners-dir ./result

# Restart only vm-3
cluster-ctl --vm-count 7 restart vm-3 --runners-dir ./result
```

## Resetting VM Home Images

```bash
cluster-ctl --vm-count 7 reset vm-1 --home
```

Deletes the VM home image. The next boot recreates it at the runner's current
default size. See [VM resources](./vm-resources.md) for disk sizing and the reset guard.

## Status

```bash
cluster-ctl --vm-count 7 status
```

`up` leases `N` free slots from the pool and lists them, for example
`Reserved: vm-2, vm-4`. Commands on an existing cluster (such as `status` and
`deploy`) use its claimed slots rather than a synthetic `vm-1..vm-N` prefix;
Steam `login`, `warm`, and `check` resolve targets separately.

```
VM       IP             Held By          PID    VM     SSH    Steam    Game
────────────────────────────────────────────────────────────────────────
vm-2     10.0.100.2     fixture          4242   UP     OK     OK       OK
vm-4     10.0.100.4     fixture          4249   UP     OK     OK       -
```

`status` shows only VMs this cluster holds, excluding unowned slots and slots
other clusters hold. All checks run in parallel.

## Snapshots

Save and restore VM-local state directories to iterate faster:

```bash
# Save current VM-local state
cluster-ctl --vm-count 7 snapshot-save after-login

# List snapshots
cluster-ctl --vm-count 7 snapshot-list

# Delete a snapshot
cluster-ctl --vm-count 7 snapshot-delete old-snapshot
```

Snapshots cover VM-local state only. Steam sessions persisted on a writable
virtiofs `loginStateDir/vm-N` share live outside the VM state directory and are
not rolled back by snapshot restore.

> **Warning:** Snapshots of running VMs may be inconsistent, and do not restore
> snapshots onto running VMs. Note that `cluster-ctl down` releases the
> cluster's VM claims while `snapshot-restore` rejects a cluster with no
> claimed VMs, so the current CLI cannot restore a snapshot after `down`.

## Diagnostics

```bash
# Check cluster health
cluster-ctl --vm-count 7 doctor

# Auto-fix what can be fixed
cluster-ctl --vm-count 7 doctor --fix
```

Checks state directory, PID files, orphaned processes, socket files, bridge
interface, TAP devices, SSH key, and nftables rules.
