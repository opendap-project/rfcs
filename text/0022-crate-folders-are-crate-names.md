# RFC 0022: A crate's folder is its name

- **Status:** Implemented (2026-12-31). Accepted (2026-12-22, maintainer approval).
- **Date:** 2026-12-22
- **Affected repositories:** rfcs (amends RFC 0017 §3 and its Annex A), blackbird (the [Rust crate architecture](https://github.com/opendap-project/workspace/blob/main/docs/specs/rust-crate-architecture.md) §6, and the layout of `system/` and `emulator/`), host (`crates/` folds into the root), tools (the `odw` dispatch crate, the `odw crates` check and its shared hook)

## Summary

[RFC 0017](0017-naming-and-topology.md) names a Rust crate `<root>-<path joined by ->`: the name comes from the crate's position. The folders do not follow it. Crates sit in kind folders (`host/crates/`, `blackbird/system/crates/`, `tools/workspace/crates/`) under names that no longer match their packages (`blackbird/system/crates/opendap-forms` holds `blackbird-ui-forms`). This RFC makes the rule two-way and checkable. A crate's folder, relative to its Cargo workspace, is its name without the workspace's crate prefix, each `-` a folder level. A Cargo workspace declares that prefix. `odw crates check` and a shared pre-commit hook fail on any crate whose folder and name disagree. No crate is renamed; folders move.

## Motivation

- **Names from the hierarchy (RFC 0017 §1.1)** only hold if the hierarchy is the folders. A `crates/` level is a kind, like a `python/` or `docs/` folder at a root: it says what a thing is made of, not where it belongs.
- **Contexts hide in flat folders.** `blackbird/system/crates/` holds 16 crates of five contexts (apps, UI runtime, services, bus, device and platform), and the composer's model, core and adapters will add more. The [Rust crate architecture](https://github.com/opendap-project/workspace/blob/main/docs/specs/rust-crate-architecture.md) groups a context's layers as crates inside the context's folder; a flat `crates/` folder cannot show that.
- **Drift is silent.** Of the 29 crates in the public repositories on 2026-12-22, only one (`host/cli`, `opendap-host-cli`) sits at the folder its name gives; the other 28 sit under a `crates/` level, 20 of them under the old `odap-` and `opendap-` folder names, and nothing reports it.

## Proposal

### 1. The rule

1. Every Cargo workspace declares its crate prefix in its root manifest:

   ```toml
   [workspace.metadata.opendap]
   crate-prefix = "blackbird"
   ```

2. A member crate whose folder is `<path>` relative to the workspace root is named `<crate-prefix>-<path with / replaced by ->`; the crate at the workspace root itself is named `<crate-prefix>`.
3. Folders carry no kind level: no `crates/`, `packages/` or `libs/` between a context and its crates. A context's layers are folders inside it (`composer/model`, `composer/core`, `composer/adapters/smithay`, `composer/bin`), as the crate architecture's §2 layers already name them.
4. A repository holds one Cargo workspace per root where its crates build together (RFC 0017 §2); a second workspace needs a reason its README states, such as a different toolchain or target.

### 2. Prefixes

| Workspace | `crate-prefix` | Examples |
|---|---|---|
| `blackbird/` | `blackbird` | `ui/forms` → `blackbird-ui-forms`, `apps/player` → `blackbird-apps-player`, `emulator/viewer` → `blackbird-emulator-viewer` |
| `host/` | `opendap-host` | `cli` → `opendap-host-cli`, `model` → `opendap-host-model`, `transports/ssh` → `opendap-host-transports-ssh` |
| `tools/workspace/` | `odw` | `dispatch` → `odw-dispatch` |

The prefixes are the ones RFC 0017 §3 already gives these crates: `opendap-host` because crates.io is a flat namespace (§1.1), and `odw` because the maintainers' command has its own name (RFC 0009, the command standard).

### 3. The check

`odw crates check [ROOT]` (tools, `workspace/`) reads every tracked `Cargo.toml` of a repository and reports `opendap.check-result/v1`. It fails a Cargo workspace without a `crate-prefix`, a member whose folder and name disagree (with the folder the name implies), and a `crates/` level. The shared hook `crate-folders` runs it in every repository that holds Rust. `odw audit` counts the crates off their folder across the workspace.

### 4. What moves

| Repository | Now | After |
|---|---|---|
| host | `crates/{model,core,command,platform,transports/*}` | `model/`, `core/`, `command/`, `platform/`, `transports/*` beside `cli/` and `desktop/` |
| tools | `workspace/crates/odw-dispatch` | `workspace/dispatch` (a Cargo workspace at `workspace/`) |
| blackbird | `system/crates/<old name>`, `emulator/board/crates/…`, `emulator/viewer/crates/…`, three Cargo workspaces | the target layout: `composer/`, `services/<svc>/`, `platform/`, `bus/`, `device/`, `ui/<module>/`, `apps/<app>/`, `emulator/…`, `testing/inject`, one Cargo workspace at the root |

A consumer that depends on a crate by git (`blackbird/emulator/viewer` on the host crates) keeps working: Cargo finds a git dependency by its package name in the repository, not by its folder.

### 5. What this amends

| Document | Today | After this RFC |
|---|---|---|
| RFC 0017 §3, Rust crate | `<root>-<path joined by ->` | Unchanged, and two-way: the path is the folder (§1 here), the prefix is the workspace's `crate-prefix` |
| RFC 0017 Annex A, Repositories | `host` (`cli/`, `desktop/`, `crates/`) | `host` (`cli/`, `desktop/`, and the shared crates' folders) |
| Rust crate architecture §6 | Host-side crates live in `crates/` (`crates/model`, `crates/core`, `crates/platform`, `crates/transports/*`, `crates/command`) | They live at the host root (`model/`, `core/`, `platform/`, `transports/*`, `command/`), beside `cli/` |

## Alternatives

- **A `crates` root of its own,** shared by every surface. Rejected: crates are how a context is built, not a context. A separate root would split each context's model from its surfaces and add a cross-repository version bump to every change. The one crate set shared across roots today (the host crates, consumed by the emulator's viewer) has an owner, `host`, and is consumed by version.
- **Keep `crates/` folders and check only the names.** Rejected: the check would need a mapping from every folder to its name, which is the drift this RFC removes.
- **Rename the crates to match today's folders.** Rejected: the names are the ones RFC 0017 chose from the target hierarchy; the folders are what lags.

## Open questions

None.
