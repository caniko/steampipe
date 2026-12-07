# Stabilization and Hardening Backlog

Evidence-backed backlog of remaining stabilization and hardening items for
`steampipe` (`cluster-ctl`). Shipped items from the original May 2026 dossier
have been verified against `origin/trunk` (`4a65101`) and marked resolved
below; retired implementation plans are kept in Git history.

## Current Baseline

- **Workspace**: Cargo workspace ([Cargo.toml](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/Cargo.toml)) with root
  package `steampipe` (`0.1.0`, edition 2024, `rust-version = "1.88"`,
  `unsafe_code = "deny"`) plus workspace members `crates/cluster-guard-prompt`
  and `crates/mcp-layer`.
- **Hot-spot modules**:
  - [src/game/steam.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/game/steam.rs) (~4,677 lines)
  - [src/harness/runner.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/harness/runner.rs) (~3,401 lines)
  - [src/core/config.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/core/config.rs) (~3,129 lines)
  - [src/ui/cli.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/ui/cli.rs) (~3,070 lines)
  - [src/lib.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/lib.rs) (~2,646 lines)
  - [src/vm/preflight.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/vm/preflight.rs) (~1,296 lines)
  - [src/game/capture.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/game/capture.rs) (~1,188 lines)
  - [src/harness/history.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/harness/history.rs) (~930 lines)
  - [src/mcp/mod.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/mcp/mod.rs) (~605 lines)
- **Resolved since the initial dossier**:
  - **S2 (CI gate)**: GitHub Actions workflows committed under
    `.github/workflows/` (`ci-steampipe.yaml`, `ci-cluster-guard-prompt.yaml`,
    `ci-mcp-layer.yaml`, `pages.yaml`, `prebuild.yaml`, and crate publish
    workflows).
  - **S12 (committed `result` symlinks)**: removed and ignored via `/result`
    and `/result-*` in `.gitignore`.
  - **S15 (`crosvm` deprecation marker)**: `# REMOVE-AT-0.4` added to
    [nix/flake/overlay.nix](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/nix/flake/overlay.nix#L19).
  - **Prior plans retired**: `login-runner-ssh-fix`, `hypervisor-restructure`,
    `headless-steam-token-mint`, `steam-login-iced-overhaul`,
    `virtiofsd-supervisord-nonroot-findings`, and `hypervisor-patches-findings`
    are retired with durable guidance folded into stable docs. Two residual
    items from `steam-login-iced-overhaul` are tracked below (see **S17**):
    its zero-GUI-closure criterion for the packaged Nix `cluster-ctl`
    derivation is explicitly superseded by
    [nix/flake/packages.nix](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/nix/flake/packages.nix#L56-L64)
    wrapping `cluster-ctl` with `weston` and `cluster-guard-prompt` on `PATH`
    (only the Rust CLI binary's direct linkage stays GUI-free), and
    `SteamAction::Login`'s CLI help text still needs updating.

## Open Hardening Items

### S1 — Standalone CLI does not install a tracing subscriber (high impact, low effort)

[src/bin/cluster-ctl.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/bin/cluster-ctl.rs) does not initialize a
`tracing-subscriber` for standalone CLI invocations, even though
`tracing-subscriber` is a direct dependency in
[Cargo.toml](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/Cargo.toml).
In standalone CLI runs, every `tracing::warn!` call — including
memory-admission gate disengagement in
[src/core/admission.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/core/admission.rs#L59-L82) — is silently
dropped. (MCP `serve_stdio` in `crates/mcp-layer/src/lib.rs` already installs a
stderr subscriber; MCP log filtering or persistence is separate work.)

**Next action:** Initialize a `tracing_subscriber::fmt` subscriber for
standalone CLI invocations (writing to stderr) driven by `RUST_LOG`, and
document the env var in [Installation](../getting-started/installation.md).

### S3 — Supply-chain audit gate is not wired into CI or flake checks (medium impact, low effort; partial)

[nix/pre-commit.nix](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/nix/pre-commit.nix) defines a `cargo-audit` hook,
but `flake.nix` does not import it and the committed `.github/workflows/` files
do not run `cargo audit`.

**Next action:** Wire `cargo-audit` (or `cargo-deny`) into CI or `flake.nix`
checks and verify it runs on pull requests.

### S4 — Wildcard dependency on `memory-admission` (medium impact, low effort)

[Cargo.toml](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/Cargo.toml#L33) declares
`memory-admission = { version = "*", default-features = false, features = ["async"] }`.
`Cargo.lock` pins the resolved revision, but a wildcard makes the next
`cargo update` unbounded on the host-side OOM admission gate.

**Next action:** Pin `memory-admission` to an explicit caret version range.

### S5 — Implicit `project_root` `.expect(...)` calls in `src/lib.rs` (medium impact, low effort)

[src/lib.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/lib.rs) contains 15
`.expect("project root must exist for ...")` calls that rely on an implicit
contract with the earlier `run_async` match deciding whether to skip
project-root discovery. Adding a command that skips project-root detection
without updating every branch panics at runtime.

**Next action:** Replace those `.expect(...)` calls with a helper returning
`anyhow::Result<PathBuf>` or a typed `RequireProjectRoot` dispatch split.

### S6 — `src/lib.rs` dispatch size (medium impact, high effort)

[src/lib.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/lib.rs) (~2,646 lines) routes every CLI subcommand in
one file, creating a broad conflict surface for concurrent feature work.

**Next action:** Split subcommand dispatch into `src/ui/dispatch/` modules and
keep `run_async` as a thin router.

### S7 — `src/ui/cli.rs` size (low impact, high effort)

[src/ui/cli.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/ui/cli.rs) (~3,070 lines) holds the entire `clap`
derive tree and CLI parse tests in one file.

**Next action:** Split subcommand groups into submodules under `src/ui/cli/` if
churn justifies it (lower priority than S6).

### S8 — Plaintext `steam_pass` in `VmCredentials` (low impact, medium effort)

[src/core/credentials.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/core/credentials.rs#L8-L12) stores
`steam_pass: String` without `Zeroize` or a `Drop` wipe (`zeroize = "1"` is
already in [Cargo.toml](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/Cargo.toml#L58) for Steam Guard codes, but not
applied to `VmCredentials`).

**Next action:** Wrap `steam_pass` in `zeroize::Zeroizing<String>` (or
`secrecy::SecretString`) and wipe decrypted TOML buffers after parsing.

### S9 — `shell_escape` dual-role helper and call-site audit (low impact, low effort)

`shell_escape` in [src/game/steam.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/game/steam.rs#L3273) performs
POSIX single-quote escaping and is reused both for building remote shell
commands and as a redaction variant inside `redact_sensitive`. At least one
call site ([src/game/steam.rs:2641-2647](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/game/steam.rs#L2641-L2647))
passes its result outside a single-quoted argument.

**Next action:** Audit every `shell_escape` call site (including nested shell
invocations), rename the quoting helper to `single_quote_escape`, and separate
redaction from shell quoting.

### S10 — Direct `sh -c` and remote command string construction (low impact, medium effort)

`Command::new("sh")` appears directly in
[src/core/backend.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/core/backend.rs#L149),
[src/core/backend.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/core/backend.rs#L759),
[src/game/capture.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/game/capture.rs#L783), and
[src/ui/hooks.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/ui/hooks.rs#L45), and remote shell commands such as
[src/net/deploy.rs:51-81](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/net/deploy.rs#L51-L81) interpolate configured
paths directly. Quoting discipline across local `sh -c` and nested remote shell
calls still needs an audit.

**Next action:** Audit local and remote shell command builders (including
nested shell calls) and route `sh -c` invocations through a small documented
helper with a single audit point.

### S11 — Repository governance docs (low impact, low effort)

The repository has `LICENSE` (EUPL-1.2) and crate publish workflows, but no
`CHANGELOG.md`, `SECURITY.md`, or `CONTRIBUTING.md`.

**Next action:** Add concise `CHANGELOG.md`, `SECURITY.md`, and
`CONTRIBUTING.md` before cutting a public `0.2.0` release.

### S13 — Uncommented exact pin on `image-compare` (cosmetic, low effort)

[Cargo.toml](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/Cargo.toml#L32) pins `image-compare = "=0.4.2"` without a
comment explaining why the exact pin is required or when it can be relaxed.

**Next action:** Add a one-line comment documenting the pin rationale.

### S14 — Integration test coverage beyond CLI and MCP jobs (low impact, medium effort)

Integration tests currently cover standalone Steam CLI behavior
([tests/cli_steam_standalone.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/tests/cli_steam_standalone.rs)) and
MCP job lifecycle ([tests/mcp_jobs.rs](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/tests/mcp_jobs.rs)). Local
backend execution against a temporary `work_dir` and harness runner paths remain
unit-tested only.

**Next action:** Add a local-backend integration test using a temporary working
directory.

### S16 — Public library rustdoc pass (low impact, low effort)

`src/lib.rs` exports seven public modules by default (`core`, `game`,
`harness`, `mcp`, `net`, `ui`, `vm`; `fixture` is the eighth behind the
`fixture-tools` feature) and re-exports `Cli`, but public items lack a
systematic rustdoc pass.

**Next action:** Complete top-level and public-item rustdoc before publishing
`steampipe` to crates.io.

### S17 — Residual `steam-login-iced-overhaul` follow-up: CLI help string (low impact, low effort)

`SteamAction::Login` in
[src/ui/cli.rs:652-655](https://github.com/caniko/steampipe/blob/4a651010d4dc495a86e58b4a583dacb83120195e/src/ui/cli.rs#L652-L655) still describes
`cluster-ctl steam login` as an interactive VNC wizard rather than
credential-backed GUI login with manual VNC fallback.

**Next action:** Update the `SteamAction::Login` doc comment and any exact
CLI-help test assertions in `tests/cli_steam_standalone.rs`.

## Candidate Batches

| Batch | Items | Scope |
| --- | --- | --- |
| A — Low-risk cleanups | S1, S3, S4, S9, S13, S17 | Small independent commits |
| B — Dispatch & panic hardening | S5, S6, S7 | Typed project-root resolution, then module split |
| C — Secret & shell hardening | S8, S10, S14 | Zeroized credentials, shell-quoting audit, local-backend test |
| D — Public release readiness | S11, S16 | Governance docs and rustdoc pass |
