# RFC 0025: The T1 HAT mount as a T1 interface

- **Status:** Implemented (2026-12-31). Accepted (2026-12-31, maintainer approval).
- **Date:** 2026-12-31
- **Affected repositories:** t1 (`interfaces/`: a new interface, `hat-mount`, with its data and checks; the board's HAT flat cable spec and the main board generator read it), hats (`standard/`: interface v2 §5.1, §5.2, §9.2 and §11 lose what only the T1 implements; `power.toml` and its schema lose the `t1_flat_cable_contacts` fields), rfcs (this RFC)

## Summary

HAT interface v2 is the standard every device and every HAT meets: the pogo field on the device-side piece, one USB port, power under USB PD. Three parts of its specification describe the T1 rather than the standard: the DF40 flat cable that takes the port from the T1 main board to the piece (§9.2), the T1's own power capabilities on the port (the T1 bullet of §5.2), and the DF40 contact counts in the contact ratings (§5.1, `power.toml`). This RFC moves them to the t1 repository as a T1 interface, `hat-mount`, held as data in `t1/interfaces/hat-mount/` like the faceplate interface. The hat standard keeps the device-agnostic pogo field and links to the T1 as the first implementation. The values do not change.

## Motivation

- **The standard is hardware-agnostic (HCS-021).** It shall not depend on the board behind the device side and shall stay valid if the device's board changes completely. A contact allocation on the T1's flat-cable connector, the T1's sink capabilities and the parts behind them are the T1's board; a second device would carry its own, and none of it binds a HAT.
- **The owner is the T1.** The DF40 allocation is used by the T1 main board generator (`blocks_usb.py`, the receptacle's contact map), the board's [HAT flat cable](https://github.com/opendap-project/t1/blob/main/board/docs/specs/hat-flat-cable.md) spec and BOM line 66. Today the generator restates §9.2 by hand, and nothing fails when one of them changes and the other does not.
- **Its citation is fragile.** §5.2 justifies "accepts 5 V only from a HAT" with "board BOM v1, lines 41, 45, 65". BOM line numbers belong to one revision of another repository's document; a reordered BOM changes what they point to. The parts themselves have stable keys: the library part key (`<maker>/<MPN>`) and the libs manifest id of the datasheet the value comes from.
- **RFC 0018 asks for records, RFC 0019 for one owner per interface.** The faceplate interface is the pattern: `interface.toml` (`opendap.interface/v1`) and a contact map, rendered into the specs and checked, read by the generator.

## Proposal

### 1. `t1/interfaces/hat-mount/`

| File | Schema | Content |
|---|---|---|
| `interface.toml` | `opendap.interface/v1` | id `hat-mount`, name "T1 HAT mount", owner t1, revision 1 (Draft); the interface it carries (hats `standard/` interface `hat-v2`, revision 2.0); the connector (Hirose DF40C-50DS-0.4V(51) at the board and at the piece, DF40C-50DP-0.4V(51) on the cable, 50 contacts at 0.4 mm, numbering per the Hirose drawing, **UNVERIFIED**); its implementations: the main board (body side) and the device-side piece |
| `contacts.toml` | `opendap.interface-contacts/v1` | The 50 contacts with line and group as §9.2 has them: 1, 2, 49, 50 metal fittings; `VBUS` on 3–31 odd, `GND` on 4–32 even and on 33, 39, 42, 45, 48; `CC` 34; `SSTX±` 35/37; `SSRX±` 41/43; `D±` 44/46; 36, 38, 40, 47 spare |
| `power.toml` | `opendap.t1.hat-port-power/v1` (new, in t1) | The T1's capabilities on the HAT port: what it sources (5 V at Default and 1.5 A, the 5 V budget shared with the main USB-C, never 3.0 A or above 5 V), what it sinks (vSafe5V only, up to 3.0 A within its input limit), and each limit behind "5 V only" with its value and the part that sets it, by library part key and manifest datasheet id: the `VBUS` TVS (`texas-instruments/TVS0500DRVR`, 5 V stand-off, 7.5 V minimum breakdown, `texas-instruments/tvs0500drvr/datasheet`), the port controller's `CC` pins (`onsemi/FUSB302B01MPX`, 6.0 V absolute maximum, `onsemi/fusb302bmpx/datasheet`), the input mux (`texas-instruments/TPS2121RUXR`, HAT input off above 5.60–6.31 V, `texas-instruments/tps2121ruxr/datasheet`); the DF40 contact rating (0.3 A, `hirose/df40c-50ds-dp-0-4v/datasheet`) and the per-contact margins at the interface's 3.0 A and 4.5 A |

- `interfaces/interfaces.py` loads, checks and renders it as it does the faceplate interface: every contact once; the counts of `VBUS` and `GND` contacts match `power.toml`; the margins meet BRD-049's rule (≤ 70 % continuous, ≤ 100 % at the fault ceiling); every datasheet id resolves in the libs part record of the release t1 consumes, under the same maker key as the part key (a part placed on the board also has its library part; the `VBUS` TVS sits on the device-side piece and has none).
- **Rendered from it**, between generated markers: the contact table and the power section of the board's HAT flat cable spec. The main board generator reads the receptacle's contact map from it, as it reads the faceplate contacts.
- The schema of `power.toml` lives with the data in t1 (MPL-2.0, as `product/records/schemas/`); a second device with its own mount writes its own.

### 2. hats `standard/`

- **§9.2** becomes device-agnostic: how a device takes the port from its board to the device-side piece is the device's, behind the same pogo field (§9.1) and the same protection duties (§5.3); the T1's is the t1 interface `hat-mount` (link).
- **§5.1** loses the DF40 column and the DF40 margin row; `power.toml` and `power.schema.json` lose `t1_flat_cable_contacts` and `t1_flat_cable_contacts_extra`, and the tool its column.
- **§5.2** keeps the rule (a device offers only what it can supply and accepts only what its input path is rated for); the T1 bullet becomes one sentence linking the T1's capabilities in t1.
- **§11** item 5 (DF40 contact numbering) moves to the t1 interface; item 1 keeps the coupon and names the device's own path generically.
- Interface v2 stays `hat-v2/v2.0`, Draft and compatible: nothing a HAT or a device must do changes (RFC 0019 §4). The new T1 interface is `hat-mount/v1.0`, Draft; it carries `hat-v2/v2.0`.

### 3. Order

1. This RFC, accepted.
2. t1: the interface data, its checks and tests (bad fixtures for a missing contact, a count that disagrees with `power.toml`, an unknown part key), the rendered spec blocks, the generator reading the map. The generator's output does not change.
3. hats: the sections above, once the t1 interface is published, so the links resolve.

## Alternatives

- **Keep it in the hat standard, marked "T1".** Rejected: it keeps a device's board in a hardware-agnostic standard (HCS-021), and the second device would add its own section.
- **Only fix the citation, in place.** Rejected: the generator's copy of §9.2 stays unchecked, and the owner stays wrong.
- **Leave it in the board's BOM notes and the flat cable spec as prose.** Rejected: no data for the generator to read, no check (RFC 0018).

## Open questions

None.
