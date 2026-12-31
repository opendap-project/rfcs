# RFC 0024: Experience budgets, controls and status LED as records

- **Status:** Implemented (2026-12-31). Accepted (2026-12-31, maintainer approval).
- **Date:** 2026-12-31
- **Affected repositories:** t1 (`product`: two records with their schemas; the tables of the two specs are generated from them and checked), blackbird (`opendap.device-description/v1` gains two optional sections; the status LED app and the input thresholds read them instead of restating the values), tools (the verification tools read the budgets from t1's export), rfcs (this RFC)

## Summary

The T1's experience budgets (T1-048) and its controls and status LED (T1-043, T1-044) are today two Markdown specs in `t1/product/docs/specs/`. Blackbird OS restates their values in its own code and data. This RFC turns both specs into **records**, in the sense of [RFC 0018](0018-digital-thread.md): data files with a published schema, owned by `t1/product`, from which the specs' tables are generated and checked. Blackbird OS and the verification tools then consume the records through t1's export instead of copying them. The running OS reads the values from the device description, as it already reads the status LED itself. The values do not change: every value moves as the specs state it today, Draft status included.

## Motivation

- **Copies already exist.** The specs are the source, and Blackbird OS restates them by hand:
  - `blackbird/apps/statusled` holds the status LED's priority order, colours, patterns and pattern timings (breathing 2 s, slow blink 1 Hz, fast blink 4 Hz, single pulse 100 ms every 3 s) and the battery thresholds (15 %, 5 %), from controls spec §2.
  - `blackbird/ui/input/thresholds.toml` holds the press durations (long 500 ms, hold 2 s) and the double-press window (300 ms), from controls spec §1.1 and §1.3.
  - A change to a timing on the first prototype (controls spec §3 lists it as open) has to be made in each copy, and nothing fails when one is missed.
- **RFC 0018 asks for records.** Its rule 5 makes copies into references to the owner's record, and Markdown that restates a record is generated from it and checked (§4). These two specs are facts that other components read; they are not prose.
- **The budgets are measured by tools.** Every budget metric is measured by an automated test on the virtual T1 and, where it depends on hardware, on the device (TK-016, TK-017; experience budgets, Rule). A test that names a metric and reads its ideal, warning and hard limit from a record cannot drift from the spec; a test that copies the numbers can.
- **Software adapts to the hardware it runs on (SYS-040).** The status LED app already reads the LED itself from the device description (`indicators`, role `status`). The state table it shows is still compiled in. Carried by the device description, another device can bring its own table, or the same one, without a change to the OS.

## Proposal

### 1. Two records in `t1/product`

| Record | Schema | Content | Generated from it |
|---|---|---|---|
| Experience budgets | `opendap.experience-budgets/v1` | The sections (start-up and responsiveness, library scale, audio output, power, radio, endurance). One entry per metric: a stable id, its section, the metric's text, its ideal, warning and hard limit as the spec writes them and, where a limit is a plain number, the same limit as a number with its unit and direction, and its basis (requirement ids and sources). Radio rows that name a course carry it (LOS, W1, W2, BODY, COEX). | Every table in `experience-budgets.md` |
| Controls and status LED | `opendap.controls-and-status-led/v1` | The press types and their durations (§1.1); the combinations with the device off and on (§1.2, §1.3), each with its result and reference; the LED patterns and their timings (§2.1); the base set by priority, with colour, pattern and IEC 60073 meaning (§2.2); the battery thresholds; the highest priority developer control cannot override. | Every table in `controls-and-status-led.md` |

- The prose stays in the specs: the rules, the physical control design (§1.4), the open points. Only the tables are generated, between the markers of RFC 0018 §4.
- Each record and its generated tables are checked by a `check` in `t1`'s pre-commit, like the requirements (`requirements.toml` to `README.md`) and the faceplate interface (`interfaces/faceplate/` to the faceplate interface spec).
- Every value is moved as the spec states it today, and the specs' status moves with them: each record carries its spec's status (Draft, values proposed), and a value the spec marks **UNVERIFIED** keeps the mark in its text.
- The metric ids and state ids are new. They are never renumbered, like requirement ids.

### 2. Schemas

Both schemas are JSON Schema 2020-12 files in `t1/product`, beside the records, with good and bad fixtures, changed together with the spec section that describes them ([RFC 0018](0018-digital-thread.md) §3). The product owns these facts and so their format, as `hats/standard` owns the HAT interface schemas beside its data. A whole generated reference of both records goes in `t1/product/docs/reference/` (RFC 0018 §4 rule 3).

### 3. Consumers

- **Blackbird OS** reads the values at run time from the device description. `opendap.device-description/v1` gains two optional sections, in Blackbird OS's format and spec:
  - `presses`: the press durations the device states (long, hold, double press);
  - `status_led`: the patterns, the base set by priority, the battery thresholds and the highest priority developer control cannot override.

  The T1's description carries both, generated from the t1 record, as its other sections are written from the product's data. A description without them keeps today's values, which stay the OS's defaults. The other input thresholds (slop, edge zones, fling, repeat timings) are the OS's own and stay in `ui/input/thresholds.toml`, adjustable (SYS-066). The RGB value of each colour family depends on the LED part, so it belongs to the device: an optional field of `indicators`, with `statusled`'s values as the defaults.
- **The verification tools** that run TK-016 and TK-017 (`odw verify`) name budget metrics by id and read their limits from t1's tagged export; a result says which limit it met (`opendap.check-result/v1`). The tests live with the tools, which TK-016 and TK-017 belong to.
- **Faceplates** that add controls keep reporting them through the faceplate interface. This RFC covers only the four body buttons and the status LED, as the spec does.

### 4. Interfaces

- `opendap.experience-budgets/v1` and `opendap.controls-and-status-led/v1` are new, published in t1's export.
- `opendap.device-description/v1` gains optional sections and an optional `indicators` field; adding optional keys keeps the version ([RFC 0018](0018-digital-thread.md) §3), and Blackbird OS states the change in its spec ([RFC 0019](0019-versioning-and-releases.md) §4).
- No other interface changes.

### 5. Order

1. The two records and their schemas, with the generated tables identical to today's text (`t1`).
2. Blackbird OS adds the two sections and the `indicators` field to the device description, then switches each copy to it, one at a time, with its tests unchanged.
3. The verification tools read the budgets when TK-016 and TK-017 gain their runs.

## Alternatives

- **Keep the two specs as Markdown, with the copies in Blackbird OS.** Not chosen: it is the drift the motivation describes, and RFC 0018 rule 5 rules it out.
- **Blackbird OS owns the values, and the product specs refer to them.** Not chosen: the press types and the LED code are product requirements (T1-043, T1-044) and are confirmed on the T1's prototypes; the OS keeps them as defaults for devices that state none.
- **One record for both specs.** Not chosen: the budgets are read by checks and the verification tools, the controls and LED by the OS through the device description; one record would tie two readers and two rates of change together.
- **Blackbird OS generates the values at build time from t1's export**, as `ui/input` generates `thresholds.rs`. Not chosen: the OS would compile in one device's values, against SYS-040; through the device description each device carries its own.
- **Blackbird OS reads the t1 record itself, installed with the T1's hardware-support layer.** Not chosen: the OS would read a format owned by one device; the device description is already the one place it reads hardware facts from (`blackbird_device::locate`).
- **The schemas in `tools/schemas`.** Not chosen: the tools read the budgets but do not own them; the format stays with its owner (RFC 0018 §3).

## Open questions

None. The values themselves stay open where the specs say so (controls spec §3; experience budgets, Status).
