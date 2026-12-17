# Plan: Fix Stale `huggingface` Feature References

**Status**: PLAN — awaiting ACT gate
**Branch**: `dev-feat`
**SEVDAP Mode**: DEEP/PLAN

## Problem Statement

In commit `7abc651` (v2.2, 2026-06-07), the `huggingface` feature was removed from `Cargo.toml`. The feature was backed by `src/engine/huggingface.rs` (a Python-subprocess bridge) and `src/engine/mlx.rs` (Apple MLX stub). Both were deleted (~1,600 lines). The CI workflows were cleaned in `d139018` (same day). **However, the Makefile and root `Dockerfile` were never updated** — they still reference `--features huggingface`, making `make test`, `make test-quick`, and `docker build -f Dockerfile .` fail with `error: package does not seem to have features named "huggingface"`.

A comprehensive `git grep` reveals the problem is broader: stale `huggingface` feature references exist across **build artifacts**, **scripts**, **docs**, **copilot instructions**, and **source code cfg gates**.

## Inventory of Affected Files (git grep at HEAD on dev-feat)

### Category A — Build/test commands that FAIL (Ship-It: Critical)

| File | Line | Current (broken) | Fix |
|---|---|---|---|
| `Makefile` L22 | `cargo test --lib --features llama ppt ...` | `--features llama` is an empty stub (harmless); `ppt` is a test filter. But PPT tests are cfg-gated on `any(feature="airframe", feature="huggingface")` — with only `llama` (no airframe), they won't compile. | Use `--features airframe` for PPT step (requires GPU) or restructure to skip PPT on CPU-only |
| `Makefile` L24 | `cargo test property_tests --no-default-features --features huggingface ...` | `huggingface` deleted from Cargo.toml | **FAIL** — Replace with `--features fast` |
| `Makefile` L26 | `cargo test --lib --no-default-features --features huggingface ...` | Same | **FAIL** — Replace with `--features fast` |
| `Makefile` L34 | `cargo test --lib --features huggingface` | Same | **FAIL** — Replace with `--features fast` |
| `Dockerfile` L19 | `cargo build --release --features airframe,huggingface` | `huggingface` deleted | **FAIL** — Replace with `--features airframe` |

**Note**: `make build` and `make lint` use `--all-features`, which does NOT include `huggingface` (it was removed from Cargo.toml). These targets currently work fine — no change needed.

### Category B — Scripts that FAIL (Ship-It: Critical)

| File | Lines | Current | Fix |
|---|---|---|---|
| `scripts/dev-test.sh` L31,44,56,132 | `--features huggingface` | Replace with `--features fast` |
| `scripts/run-regression-tests.sh` L33,65,198 | `--features huggingface` / `--features airframe,huggingface` | Replace with `--features fast` / `--features airframe` |
| `scripts/run-regression-tests-auto.sh` L27 | `--features airframe,huggingface` | Replace with `--features airframe` |
| `scripts/coverage.sh` L36,40 | `--features huggingface` | Replace with `--features fast` |
| `scripts/dry-run-release.sh` L75,139,185 | `--features huggingface` | Replace with `--features airframe` (release builds) and remove `huggingface,llama,mlx` from doc build |
| `scripts/install-hooks.sh` L34,44,46,54,56,109 | `--features huggingface` / `--no-default-features --features huggingface` | Replace with `--features fast` / `--features airframe` |
| `scripts/validate-release.ps1` L15 | `--features huggingface` | Replace with `--features airframe` |

### Category C — Source code cfg gates (Ship-It: High)

| File | Lines | Current | Fix |
|---|---|---|---|
| `src/tests/ppt_contracts.rs` L8,137,273 | `#[cfg(all(test, any(feature = "airframe", feature = "huggingface")))]` | `huggingface` feature doesn't exist | Simplify to `#[cfg(all(test, feature = "airframe"))]` (tests only run when airframe is compiled; `fast` builds skip them) |
| `src/main.rs` L536 | `"this build uses the huggingface engine"` string | Misleading message when airframe is disabled | Change to `"this build is CPU-only (no GPU engine)"` |

**Note**: The `any(feature="airframe", feature="huggingface")` gate is technically harmless (huggingface is not a real feature so `any` resolves to airframe-only), but it is misleading and should be cleaned up.

### Category D — Docs/Instructions (Ship-It: Medium)

| File | Lines | Issue |
|---|---|---|
| `.github/copilot-instructions.md` L19-25 | Documents `huggingface`, `mlx`, `full`, `gpu` as feature flags | Stale — update to match current Cargo.toml |
| `DEVELOPERS.md` L117, L162 | `cargo test --features airframe,huggingface` and Docker build | Replace with `--features airframe` |
| `README.md` L132,135 | `cargo test --features airframe,huggingface` and `--features huggingface` | Replace with `--features airframe` and `--features fast` |
| `CHANGELOG.md` | Historical entries referencing huggingface | **DO NOT EDIT** — historical record is accurate |
| `RELEASE_GATES_CHECKLIST.md` | Multiple `--features huggingface` refs | Update to `--features airframe` / `--features fast` |
| `docs/ppt-invariant-testing.md` L154,157 | `--features "huggingface"` | Replace with `--features airframe` |
| `docs/CROSS_COMPILATION.md` L18,25 | `--features huggingface` | Replace with `--features fast` for cross-compilation |
| `docs/REGRESSION_TESTING.md` L59,62,65 | `--features huggingface` / `--features airframe,huggingface` | Replace with `--features airframe` / `--features fast` |
| `docs/MIGRATION_v2.md` L153 | "huggingface engine" terminology | Update wording (CPU-only build, not "huggingface engine") |

### Category E — Template files (Ship-It: Medium)

| File | Line | Issue |
|---|---|---|
| `templates/docker/Dockerfile` L22 | `--features "huggingface,llama,mlx"` | Replace with `--features airframe` |
| `templates/integration_template.md` L32 | `features: ["huggingface", "llama"]` | Replace with `features: ["airframe"]` |
| `deploy/Dockerfile` | Already clean (commit `b6f3670`) | **No action needed** |

### Category F — HF.co URLs (NO ACTION — not feature gates)

Files like `README.md`, `docs/SUPPORTED_MODELS.md` link to `huggingface.co` model download URLs. These are **not** feature references — they link to the HuggingFace Hub as a model hosting platform. Leave these unchanged.

## Ship-It Filter Analysis

| Category | Filter | Rationale |
|---|---|---|
| A (Makefile/Dockerfile) | 🔴 **MUST FIX** | Build commands fail — blocks all dev |
| B (Scripts) | 🔴 **MUST FIX** | Scripts fail when executed |
| C (Source cfg) | 🟡 **SHOULD FIX** | `any(feature="airframe", feature="huggingface")` is harmless but misleading; `src/main.rs:536` string is misleading user-facing text |
| D (Docs) | 🟡 **SHOULD FIX** | Misleads developers and users |
| E (Templates) | 🟡 **SHOULD FIX** | Generated templates produce broken Dockerfiles |
| F (HF.co URLs) | 🟢 **NO ACTION** | Unrelated to the feature gate |

## Implementation Steps (in priority order)

1. **Category A** — Fix `Makefile` (4 lines) and root `Dockerfile` (1 line)
2. **Category B** — Fix 7 scripts (replace `huggingface` → `fast` for tests, `airframe` for releases)
3. **Category C** — Fix `src/tests/ppt_contracts.rs` cfg gates (3 lines) and `src/main.rs` user-facing string (1 line)
4. **Category E** — Fix `templates/docker/Dockerfile` and `templates/integration_template.md`
5. **Category D** — Fix docs and instructions

## Risks

- **`make build` and `make lint`** use `--all-features` which does NOT include the removed `huggingface` feature (it includes `airframe`, `fast`, `coverage`, `llama`, etc.). These currently work and need **no changes**.
- **`Makefile` L22** (`--features llama ppt`): The `llama` stub is harmless but the PPT tests won't run because the cfg gate on `ppt_contracts.rs` requires `airframe` or `huggingface`. With only `llama` enabled, the test module is excluded. Fix: use `--features airframe` for the PPT step (requires GPU hardware) or accept that PPT tests only run with GPU builds.
- **`make test` structure**: The current `test` target mixes PPT (needs airframe/GPU), property tests (CPU-safe), and unit tests (CPU-safe). After fix, the PPT step should use `--features airframe` and the other steps should use `--features fast`. On CPU-only machines, only the property + unit test steps will run.

## Verification Plan

1. `cargo check --no-default-features --features fast` succeeds (CI-equivalent)
2. `cargo check --features airframe` succeeds (GPU integration check)
3. `make lint` succeeds — `cargo clippy --all-features -- -D warnings`
4. `make test-quick` succeeds after fix — `cargo test --lib --features fast`
5. Root `Dockerfile` builds: `docker build -f Dockerfile .` (or at minimum `docker buildx build --check`)
6. `git grep -- 'features.*huggingface'` returns nothing in Cargo.toml (confirmed feature removed)
7. `git grep "huggingface"` in build/test scripts returns only HF.co URL strings and path references, no feature gates

## Edge Cases

- `CHANGELOG.md` entries are historical — do NOT modify. They accurately describe what happened in each release.
- `README.md` L67 mentions SafeTensors support — keep as-is (it's about file format, not feature gate).
- `src/auto_discovery/mod.rs` and `src/discovery.rs` reference `.cache/huggingface/hub` as a filesystem path — correct, leave unchanged.
- `src/tests/ppt_contracts.rs` test at L73 calls `assert_backend_selection_valid("model.safetensors", "huggingface")` — this is a test *value* (backend name string), not a feature gate. Leave unchanged.
