# RFC 0023: Flex circuits in the hardware harness

- **Status:** Accepted (2026-12-22, maintainer approval).
- **Date:** 2026-12-22
- **Affected repositories:** libs (the craft standard gains a flex section and the flex layer roles; flex rule sets, shared flex stack-ups, FPC-tail footprints, a flex KiCad template), tools (`odw craft`, `odw stackup`, the fab package, `odw render`, the component export contract and its schema, a fold command), t1 (the touch, classic and cassette faceplate flexes and the HAT flat cable adopt the roles, the stack-up format and the outputs; `board/sim/flex-impedance` moves into `odw stackup`), hats (exports re-validated against the contract), claude-plugins (the `/opendap:fab-package` and `/opendap:export` procedures), rfcs (amends [RFC 0021](0021-committed-visual-outputs.md) §3)

## Summary

A flex circuit (flexible printed circuit, rigid-flex) goes through the same harness as a rigid board: rules composed and checked, craft levels, impedance from the stack-up file, a fab package, committed visual outputs and a component export. Four things every tool must read the same way are fixed here: the **flex layer roles** (stiffeners, bend zones and bend lines, coverlay), the **stack-up format for flex**, the **flex fab and visual outputs**, and the **folded state** in the component export contract. Compliance with every mandatory regime where the T1 is declared (T1-071) is a release goal for every flex: prototypes may run ahead of it, a release may not.

## Motivation

- **Three flexes are in design and more follow.** The touch faceplate flex ([faceplate flex spec](https://github.com/opendap-project/t1/blob/main/faceplates/touch/docs/specs/faceplate-flex.md)), the HAT flat cable ([spec](https://github.com/opendap-project/t1/blob/main/board/docs/specs/hat-flat-cable.md), board ADR 0002), and the classic and cassette faceplates after them. Their bend, stiffener and coverlay rules (FFX-25 to FFX-33, HFC-18 to HFC-26) are text that only a review checks: no tool can see a stiffener or a bend zone, because nothing says on which layer they are drawn.
- **Each product reinvents the same parts.** Each flex copies the fab's standard stack-up by hand; the FPC tail that mates the faceplate connector is transcribed from the connector catalogue into a spec instead of a generated footprint; the impedance, loss and coupling of both flexes come partly from a solver kept in the board repository, which the faceplate spec reaches into.
- **The outputs treat a flex as a rigid board.** The fab package has no stiffener, coverlay or bend drawing; the committed outputs ([RFC 0021](0021-committed-visual-outputs.md) §3) plot copper, silkscreen and fabrication layers only; the component export ([contract](https://github.com/opendap-project/tools/blob/main/core/docs/specs/component-export.md)) has one shape per file, while a flex is made flat and assembled folded.
- **Product rules apply to flex as to the board:** limits visible with their margins (BRD-049), the quality levels of [RFC 0010](0010-quality-levels.md), and the compliance requirements T1-071 (every mandatory regime where the T1 is declared, Q3) and T1-082 (RoHS, REACH and Proposition 65 declaration per BOM line, Q3).

## Proposal

### 1. Flex layer roles (libs, craft standard)

The craft standard gains a flex section. It fixes, for every OpenDAP flex and rigid-flex board:

1. **Stiffeners:** one user layer per stiffener material and side (polyimide, FR-4, stainless steel), the outline drawn as a closed shape; the thickness is a field on the shape and in the fab notes' stiffener table.
2. **Bend zones:** rule areas named `BEND*`, carrying the inside radius, the angle and the type (static or dynamic) as fields; **bend lines** on one user layer, inside their zone.
3. **Coverlay:** drawn on the solder-mask layers, as today; a fine-pitch row takes one opening per row.
4. **Rule areas** named `STIFF*` mark where parts may sit; DRC and `odw craft check` read `BEND*` and `STIFF*` by name.
5. `<project>.craft.toml` declares `process = "rigid" | "flex" | "rigid-flex"`; the flex rules apply when it is not `rigid`.

The exact user-layer numbers are fixed in the craft standard and in the flex KiCad template, so every tool reads one table.

### 2. Craft rules for flex (libs)

Flex craft rules (`CRAFT-2nn`, with their RFC 0010 levels and enforcement kinds) cover: bend radius against the stack thickness in the zone; no via, pad, width change or direction change in a bend zone and its margin; traces crossing a bend at right angles; no conductor over another on adjacent layers in a bend; teardrops on at every pad and via junction; anchors on single-sided pads; stiffener edges clear of bends; parts only on stiffened areas; outline inside corners radiused, with tear stops at slits; the FPC tail outline and contacts from the connector catalogue. A flex craft DRC set with its generated test board carries what DRC can check; `odw craft check` carries the rest. Values that rest on IPC-2223 or IPC-6013 stay **UNVERIFIED** until those standards are read.

### 3. Stack-up format for flex (tools; files in libs and t1)

The stack-up file (`version = 2`) gains layer types `coverlay`, `adhesive` and `shield` (EMI film), a model of how the coverlay fills between traces, a hatched reference plane with a stated correction model, and **zones**, so a rigid-flex board has one stack per zone with the flex layers running through. `odw stackup` adds the conductor-loss, coupling and conductor-sizing results the flexes take from the board-local solver today, with that solver's cases as fixtures; `t1 board/sim/flex-impedance` then retires. Version 1 files stay valid. libs keeps the prototype fab's standard flex stack-ups (adhesive and adhesiveless, 1, 2 and 4 layers) as shared files, each material line with its flame class and declaration reference (T1-082).

### 4. Flex fab outputs (tools, claude-plugins)

The fab package, for a board whose `process` is not `rigid`, adds: a Gerber per stiffener layer, the coverlay as the mask layers, a **bend drawing** (bend lines, radius, angle, direction, static or dynamic) and a check that the fabrication notes carry the flex items (material, adhesive or adhesiveless, stiffener table, thickness at a connector tail, the performance class once set). The output names stay the ones the `no-fab-outputs` hook already ignores. The `/opendap:fab-package` procedure gains the flex steps.

### 5. Visual outputs (amends RFC 0021 §3)

A `kicad-pcb` source whose project declares a flex process adds the stiffener, bend and coverlay layers to its default `layers`, and may add a `folded` view rendered from the folded model (§6). Determinism, stamps and size limits of RFC 0021 apply unchanged.

### 6. Folded state in the component export contract (tools; t1 and hats re-validate)

Each mechanics and render file in `component.yaml` may carry `state: flat | folded` (default `flat`), and a flex component lists its bends (`bends`: line, inside radius, angle, order). A fold command produces the folded STEP and glTF from the flat board and its bend lines. Both fields are optional, so this is a minor version of the contract: an export written for the current contract stays valid.

### 7. Compliance

Every flex spec carries, before a release (not before a prototype): its IPC-6013 performance class and acceptance; the flame class and the RoHS and REACH declaration of each material line (polyimide base, coverlay, adhesive, stiffener, film, tape); for a flex that carries fast signals (the faceplate's DSI), an emission budget, its ground return and its film or shield option with the impedance it gives; for a faceplate, its discharge paths to faceplate ground and the frame ([faceplate interface](https://github.com/opendap-project/t1/blob/main/product/docs/specs/faceplate-interface.md) §2.4, FI-S01 to FI-S03). The design review and the compliance checks gain the matching items.

### 8. Repository changes

| Repository | Change |
|---|---|
| libs | Craft standard flex section (§1, §2); flex craft DRC set; flex rule set v2 and a rigid-flex set; shared flex stack-ups (§3); generated FH12 and DF40 plug parts and an FPC-tail footprint kind; flex KiCad template; theme colours for the flex layers |
| tools | `odw craft` flex rules; stack-up format v2 and its commands; fab package flex mode; `odw render` flex layers and folded view; contract and schema fields (§6) and the fold command |
| t1 | Faceplate flex and HAT flat cable restated against the roles, rule files and net classes per flex, flex test and coupons, compliance sections (§7); `board/sim/flex-impedance` retired |
| hats | Exports re-validated; any HAT flex follows this RFC |
| claude-plugins | `/opendap:fab-package` and `/opendap:export` procedures |
| rfcs | RFC 0021 names this RFC in an **Amended by** line |

## Alternatives

- **Per-product conventions** (today's state): each flex spec names its own layers. Rejected: no shared tool can read them, and each flex repeats the work.
- **One flex tool for everything** (a separate command for checks, outputs and folding). Rejected for checks and outputs, which belong in the craft check, the fab package and the render tool that already serve rigid boards; kept for the fold only.
- **Waiting for native flex features in KiCad** (stiffener layers, rigid-flex zones). Rejected: the products need the harness now; the roles map onto native features when they exist.
- **Several smaller RFCs.** Rejected: the layer roles are read by every other part, so they are decided once, with the parts that read them.

## Open questions

1. **IPC-2223 and IPC-6013.** The flex craft values and the performance classes depend on them; whether the project buys them is the maintainers' decision. Until then those values stay **UNVERIFIED**.
2. **Hatched reference planes.** Which correction model the stack-up tool uses, and the coupon that validates it.
3. **A second flex fab** offering controlled impedance and rigid-flex.
4. **Flying probe on flex:** how a flex is held (carrier, vacuum fixture) for test.
5. **Static or dynamic** classification of each product flex, and the bend-life target of a dynamic one.
