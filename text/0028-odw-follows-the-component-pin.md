# RFC 0028: odw follows the component's pin

- **Status:** Draft
- **Amends:** [RFC 0009](0009-odapkit.md) as amended by [RFC 0017](0017-naming-and-topology.md) (how `odw` chooses the tools checkout that runs a command)
- **Date:** 2027-01-01
- **Affected repositories:** tools (`workspace/dispatch`: the dispatcher; `core/docs/specs/command-standard.md` §3; `core/docs/specs/component-export.md`, `component.toml`; `workspace`'s `odw init`; every folder's `tools.toml` for the workspace-wide commands; `electronics/bin/odw-sch`), t1 (no call-site change; a `case/component.toml` that pins tools), rfcs (this RFC)

## Summary

A component records the tools release it consumes in `component.toml` (`[consumes] tools = "vX.Y.Z"`, [component export contract](https://github.com/opendap-project/tools/blob/main/core/docs/specs/component-export.md)). Today only the scripts that ask for that release get it: `odw` itself runs whatever the workspace's tools clone holds. With this RFC, the `odw` dispatcher finds the component a command runs in, and runs the tool from the tools release that component pins, read from the pinned worktree `<workspace>/.state/pins/tools@<tag>`. Outside a component, or in one that pins no tools, it runs the workspace's tools as today and says so on stderr. Commands that work across the whole workspace declare so in `tools.toml` and are never redirected.

## Motivation

- A component pins the releases it consumes so that its checks and outputs do not change when another repository moves (D-LIBS-PIN; the contract's rule 2: "a consumer reads another repository's export at the tag it records").
- `odw` discovers tools in the workspace roots' `tools.toml` (command standard §3), that is, in the workspace's tools clone at whatever commit it is on. The pin is honoured only by code that resolves it itself: `odw sch`, which hands the run to the pinned release's `odw-sch` (below), and the scripts that go through tools' `electronics/pcb/consumes.py` or t1's `board/hardware/consumes.py`.
- Every other call runs unpinned tools. An audit of t1 on 2027-01-01 found:
  - Pre-commit hooks that call `odw` from `PATH`: `odw req render` (six), `odw component validate` (board and case exports), `odw docs changelog` and `odw variant catalog`.
  - The four case builds, which call `odw mech interfere` through `shutil.which("odw")`.
  - Three board studies that call `odw stackup` and `odw sim batch`.
  - Two fab and flex scripts that took the workspace's `public/tools` in whatever state it was in. Their fix, which resolves the pin in the scripts, is a separate t1 change.
- The effect was seen on 2027-01-01. A t1 hook written for a tool new in tools v0.5.78 (`odw pcb panel`) failed with `unknown command panel`, because the workspace's tools clone was 29 commits behind. The same clone being ahead of a component's pin would have run checks the component never agreed to, silently.
- Fixing each call site repeats the resolution in every repository and misses the next one. The dispatcher is the one place every call goes through.

## Proposal

### 1. The component a command runs in

The dispatcher looks for `component.toml` in two places:

- **The path arguments.** For each argument that names an existing path inside the workspace, the nearest `component.toml` at or above it, stopping at the path's repository root. Two kinds of path never count:
  - a path under `<workspace>/.state/pins/`, since a pinned worktree is a release being read, not the component running;
  - when the current folder is inside one of the workspace's repositories, a path in another repository, such as another repository's export or a libs checkout.
- **The current folder.** The same search from the current folder, used only when no argument names such a path.

The outcome:

- One component found: that is the component.
- Several components that pin the same tools tag: that tag is used.
- Several components that pin different tags: the run stops with `component.ambiguous`, naming the components and their tags. A command that must span components declares itself workspace-wide (§4).
- No component: the command runs outside a component (§5).

A pre-commit hook runs from its repository's root and names its target (`odw req render board/docs/requirements/requirements.toml --check`), so the argument rule finds `board/component.toml`.

### 2. The pinned release

The tag is the component's `[consumes] tools`.

**Where the checkout comes from.** It is resolved the way `odw.workspace.pinned_checkout` resolves it today:

- the workspace's tools clone when its HEAD is the tag's commit;
- else the detached worktree `<workspace>/.state/pins/tools@<tag>`, made from that clone on first use.

Its error codes are kept, except `workspace.pin_mismatch`, which the dispatcher replaces with a notice (explicit overrides, below):

| Code | When | Fix the message names |
|---|---|---|
| `workspace.repo_not_found` | no tools clone | `odw init` |
| `workspace.pin_unknown` | the clone lacks the tag | `git -C <tools> fetch --tags` |

The dispatcher implements this in its own crate (`workspace/dispatch`), through its `Host` port, with the same rules and fixtures as the Python helper.

**How the tool runs.** The dispatcher reads the pinned checkout's own `tools.toml` files and runs the entry that declares the tool there, with:

- `ODAP_TOOLS_DIR` set to the pinned checkout;
- `ODAP_PINNED_TOOLS` set to the tag, so a tool that resolves the pin itself (`odw-sch`) sees it is already in the pinned release and does not hand over again.

**Nested calls.** The dispatcher applies the same rule to itself. When `ODAP_PINNED_TOOLS` is set and `ODAP_TOOLS_DIR` is a checkout at that tag, the pin is already resolved: a pinned tool that runs `odw` again is dispatched from that checkout, with no component search, no override notice and no second hand-over. `ODAP_TOOLS_DIR` without `ODAP_PINNED_TOOLS`, or at another commit, is a caller's override (below).

**Trust.** The pin only selects a tag of the workspace's own tools repository. A `component.toml` cannot name a path, a remote or another repository to run. The workspace stays `ODAP_WORKSPACE_DIR`, or the folder above the dispatcher that holds the manifest (command standard §3): the current folder still never chooses what runs.

**A tool the pinned release lacks.** The run stops with `tool.not_in_pin`, naming the tool, the component and the tag, with the fix "pin a tools release that has `odw <tool>`". It never falls back to the workspace's tools: a component that runs a tool records the release it runs.

**Explicit overrides:**

- **`ODAP_TOOLS_DIR` set by the caller.** It names the checkout to use, as command standard §3 already makes it the root outside a workspace. The dispatcher runs that checkout's tool and prints one notice: `odw: ODAP_TOOLS_DIR overrides the <component> pin <tag> (<checkout> at <describe>)`. It does not stop with `workspace.pin_mismatch`. A caller that sets it, such as a push helper that runs the hooks from the working clone, chose that checkout explicitly. `pinned_checkout` keeps its check for the Python scripts that call it.
- `ODAP_IGNORE_PINS=1` runs the workspace's tools for one command and prints a notice on every run. It is for developing tools against a component before a release exists. Hooks never set it.

### 3. Provisioning

**First use.** A pinned worktree is made on first use from the workspace's tools clone, as `pinned_checkout` does today. It needs the tag locally. Today `odw update` (`workspace/odw/clones.py`) runs `git fetch -q --no-recurse-submodules` only in a clone that is clean, on a branch and tracking an upstream. Git's default tag following then brings only the tags on the fetched history, and a dirty, detached or untracked clone is not fetched at all. This RFC changes `odw update` to run `git fetch --tags` in every clone before it decides whether to fast-forward. A fetch does not touch the work tree, so a dirty clone still gets its tags and keeps its changes. Where the tag is still missing, the error in §2 names the fix.

**`odw init` and `odw update`.** They provision ahead of use. After cloning or fast-forwarding, they read every `component.toml` in the workspace's roots and make the missing `.state/pins/tools@<tag>` and `.state/pins/libs@<tag>` worktrees, so the first hook run needs no network. `--json` lists what was made.

**The bootstrap case.** A new workspace runs `scripts/bootstrap.sh`, which clones tools and runs its `odw init`. Until then the dispatcher is the tools clone's own build, and no component is resolved. `odw init` runs workspace-wide (§4), so it is never redirected to a release that does not exist locally yet.

### 4. Workspace-wide commands opt out

A tool whose command spans the workspace declares `scope = "workspace"` in its `tools.toml` entry. The default is `scope = "component"`, and the command standard §3 gains the field. Such a tool always runs from the workspace's tools, with no notice. The proposed set:

- `init`, `update`, `status`, `sync`, `audit`, `manifest`, `rename`, `plan`, `crates` and `license` (the workspace folder's tools);
- `docs`, since `odw docs changelog` and `odw docs index` read several components and repositories;
- `req`, since `odw req prefixes` and `odw req refs` check IDs across every repository against the workspace's `id-prefixes.tsv`.

`odw component validate` and `odw component export` stay component-scoped: they check one component against the contract at the release it pins.

### 5. Outside a component

A command run where no `component.toml` is found runs the workspace's tools, as today. The same holds in a component that pins no tools. Either way it prints one line on stderr: `odw: no tools pin here (<reason>); running the workspace's tools at <describe>`. The line is not printed with `--json`, so machine output stays parseable, and the notice goes in the result's `warnings`.

`odw doctor` gains a rule, `component.no_tools_pin`, for a component in the workspace whose folder has tools calls in its hooks or scripts but no `[consumes] tools`.

### 6. What changes where

**tools:**

- `workspace/dispatch`: component resolution (§1), the pinned release and its errors (§2), and the notice (§5). Tested with fixture workspaces (a component at a tag, two components that disagree, none, a missing tag, a path under `.state/pins` or in another repository, a caller's `ODAP_TOOLS_DIR`, a nested call under `ODAP_PINNED_TOOLS`, and `ODAP_IGNORE_PINS`).
- `core/docs/specs/command-standard.md` §3: the resolution and the `scope` field.
- `core/docs/specs/component-export.md`: `[consumes] tools` is read by the dispatcher too.
- `odw init` and `odw update`: provisioning (§3).
- Every `tools.toml`: `scope = "workspace"` on the commands of §4.
- `electronics/bin/odw-sch`: it keeps its own hand-over for a caller that runs it without the dispatcher, and skips it when `ODAP_PINNED_TOOLS` names its own release.

**t1:**

- No call site changes: its hooks, case builds and studies follow the pin through the dispatcher.
- The case gets a `case/component.toml` that pins tools, so its builds follow a pin like the board's. It is a separate t1 change, needed whether or not this RFC is accepted.
- The scripts that already resolve the pin themselves (`board/hardware/consumes.py`, the faceplate flex's `pcb/env.py`) stay. They run without `odw`, under KiCad's Python.

**Other repositories** with a `component.toml` (`blackbird/emulator`, which pins `t1` only) change nothing until they pin tools.

### 7. Prior art: `odw sch`

`electronics/bin/odw-sch` already follows the pin of the component its target is in:

1. It resolves `ODAP_TOOLS_DIR` with `consumes.py repo-dir tools <target folder>`, which makes the pinned worktree on first use.
2. When that checkout is not its own, it execs the pinned release's `odw-sch` once.
3. It guards the hand-over with `ODAP_SCH_ENGINE`: a second hand-over stops with `engine.handover`.
4. A release without the tool stops with `engine.missing`, naming the first release that has it.

This RFC generalises the same behaviour to every command, in the dispatcher instead of in each tool.

## Alternatives

- **Fix each call site.** This is what the board and faceplate scripts do (`consumes.py`, `env.py`). It is needed where no `odw` runs (KiCad's Python), but it repeats the resolution in every repository and was missed in two fab scripts and every hook.
- **Pin the tools hooks by `rev` in `.pre-commit-config.yaml`.** This already covers the shared hooks that tools publishes (`.pre-commit-hooks.yaml`, pinned by tag). It does not cover `language: system` hooks, scripts and builds, and it would record a second tools version beside `component.toml`.
- **Keep the workspace's tools clone at the newest pin.** This fails as soon as two components pin different releases, and it moves the maintainers' working clone.

## Open questions

- Whether `scope` is declared per tool or per command. `odw req render` reads one component's requirements file, while `odw req prefixes` and `odw req refs` read the whole workspace. A per-tool scope makes all of `req` workspace-wide.
- Whether `odw init` should also provision pins of private components, or only those in the roots it cloned.
