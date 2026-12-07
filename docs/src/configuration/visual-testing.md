# Visual Testing

Define structured golden-image checks in the top-level `[visual]` block of
`steampipe.toml`. Paths are relative to the project root unless absolute.

```toml
[visual]
golden_dir = "tests/visual/golden"   # repo-relative input goldens
diff_dir   = "tests/visual/diff"     # produced output, usually gitignored
default_tolerance = { ssim = 0.985, max_pixel_delta = 8 }
default_backend   = "vnc"            # grim or vnc

[[visual.scene]]
name        = "main-menu"
description = "Steam launches, game shows main menu"
window      = { app_id = "regicide" }
resolution  = { width = 1280, height = 720 }
backend     = "vnc"
tolerance   = { ssim = 0.97, max_pixel_delta = 16 }
mask        = [ { x = 0, y = 0, w = 1280, h = 32 } ]   # ignore titlebar
roi         = { x = 64, y = 64, w = 1152, h = 600 }
wait_for    = { window_visible = true, min_age_ms = 500 }
```

Goldens live at `{golden_dir}/{scene}.png`; diff artifacts at
`{diff_dir}/{run_label}/{scene}.{actual,diff,golden}.png`.

## Compositor / backend requirements

Visual testing requires **sway**. Both backends depend on wlroots:

- **`grim`** uses the VM's Wayland socket and works only with `--display sway`.
  The startup validator rejects `grim` with any `*-gpu` display because `grim`
  cannot reach the virtio-gpu DRM render path.
- **`vnc`** drives `wayvnc`, which attaches to wlroots — works with
  `--display sway` *or* `--display sway-gpu`. The startup validator rejects
  `vnc` outside `sway` / `sway-gpu`.

`--display weston` and `--display weston-gpu` are experimental and unsupported
by the visual harness (there is no Weston readiness probe and `wayvnc` will not
attach). The startup validator rejects `weston` + `vnc`, `weston-gpu` + `vnc`,
and `weston-gpu` + `grim`; non-GPU `weston` + `grim` is unsupported by the
visual harness even though the startup display/backend validator does not
reject that pair. See the matrix in
[steampipe.toml](./steampipe-toml.md#supported-display--screenshot-backend-matrix).

### Why sway, and not hyprland

VMs use sway, with weston as a fallback. The project deliberately excludes Hyprland.

- wayvnc is documented as a VNC server for wlroots-based compositors. Hyprland
  forked from wlroots to its own Aquamarine renderer (~0.40+) and is
  only partly compatible with wayvnc: cursor sync, multi-output bookkeeping,
  and resize behaviour differ.
- The Rust harness consumes sway's IPC (`swaymsg -t get_tree`,
  `swaymsg -t get_outputs`) directly in ~70 call sites, including
  `SwayOutput`/`SwayNode` parsers in `src/game/compositor.rs`. Hyprland's IPC
  (`hyprctl`) emits a different JSON shape; switching would mean re-recording
  every golden fixture and rewriting the typed parsers.
- Hyprland uses noticeably more resident memory than sway, straining the
  cluster's per-VM memory budget.

Fixture golden regeneration (`tests/fixture/golden/regenerate.sh` →
`cluster-ctl fixture golden regenerate`) boots the **default** fixture flavor
(`cluster-1v1-up`, QEMU + sway; `uifull` uses crosvm explicitly). Other flavors
are out of scope for regeneration.

Scene names must be 1–128 ASCII bytes from `[A-Za-z0-9._-]`; `.` alone and any
`..` substring are rejected at parse time, along with `/`, NUL, whitespace, and
shell metacharacters.

## Validator Precedence

`[profile.<name>]` may set `validator_kind = "shell" | "golden" | "none"`.
If unset, `cluster-ctl` infers the validator kind from the available config.

| Profile `validator_kind` | `visual_validator` present | `[visual]` present | Effective kind |
| --- | --- | --- | --- |
| `shell` | any | any | `shell` |
| `golden` | any | any | `golden` |
| `none` | any | any | `none` |
| unset | yes | no | `shell` |
| unset | no | yes | `golden` |
| unset | yes | yes | `golden` with a deprecation warning |
| unset | no | no | `none` |

Examples:

```toml
[profile.legacy]
visual_validator = "scripts/validate-screenshot.sh"
# Effective kind: shell
```

```toml
[visual]
golden_dir = "tests/visual/golden"

[profile.ui]
visual_validator = "scripts/validate-screenshot.sh"
# Effective kind: golden. The legacy shell string is ignored and warned about.
```

```toml
[visual]
golden_dir = "tests/visual/golden"

[profile.manual]
validator_kind = "none"
# Effective kind: none, even though [visual] exists.
```

## CLI Contract

```sh
cluster-ctl visual list
cluster-ctl --vm-count 7 visual record vm-1 main-menu
cluster-ctl --vm-count 7 visual bless main-menu --from run-7
cluster-ctl --vm-count 7 visual diff main-menu --from run-7
```

(`visual record`, `bless`, and `diff` require `--vm-count` unless a discovered
host config supplies the pool size; `visual list` does not.)

- `visual list` prints configured scenes as `Name | Window | Backend |
  Tolerance | Golden`.
- `record` captures the current frame from the selected VM (the first VM by
  default) and saves it as the scene's golden image. Use `--force` to overwrite
  an existing golden.
- `bless` promotes a saved frame from the run specified by `--from` to the
  scene's golden image. It prompts for confirmation unless you pass `--yes`,
  which is required when stdin is not interactive.
- `diff` compares the saved frame from the run specified by `--from` against
  the current golden, writes the result artifacts, and exits with an error if
  the comparison fails.

## Migrating From `visual_validator`

Profiles with only `visual_validator = "..."` still use the shell validator.
To migrate, add `[visual]` and one `[[visual.scene]]` per assertion target.
Optionally, set `validator_kind = "golden"` to make the migration explicit.

Keep the shell string only while comparing old and new behavior. When
`validator_kind` is unset and `[visual]` is present, the structured golden
validator takes precedence over `visual_validator` (an explicit `shell` or
`none` still wins). Remove the legacy shell string to silence the deprecation
warning.
