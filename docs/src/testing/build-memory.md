# Measuring build memory

To measure peak memory use during a steampipe `cargo build`, track rustc
peaks and host memory separately. MaxRSS alone has led to false regressions.

## The obvious metric is misleading

`/usr/bin/time -v cargo build --workspace` reports `Maximum resident set
size` (`ru_maxrss`) as the single largest peak RSS reached by `cargo` or any
one waited-for child process, not the sum across concurrent children. The
largest `rustc` invocation typically dominates this metric; it measures neither
peak link memory nor parallel system-wide memory commitment.

When the dev profile is tuned (mold linker, cranelift dev backend,
`debug = "line-tables-only"`, `[profile.dev.package."*"] debug =
false` — harbor-rs's `mkCargoConfig` defaults), the *parallel sum* of
rustc child processes drives system memory pressure, not any single child's
peak. MaxRSS can stay flat when those settings change, even if host memory
pressure shifts substantially.

## What to measure instead

- **rustc VmHWM peak** — the highest `VmHWM` reached by any single
  rustc child during the build. A rise indicates per-process consolidation:
  lowering `codegen-units` gives each rustc larger codegen units.
- **System memory committed** —
  `MemAvailable(start) - min(MemAvailable during build)`. Measures aggregate
  host-side pressure. Other host processes consume/release memory during the
  few seconds a build takes, so compare back-to-back runs.

The sampler did not observe `ld.lld` or `mold` peaks at an 80 ms cadence (on
this codebase, cranelift dev mode and cargo's incremental linker finish well
under 100 ms). Rustc codegen, not linking, is the bottleneck for steampipe dev
builds.

## Reproduction script

```bash
#!/usr/bin/env bash
# Measure peak VmHWM of cargo/rustc/clang/mold across a build.
set -uo pipefail
LABEL="${1:-unlabelled}"
OUT_DIR="${2:-/tmp}"
mkdir -p "$OUT_DIR"
SAMPLE_LOG="$OUT_DIR/build-${LABEL}-samples.log"
SUMMARY_LOG="$OUT_DIR/build-${LABEL}-summary.log"
BUILD_LOG="$OUT_DIR/build-${LABEL}-cargo.log"
: > "$SAMPLE_LOG"

sample_loop() {
  while true; do
    avail=$(awk '/^MemAvailable:/ {print $2}' /proc/meminfo)
    ts=$(date +%s.%N)
    echo "$ts MemAvailable $avail" >> "$SAMPLE_LOG"
    ps -e -o pid=,comm= 2>/dev/null \
      | awk '$2 ~ /^(ld\.lld|rustc|cargo|clang|mold)$/ {print $1, $2}' \
      | while read pid comm; do
          [ -r "/proc/$pid/status" ] || continue
          vmhwm=$(awk '/^VmHWM:/ {print $2}' /proc/$pid/status 2>/dev/null)
          [ -n "$vmhwm" ] && echo "$ts $comm $pid VmHWM=$vmhwm" >> "$SAMPLE_LOG"
        done
    sleep 0.08
  done
}

sample_loop & SAMPLER=$!
trap "kill $SAMPLER 2>/dev/null" EXIT

start_avail=$(awk '/^MemAvailable:/ {print $2}' /proc/meminfo)
command time -v cargo build --workspace > "$BUILD_LOG" 2>&1
sleep 0.1; kill $SAMPLER 2>/dev/null; wait $SAMPLER 2>/dev/null

peak_rustc=$(awk '$2=="rustc" {print $4}' "$SAMPLE_LOG" | sed 's/VmHWM=//' | sort -n | tail -1)
min_avail=$(awk '$2=="MemAvailable" {print $3}' "$SAMPLE_LOG" | sort -n | head -1)
committed=$(( start_avail - min_avail ))
echo "rustc VmHWM peak (kB): $peak_rustc" | tee "$SUMMARY_LOG"
echo "system memory committed (kB): $committed" | tee -a "$SUMMARY_LOG"
```

## Methodology

1. **Warm the pagecache** before measuring:

   ```bash
   cargo build --workspace && cargo clean
   ```

   Cold disk I/O makes the first measured run look much slower and its RSS
   smaller than the second run's, masking config changes. Cold and warm runs
   have differed by 13× in fs-input blocks.

2. **`cargo clean` before each measured build**. Clean explicitly before every
   measured run—both between configs and between back-to-back runs of the same
   config—so each measurement builds from a clean target directory rather than
   running an incremental no-op.

3. **Two back-to-back clean runs per config**. Single-run `MemAvailable` deltas
   are noisy. Run `cargo clean` before each measured build and compare the
   second reading from each config for stable per-rustc-peak deltas.

4. **Compare relative, not absolute**. Idle MemAvailable on the reference host
   varies 30-50 GiB with other host services' activity. Compare "system
   committed" only between configs measured close in time.

## Known result (2026-05-27)

Linux development workstation (2026-05-27), warm pagecache,
`cargo build --workspace` after `cargo clean`, mold linker + cranelift dev
backend (harbor-rs defaults):

| Config | rustc VmHWM peak | system committed | wall |
|---|---:|---:|---:|
| no dev-profile opts | 1.13 GB | ~4.1 GB | 7.4 s |
| dev-profile opts + `codegen-units = 32` | 1.15 GB | ~4.2 GB | 7.1 s |
| dev-profile opts only (current) | 1.13 GB | ~3.3 GB | 7.2 s |

Lessons:

- `codegen-units = 32` raised per-process rustc peak by ~1.5%
  without improving wall time for steampipe. This project leaves harbor-rs's
  `devCodegenUnits` parameter null.
- The debug-info cuts (`debug = "line-tables-only"`,
  `split-debuginfo = "unpacked"`, deps `debug = false`) hold
  per-process rustc peak flat while cutting system commitment by
  ~20%, the main reliability gain.
- The sampler did not observe ld.lld's peak at an 80 ms cadence. Measure rustc
  codegen, not linking, on this codebase.

After further dev profile tuning, rerun the script and compare against the
previous-best baseline, not absolute numbers from a different host or kernel.

## See also

- [VM resources](../configuration/vm-resources.md) — runtime memory budgets
  for steampipe-managed VMs. Measure with VmHWM, not RSS, there too.
- harbor-rs's `mkCargoConfig` `enableDevProfileOpts` and
  `devCodegenUnits` parameters — this project uses the upstream defaults.
