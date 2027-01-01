# RFCs

Proposals for changes that span more than one OpenDAP repository, or that change an interface others build against: the OpenDAP HAT Standard, the faceplate interface, the component export contract, the bus API.

A change inside one repository does not need an RFC: it goes straight to that repository's requirements or ADRs.

## Process

1. Copy `0000-template.md` to `text/NNNN-short-title.md` with the next free number, status **Draft**, and open a pull request.
2. Every affected repository's domain reviews it (electronics, mechanics, firmware, software, OS).
3. The maintainers accept or reject it. An accepted RFC is merged with status **Accepted**.
4. Each affected repository records the outcome in its own `docs/` (requirements, and an ADR where a decision was taken), linking back to the RFC; a repository without `docs/`, such as the workspace root or this one, records it in its `README.md` or `CONTRIBUTING.md`. The RFC becomes **Implemented** when all of them have; `odw docs rfc-status` lists, for each RFC, the affected repositories that have recorded it and those that have not.

RFCs that only concern services outside the public repositories are kept elsewhere, with the same template.

## Index

Generated from each RFC's title and status (`odw docs index text --readme README.md`); never edited by hand.

<!-- index:start -->
| Document | Status |
|---|---|
| [RFC 0001: Faceplate interface v0 pinout, defined by function](text/0001-faceplate-interface-v0-pinout.md) | Accepted (2026-10-22). |
| [RFC 0002: Rust crate architecture standard](text/0002-rust-crate-architecture.md) | Implemented (2026-12-31). Accepted (2026-10-22). |
| [RFC 0003: Rename OpenDAP OS to Blackbird OS](text/0003-blackbird-os.md) | Implemented (2026-12-31). Accepted (2026-10-23). |
| [RFC 0004: OpenDAP Protocol, version 0](text/0004-opendap-protocol.md) | Accepted (2026-10-23). Bench checks remain, listed at the end. |
| [RFC 0005: Rename ui-components to Blackbird UI](text/0005-blackbird-ui.md) | Implemented (2026-12-31). Accepted (2026-10-23). |
| [RFC 0006: Development workflow: build on the host, run on the device](text/0006-development-workflow.md) | Implemented (2026-12-31). Accepted (2026-10-23). |
| [RFC 0007: Virtual devices in their own repository](text/0007-virtual-devices.md) | Implemented (2026-12-31). Accepted (2026-10-23). |
| [RFC 0008: Repositories by audience and domain](text/0008-repository-restructure.md) | Implemented (2026-12-31). Accepted (2026-10-23). |
| [RFC 0009: odapkit, the maintainers' command, and its boundary with opendap](text/0009-odapkit.md) | Implemented (2026-12-31). Accepted (2026-10-23). |
| [RFC 0010: Quality levels Q0–Q4, incremental and ratcheted](text/0010-quality-levels.md) | Accepted (2026-10-24). |
| [RFC 0011: Feature blocks and hardware variants](text/0011-feature-blocks-and-variants.md) | Accepted (2026-10-24). |
| [RFC 0012: The composer and the OS Shell](text/0012-composer-and-os-shell.md) | Implemented (2026-12-31). Accepted (2026-10-24). |
| [RFC 0013: Faceplate interface v1](text/0013-faceplate-interface-v1.md) | Accepted (2026-10-24). |
| [RFC 0014: HAT interface v2: HATs are USB only](text/0014-hat-interface-v2-usb-only.md) | Accepted (2026-10-25), with [hat-standard ADR 0006](https://github.com/opendap-project/hats/blob/main/standard/docs/adr/0006-hats-are-usb-only.md). Recorded in hat-standard, board and hat-camera; the other repository changes below are listed, not applied. |
| [RFC 0015: HAT connector: pogo field, Mill-Max 0965, and the USB-C port HAT](text/0015-hat-connector-pogo-field-and-usb-c-port-hat.md) | Accepted (2026-10-25). Applied in hat-standard, board and t1; the case changes are listed, not applied. |
| [RFC 0016: Outdoor HAT repository](text/0016-outdoor-hat.md) | Accepted (2026-10-25). The repository is created with its requirements; the changes in other repositories are listed, not applied. |
| [RFC 0017: Naming and topology: one repository per root, names from the hierarchy](text/0017-naming-and-topology.md) | Implemented (2026-12-31). Accepted (2026-10-27). The rules applied to each root at its cut (§7). |
| [RFC 0018: The digital thread: records, owners and schemas](text/0018-digital-thread.md) | Accepted (2026-10-27). The records are applied one document at a time (§4 rule 4); the repository changes in §8 are listed, not applied. |
| [RFC 0019: Versioning and releases](text/0019-versioning-and-releases.md) | Accepted (2026-10-27). Nothing is tagged yet; the repository changes in §11 are listed, not applied. |
| [RFC 0020: One input model for the device and the host](text/0020-input-wire-model.md) | Implemented (2026-12-31). Accepted (2026-10-27). |
| [RFC 0021: Committed visual outputs](text/0021-committed-visual-outputs.md) | Accepted (2026-10-29, maintainer approval). Implemented in tools (`odw render`, the `outputs-current` and `outputs-regenerate` hooks, the `no-stray-files` exception) and in t1's board; the other repositories take it as they gain sources (§9). |
| [RFC 0022: A crate's folder is its name](text/0022-crate-folders-are-crate-names.md) | Implemented (2026-12-31). Accepted (2026-12-22, maintainer approval). |
| [RFC 0023: Flex circuits in the hardware harness](text/0023-flex-circuits-in-the-hardware-harness.md) | Accepted (2026-12-22, maintainer approval). |
| [RFC 0024: Experience budgets, controls and status LED as records](text/0024-experience-budgets-and-status-led-as-records.md) | Implemented (2026-12-31). Accepted (2026-12-31, maintainer approval). |
| [RFC 0025: The T1 HAT mount as a T1 interface](text/0025-the-t1-hat-mount-as-a-t1-interface.md) | Implemented (2026-12-31). Accepted (2026-12-31, maintainer approval). |
| [RFC 0026: Faceplate pinout v2, each DSI pair on one row of the FH35C](text/0026-faceplate-pinout-v2.md) | Implemented (2026-12-31). Accepted (2026-12-31, maintainer approval). |
| [RFC 0027: Faceplate interface v3, contact 38 becomes PRIV_IND](text/0027-faceplate-interface-v3-privacy-indicator.md) | Accepted (2026-12-31, maintainer approval). |
| [RFC 0028: odw follows the component's pin](text/0028-odw-follows-the-component-pin.md) | Draft |
<!-- index:end -->

## Accepted RFCs recorded here

This repository has no `docs/`, so it records here the outcome of each accepted RFC that changes it.

- [RFC 0005](text/0005-blackbird-ui.md): links to the design system point to `blackbird-ui`; earlier RFCs keep their text as records.
- [RFC 0012](text/0012-composer-and-os-shell.md): RFC 0008 and RFC 0009 keep their text as records, and their `odap-shell` reads as `odap-composer`; RFC 0008 names RFC 0012 in its **Amended by** line.
- [RFC 0017](text/0017-naming-and-topology.md): this repository keeps its name and is its own root, `rfcs`.
- [RFC 0018](text/0018-digital-thread.md): RFC 0010 names it in its **Amended by** line: Q stays the quality scale, and the HAT compatibility levels L1–L3 in RFC 0010's open question read C1–C3.
- [RFC 0019](text/0019-versioning-and-releases.md): the template asks a change to an interface for the version it produces, written `<iface>/vN.M` (RFC 0019 §4).
- [RFC 0022](text/0022-crate-folders-are-crate-names.md): RFC 0017 names it in its **Amended by** line (§3 Rust crate names and Annex A's `host` layout).
- [RFC 0023](text/0023-flex-circuits-in-the-hardware-harness.md): RFC 0021 names it in its **Amended by** line (§3 output set for flex boards).
- [RFC 0026](text/0026-faceplate-pinout-v2.md): RFC 0013 names it in its **Amended by** line (contact positions).
- [RFC 0027](text/0027-faceplate-interface-v3-privacy-indicator.md): RFC 0013 and RFC 0026 name it in their **Amended by** lines (contact 38).
- [RFC 0024](text/0024-experience-budgets-and-status-led-as-records.md) and [RFC 0025](text/0025-the-t1-hat-mount-as-a-t1-interface.md): this repository holds their text; they amend no earlier RFC.

## License

All content is **Creative Commons Attribution-ShareAlike 4.0** (`CC-BY-SA-4.0`), following the [REUSE](https://reuse.software) layout.

Copyright © 2026 The OpenDAP Project.
