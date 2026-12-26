# RFC 0024: Experience budgets, controls and status LED as records

- **Status:** Draft
- **Date:** 2026-12-26
- **Affected repositories:** t1 (`product`: the two specs become generated from records), blackbird (`opendap.device-description` gains a controls and status LED section; the status LED app and the input thresholds read it instead of restating the values), tools (`opendap.experience-budgets/v1` in `tools/schemas`; the verification tools read the budgets), rfcs (this RFC)

## Summary

The T1's experience budgets (T1-048) and its controls and status LED (T1-043, T1-044) are today two Markdown specs in `t1/product/docs/specs/`. Blackbird OS restates their values in its own code and data. This RFC turns both specs into **records**, in the sense of [RFC 0018](0018-digital-thread.md): data files with a published schema, owned by `t1/product`, whose tables in the specs are generated from them and checked. Blackbird OS and the verification tools then consume the records instead of copying them. The values do not change: every value moves as the specs state it today, Draft status included. How Blackbird OS consumes the records, and where the schemas live are proposed in §3 and left open for the maintainers.

## Motivation

- **Copies already exist.** The specs are the source, and Blackbird OS restates them by hand:
  - `blackbird/apps/statusled` holds the status LED's priority order, colours, patterns and pattern timings (breathing 2 s, slow blink 1 Hz, fast blink 4 Hz, single pulse 100 ms every 3 s) and the battery thresholds (15 %, 5 %), from controls spec §2.
  - `blackbird/ui/input/thresholds.toml` holds the press durations (long 500 ms, hold 2 s) and the double-press window (300 ms), from controls spec §1.1 and §1.3.
  - A change to a timing on the first prototype (controls spec §3 lists it as open) has to be made in each copy, and nothing fails when one is missed.
- **RFC 0018 asks for records.** Its rule 5 makes copies into references to the owner's record, and Markdown that restates a record is generated from it and checked (§1). These two specs are facts that other components read; they are not prose.
- **The budgets are measured by tools.** Every budget metric is measured by an automated test on the virtual T1 and, where it depends on hardware, on the device (TK-016, TK-017; experience budgets, Rule). A test that names a metric and reads its ideal, warning and hard limit from a record cannot drift from the spec; a test that copies the numbers can.
- **Software adapts to the hardware it runs on (SYS-040).** The status LED app already reads the LED itself from the device description (`indicators`, role `status`). The state table it shows is still compiled in. A record lets another device carry its own table, or the same one, without a change to the OS.

## Proposal

### 1. Two records in `t1/product`

| Record | Content | Generated from it |
|---|---|---|
| Experience budgets | One entry per metric: a stable id, its section (start-up and responsiveness, library scale, audio output, power, radio, endurance), the metric's text, its unit, ideal, warning and hard limit, its basis (requirement ids and sources) and its status (proposal or confirmed). Radio rows also carry their course (LOS, W1, W2, BODY, COEX). | Every table in `experience-budgets.md` |
| Controls and status LED | The press types and their durations (§1.1); the combinations with the device off and on (§1.2, §1.3), each with its result and reference; the LED patterns and their timings (§2.1); the base set by priority, with colour, pattern and IEC 60073 meaning (§2.2); the battery thresholds; the priority below which developer control is allowed; the single-colour fallback. | Every table in `controls-and-status-led.md` |

- The prose stays in the specs: the rules, the physical control design (§1.4), the open points. Only the tables are generated.
- Each record and its generated tables are checked by a `--check` in `t1`'s pre-commit, like the requirements (`requirements.toml` to `README.md`).
- Every value is moved as the spec states it today. The specs' Draft status moves with them, per entry where the spec marks it per row (a confirmed structure with proposed values, an **UNVERIFIED** PMIC timing).
- The metric ids and state ids are new. They are never renumbered, like requirement ids.

### 2. Consumers

- **Blackbird OS** reads the controls and status LED record instead of its copies (§3 and the first open question).
- **The verification tools** that run TK-016 and TK-017 name budget metrics by id and read their limits from the record; a result says which limit it met (`opendap.check-result/v1`).
- **Faceplates** that add controls keep reporting them through the faceplate interface. This RFC covers only the four body buttons and the status LED, as the spec does.

### 3. Schemas (proposed)

Each schema lives in the domain that owns its format, with good and bad fixtures and a spec section, changed together ([RFC 0018](0018-digital-thread.md) §3). The data stays in `t1/product` in both cases.

- **Controls and status LED:** a section of `opendap.device-description/v1` in Blackbird OS, with no new top-level schema. `t1` writes the T1's controls and status LED as that section of its device description, and Blackbird OS and the tools read the same record (SYS-040). A separate `opendap.controls/v1` under `blackbird/schemas` only if a field turns out that the device description cannot carry.
- **Experience budgets:** `opendap.experience-budgets/v1` in `tools/schemas`, a record like the requirements, read by checks. It moves to Blackbird OS only if the OS reads it at runtime.

### 4. Interfaces

The device description gains a section, so its new version is stated in Blackbird OS when the schema changes ([RFC 0019](0019-versioning-and-releases.md) §4). No other interface changes.

### 5. Order

1. The schemas and the two records, with the generated tables identical to today's text apart from formatting (`t1`).
2. Blackbird OS switches each copy to the record, one at a time, with its tests unchanged.
3. The verification tools read the budgets when TK-016 and TK-017 gain their runs.

## Alternatives

Options listed for the maintainers to judge; none is chosen here.

- Keep the two specs as Markdown, with the copies in Blackbird OS as they are.
- Blackbird OS owns the values (the input thresholds and the LED table as OS defaults), and the product specs refer to them.
- One record for both specs instead of two.

## Open questions

For the maintainers (Blackbird OS):

1. **How does the running OS get the LED table and the press timings?** The options (§3 proposes (a)):
   - (a) In the device description, beside `indicators`, so each device carries its table (SYS-040), with the T1's description generated from the record.
   - (b) Generated into the OS at build time from the tagged `t1` export, as `ui/input` generates `thresholds.rs` today.
   - (c) Read from the record installed with the device's hardware-support layer.
2. **Who owns the input thresholds?** `ui/input/thresholds.toml` holds values the controls spec states (long, hold, double press) next to values it does not (slop, edge zones, fling, repeat timings). Do the stated ones move to the product record, with the OS keeping the rest, or does the OS keep all of them as its defaults, adjustable (SYS-066), with the product record checked against them?
3. **The LED's colours.** The spec gives colour families (red, amber, green, blue, white); `statusled` holds RGB values for them. Are the RGB values the OS's, the device's (an LED's colour depends on the part), or the record's?
4. **The budget tests.** Do the tests that measure the budgets on the virtual T1 live with Blackbird OS (its tests) or with the tools (`odw verify`), reading the same record either way?

For the maintainers (tools and schemas):

1. **The schema homes of §3.** Proposed as above; confirmed with the first question.
2. **Names.** `opendap.experience-budgets/v1` for the budgets; for the controls, a section name in the device description.
