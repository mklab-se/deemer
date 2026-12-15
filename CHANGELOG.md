# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.6.0] - 2026-12-15

### Changed

- Ailloy 5.0.1. `deemer ai config` asks plain questions, one line at a time, instead of opening a
  full-screen dashboard
- Minimum supported Rust version is 1.89 (was 1.88), as Ailloy requires

## [0.5.0] - 2026-10-08

### Changed

- Config and cache now follow the XDG layout on macOS as well as Linux, the same as Ailloy and
  every MKLab tool: config in `$XDG_CONFIG_HOME/deemer` (default `~/.config/deemer`), cache (the
  update-check file) in `$XDG_CACHE_HOME/deemer` (default `~/.cache/deemer`). XDG variables are
  used only when they are absolute paths. Windows keeps `%APPDATA%\deemer` and
  `%LOCALAPPDATA%\deemer`. The new `paths` module in `deemer-core` is the single place that
  decides.
- macOS: the old locations under `~/Library` are no longer read and nothing is migrated. To keep
  an existing config, move it:
  `mkdir -p ~/.config && mv ~/Library/Application\ Support/deemer ~/.config/deemer`.
  The old cache can simply be deleted: `rm -rf ~/Library/Caches/deemer`.

## [0.4.2] - 2026-10-08

### Changed

- Report and console output no longer contain em-dashes: test headings read `### Test N: status`,
  the summary line reads `x/y passed, status: ...` (in the report and in the terminal), a missing
  exit code shows `n/a`, and output descriptions in the AI judge prompt are joined with a colon.

## [0.4.1] - 2026-10-07

### Changed

- YAML library: `serde_yaml` 0.9 (deprecated upstream) replaced by `serde_norway` 0.9.42, its
  maintained drop-in fork, chosen fleet-wide. No format change and no migration: results logs and
  the config file are written byte-for-byte as before (a new golden test pins the exact output).
- Ailloy 3.0.1, which also moves to `serde_norway`, so only one YAML stack is built.
- Docs, code comments, CLI help and error messages no longer contain em-dashes. Report and console
  output are unchanged.
- CI: a new `No em-dashes` step in the check job fails the build if U+2014 appears anywhere in the
  repository. All workflows already run on `ubuntu-latest`.

## [0.4.0] - 2026-10-07

### Changed

- Ailloy 2.2 -> 3.0 (breaking major upstream: adds the `eval` capability, the `typesafe`
  provider, and makes `Capability`/`ProviderKind`/`Task` `#[non_exhaustive]`). No code change was
  needed: deemer only requests `chat` (`deemer ai config` and `deemer ai status` still list just
  `chat`, so `eval` is not shown), and test judging goes through `Client::from_config`, which
  routes to the default chat node.
- Shared Ailloy config: once any tool built on Ailloy 3.0 (including this release) writes a
  `typesafe` node, the `eval` capability or a `defaults.eval` entry to
  `~/.config/ailloy/config.yaml`, tools still on Ailloy 2.x can no longer read that file. Upgrade
  every MKLab tool together.
- `cargo update`: tokio 1.53.2, thiserror 2.0.21, rustls-platform-verifier 0.7.1, uuid 1.27.0,
  and other compatible bumps. All other direct dependencies were already on their latest release.
- MSRV stays at 1.88: no direct dependency requires more (Ailloy 3.0 still declares 1.88).
- CI: the release workflow already matched the `rusty-tmpl` template (auditable binaries, one
  CycloneDX SBOM per target, current action majors), so no workflow change was needed.
- README: added a "What's new" link to the changelog under the badges.

## [0.3.0] - 2026-09-22

### Changed

- `reqwest` upgraded 0.12 → 0.13: the `rustls-tls-native-roots` feature is renamed `rustls`, and
  moves to `rustls-platform-verifier` (validates against the live OS trust store instead of a
  bundled CA list) with `aws-lc-rs` as the crypto provider (was `ring`). No API or behavior change
  for deemer's own surface.
- Ailloy 2.1 → 2.2 in lockstep, so both crates share the same reqwest/TLS stack instead of pulling
  `aws-lc-rs` and `ring` side by side.
- Building from source on Windows now needs [NASM](https://www.nasm.us/) and
  [CMake](https://cmake.org/) on `PATH` to compile `aws-lc-rs`'s optimized assembly routines; macOS
  and Linux need nothing extra. `cargo binstall` and Homebrew are unaffected (pre-built binaries).
  The release workflow's Windows build installs NASM via `ilammy/setup-nasm@v1`.

## [0.2.4] - 2026-09-22

### Changed

- Ailloy 2.1.1 → 2.1.2 (lockfile refresh + CI/release-process migration only, no API change) plus
  `cargo update` (serde 1.0.229, serde_json 1.0.151, hyper-rustls 0.27.10, and other compatible
  bumps).
- MSRV stays at 1.88; no direct dependency requires more (highest declared MSRV among direct
  dependencies is Ailloy's own 1.88).
- Release skill (`.claude/skills/release/SKILL.md`) updated to match the `rusty-tmpl` template:
  added the toolchain-update step and the post-tag workflow watch/verify step. README's "Releasing"
  section updated to match.

## [0.2.3] - 2026-09-16

### Changed

- Ailloy 2.1.0 → 2.1.1 (lockfile-only patch, no API change) plus `cargo update` (clap 4.6.7,
  clap_complete 4.6.11, rustls 0.23.45, quinn 0.11.12, and other compatible bumps).
- MSRV stays at 1.88 (set by Ailloy); no direct dependency requires more.
- CI/release workflows verified against the `rusty-tmpl` template: auditable binaries, per-target
  CycloneDX SBOMs and Node 24 action majors were already in place, so no workflow change.

## [0.2.2] - 2026-09-07

### Changed

- MSRV raised from 1.85 to 1.88 to match what Ailloy 2.x actually requires (`cargo install` on an
  older toolchain now fails with a clear message instead of compile errors).
- CI and release clippy run with `--all-targets` (tests are linted too), matching the template.

## [0.2.1] - 2026-09-07

### Changed

- Ailloy 2.0 → 2.1 (keyring 4, ratatui 0.30 config dashboard, hardened Azure CLI token parsing),
  plus `cargo update`.

## [0.2.0] - 2026-09-06

### Added

- **v2 test-suite format and the `deemer run` / `deemer check` commands.** `deemer run <suite.yml>`
  runs deterministic and AI-judged tests, writes a results log and a report (default or custom
  template), and exits `0`/`1`/`2` for CI. `deemer check <suite.yml>` validates a suite statically.
  Suite features: templating and log substitution, CEL `assert` expressions, `rate_limit`, AI prompt
  assembly with reply parsing/validation, and a `config_sha256` tying each results log to its suite.
  See `docs/test-suite-config.md`, `docs/test-results.md`, and `docs/samples/`.
- Running `deemer` without a subcommand now prints the banner and usage instead of `Hello world!`.
- Supply-chain transparency for release builds: binaries are built with `cargo auditable`
  (dependency list embedded in the executable, readable with `cargo audit bin` or `syft`), and
  a per-target CycloneDX 1.5 SBOM (`deemer-vX.Y.Z-<target>.cdx.json`) is attached to every
  GitHub release.

### Changed

- Dependencies upgraded to current majors: Ailloy 0.8 → 2.0, `colored` 2 → 3, `dirs` 6 → 7,
  `sha2` 0.10 → 0.11, plus `cargo update` across the lockfile. `reqwest` stays on 0.12 to share a
  single TLS stack with Ailloy.

## [0.1.0] - 2026-06-02

### Added

- Initial scaffold: Cargo workspace (`deemer` + `deemer-core`), clap-derive CLI with
  `-v`/`-q`/`--no-color` global flags, `Hello world!` default command, `ai` subcommand backed by
  Ailloy, shell completions, version banner, and a background crates.io update checker.
- GitHub Actions CI (check / test / clippy / fmt) and a release pipeline that builds cross-platform
  binaries, publishes to crates.io, and updates the Homebrew tap.
- `/release` skill for cutting versioned releases.

[0.2.2]: https://github.com/mklab-se/deemer/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/mklab-se/deemer/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/mklab-se/deemer/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/mklab-se/deemer/releases/tag/v0.1.0
