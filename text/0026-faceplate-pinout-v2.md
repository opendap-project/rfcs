# RFC 0026: Faceplate pinout v2, each DSI pair on one row of the FH35C

- **Status:** Implemented (2026-12-31). Accepted (2026-12-31, maintainer approval).
- **Amended by:** [RFC 0027](0027-faceplate-interface-v3-privacy-indicator.md) (contact 38: PRIV_IND)
- **Amends:** [RFC 0013](0013-faceplate-interface-v1.md) (contact positions); [RFC 0001](0001-faceplate-interface-v0-pinout.md) keeps its groups
- **Date:** 2026-12-31
- **Affected repositories:** t1 (`interfaces/faceplate/`: the contact map and the interface revision; board pinout §8 and `blk.fp-connector`; the faceplate interface spec; the touch faceplate flex spec), rfcs (this RFC)

## Summary

The faceplate interface goes from `faceplate/v1.0` to `faceplate/v2.0`. Only the contact positions change: each MIPI DSI pair moves onto two neighbouring contacts of one row of the Hirose FH35C-51S, with a ground on its row on either side and a ground of the other row between its members. The groups of RFC 0001, the electrical classes, the supplies, the protocol and the five reserved contacts do not change. No faceplate and no body has been built to v1, so v2 replaces v1 rather than living beside it. The identity core moves with it, once.

## Motivation

- The FH35C-51S has two staggered rows, 26 and 25 contacts at 0.6 mm within a row, offset 0.3 mm (Hirose FH35C catalog pp. 4, 5); taken in order, its contacts alternate between the rows. Pinout v1 (RFC 0013, board pinout v1 §8) put each DSI pair on two consecutive contacts, so every pair had one member on each row.
- Hirose asks for a differential pair on identical contacts (catalog p. 1, feature 3), and the faceplate interface's own mechanical table requires each DSI pair on contacts of the same row (§8). Pinout v1 met neither.
- The faceplate interface allows a major revision only through an RFC (§7.1). This is that RFC.

## Proposal

### 1. Contact positions, `faceplate/v2.0`

| Contacts | v2 |
|---|---|
| 1, 4, 7, 10, 13, 16, 19 | GND |
| 3/5, 6/8, 9/11, 12/14, 15/17 | DSI_D3±, DSI_D2±, DSI_D1±, DSI_D0±, DSI_CLK± |
| 2, 18 | I2C_SCL, I2C_SDA |
| 20–24 | SPI_SCLK, SPI_MOSI, SPI_MISO, SPI_CS#, DBI_D/C |
| 25–30 | TP_INT, TP_RST#, LCD_RST#, LCD_TE, HID_INT#, ALS_INT# |
| 31–33 | LED_R, LED_G, LED_B |
| 34–51 | As v1: PDM 34/35, FP_DET# 36, GPIO 37/38, GND 39, supplies 40–46, reserved 47–51 |

Odd contacts are on the 26-contact row and even contacts on the 25-contact row, as the libs footprint numbers them. Hirose's drawing for approval gives contact 1 and the rows; until it is read, the numbering is **UNVERIFIED**. The t1 interface check reads the rows from the footprint and stops if they change. Totals stay 8 grounds, 46 used, 5 reserved (9.8 %, above the 8 % floor).

### 2. The identity core moves once

The identity core becomes contacts 2, 18 (I2C), 29 (HID_INT#), 36 (FP_DET#), 42, 43 (FP_3V3) and every ground. The interface says the identity core never changes in any revision. It moves here because nothing depends on v1's positions: no faceplate, no body and no faceplate flex was built to them, and the board's faceplate contacts are not yet routed. From v2 on, the rule holds as written.

### 3. Compatibility

`faceplate/v2.0` is not compatible with `faceplate/v1.0`. Nothing implements v1, so nothing is left behind. The record is t1 product [ADR 0009](https://github.com/opendap-project/t1/blob/main/product/docs/adr/0009-faceplate-pinout-v2-dsi-pairs-on-one-row.md).

## Alternatives

- **Keep v1 and route each pair across the rows.** Against the connector maker's instruction and the interface's own rule, for the lines with the highest data rate.
- **Use a reserved contact to find the seventh ground.** Takes the reserve to 4 contacts, under the 8 % floor of §7.3.
- **Pair the contacts of one row without a ground between rows.** The other row's contact between the members would carry another line; a ground there keeps every pair framed on both rows.

## Open questions

- Hirose's drawing for approval for the FH35C-51S: contact 1 and the row of each contact. If it differs from the libs footprint, the pinout is revised against it before any order.
