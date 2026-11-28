# steampipe.toml

`cluster-ctl` loads `steampipe.toml` from your project root (auto-detected by
walking up from CWD for a `steampipe.toml` file, or overridden with
`--project-root`).

Four project-identity fields are required: `vm_user`, `remote_dir`,
`binary_name`, and `cargo_package`. All other fields are optional and fall back
to built-in defaults.

## Full reference

```toml
# Game identity
binary_name = "chessbender"        # name of the release binary
cargo_package = "chessbender"      # cargo -p package name
steam_appid_file = "steam_appid.txt"

# VM environment
vm_user = "chessbender"            # SSH user inside VMs
remote_dir = "/home/chessbender/chessbender"  # deployment target
ssh_key = "nix/test-cluster/cluster_key"      # relative to project root
max_vms = 7                        # upper bound (1-7)

# Deployment artifacts
steam_api_lib = "vendor/steamworks-rs/.../libsteam_api.so"
assets_dir = "assets"              # synced to VMs alongside the binary
log_file = "game.log"              # game log filename on VMs

# Network
[network]
bridge = "br-cluster"
subnet = "10.0.100"                # vm-N gets .N within the pool
prefix = 24
host_ip = "10.0.100.254"
udp_port = 27100

# Cluster identity (for multi-cluster setups)
[cluster]
name = "default"
graphics = true                    # qemu default; false selects cloud-hypervisor
hypervisor = "crosvm"              # optional deprecated graphical escape hatch

# Per-VM resource overrides
[[vm]]
index = 1
ram_mb = 4096
cpus = 2
```

## Configuration priority

Values are resolved in order: **CLI flags > steampipe.toml > built-in defaults**.

- `--project-root` overrides auto-detection
- `--ssh-key` overrides the config file value
- `--cluster` overrides `[cluster].name`

## Supported display + screenshot-backend matrix

The compositor and screenshot backend are not independent. `cluster-ctl`
rejects `grim` with `*-gpu` displays and `vnc` outside `sway` / `sway-gpu` at
startup.

| `--display`   | `--screenshot-backend grim` | `--screenshot-backend vnc` | Notes                                                      |
| ------------- | --------------------------- | -------------------------- | ---------------------------------------------------------- |
| `headless`    | n/a                         | n/a                        | No compositor; visual testing disabled.                    |
| `sway`        | ✅ supported (default)      | ✅ supported               | Default for non-GPU runs. Captures via the Wayland socket. |
| `sway-gpu`    | ❌ rejected                 | ✅ supported               | GPU display modes have no host-visible Wayland socket; use VNC. |
| `weston`      | ⚠️ unsupported (not rejected at startup) | ❌ rejected | Experimental — visual harness has no Weston readiness probe. |
| `weston-gpu`  | ❌ rejected                 | ❌ rejected                | Experimental — GPU display rejects `grim`; `vnc` requires sway. |

Visual scenes (`[visual]` block in `steampipe.toml`, `cluster-ctl visual ...`)
and the fixture golden regenerator require **sway**: readiness checks call
`swaymsg -t get_outputs/get_tree`, and `wayvnc` only attaches to a wlroots
compositor.
