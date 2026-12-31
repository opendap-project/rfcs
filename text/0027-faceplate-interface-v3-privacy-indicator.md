# RFC 0027: Faceplate interface v3, contact 38 becomes PRIV_IND

- **Status:** Accepted (2026-12-31, maintainer approval).
- **Amends:** [RFC 0013](0013-faceplate-interface-v1.md) and [RFC 0026](0026-faceplate-pinout-v2.md) (the meaning of contact 38; positions unchanged)
- **Date:** 2026-12-31
- **Affected repositories:** t1 (`interfaces/faceplate/`: the contact map, the interface revision and the PRIV_IND limits; the faceplate interface spec; board pinout §8 and the `blk.fp-connector` and `blk.mic-ambient` sheets; BRD-027; the touch faceplate flex), rfcs (this RFC)

## Summary

The faceplate interface goes from `faceplate/v2.0` to `faceplate/v3.0`. Contact 38, a spare GPIO in v2, becomes **PRIV_IND**: a faceplate with a microphone privacy indicator powered from FP_3V3 ties it to that indicator's supply through 1 kΩ, and a faceplate without one leaves it unconnected. The body powers its own ambient microphone only while PRIV_IND is high. No contact moves, no reserved contact is assigned and the identity core does not change. No faceplate and no body has been built to v2, so v3 replaces v2.

## Motivation

- The T1's main board carries an ambient microphone (board BRD-031) besides the faceplate's. Board BRD-027 requires that a microphone is never powered while the privacy indicator's supply is off, with the interlock in hardware.
- Gating the ambient microphone with FP_3V3 alone shows that the faceplate's supply is on, not that a faceplate with an indicator is fitted: under a faceplate without one, the ambient microphone could run with nothing to show it.
- A line from the faceplate that only an indicator-carrying faceplate drives closes that case in hardware. Contact 38 is a spare GPIO that no defined faceplate uses.
- Changing what a contact means is not safe for a side that does not know it, so it is not a minor revision; the interface routes a major revision through an RFC (faceplate interface §7.1). This is that RFC.

## Proposal

### 1. Contact 38, `faceplate/v3.0`

| | Faceplate with a privacy indicator | Faceplate without one | Body |
|---|---|---|---|
| PRIV_IND (38) | 1 kΩ ± 1 % to the indicator's supply (FP_3V3) | Unconnected | 4.7 kΩ ± 1 % to ground; the ambient microphone's load switch takes its ON from it; the GPIO expander reads it through 100 kΩ |

GPIO0 (contact 37) stays a spare GPIO. Totals stay 8 grounds, 46 used, 5 reserved (9.8 %).

### 2. Electrical limits

The body's switch is a TPS22916C: ON high at 1.0 V or more, low at 0.35 V or less (TI SLVSDO5F §6.3). With FP_3V3 at 3.3 V ± 5 % and 1 % resistors, PRIV_IND is at least 2.58 V when tied. The expander's read-back resistor keeps the line below 0.16 V even when its port is driven high as an output (TCA6416A output high at most its 3.3 V supply, SCPS194F), so software cannot enable the microphone. The t1 interface data holds these values and a check recomputes the worst cases.

### 3. Conformance

A faceplate never ties PRIV_IND without an indicator, and ties it only to the indicator's supply. The interface adds a conformance row for it and an identification row: PRIV_IND connected if and only if the faceplate's description declares a privacy indicator. Blackbird OS keeps the ambient microphone disabled when the description declares none, as a software backup.

### 4. Compatibility

`faceplate/v3.0` is not compatible with `faceplate/v2.0`; the identity report's interface major becomes 3. Nothing implements v2, so nothing is left behind. The record is t1 product [ADR 0009](https://github.com/opendap-project/t1/blob/main/product/docs/adr/0009-faceplate-pinout-v2-dsi-pairs-on-one-row.md), in its follow-up.

## Alternatives

- **Gate the ambient microphone with FP_3V3 only.** Leaves the case of a faceplate without an indicator to software.
- **A new contact.** Would take a reserved contact, under the 8 % floor (faceplate interface §7.3).
- **Prove the LED's current instead of its supply.** Would also catch an open LED, at the cost of a sense element on every faceplate; not needed for the prototype and kept as an option in BRD-027's context.

## Open questions

- None for the interface. An open or missing LED on a faceplate that ties PRIV_IND stays a bring-up and production test item (BRD-027).
