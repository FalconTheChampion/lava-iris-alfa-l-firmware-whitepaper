# Lava Iris Alfa L — Firmware Whitepaper

A device-specific firmware-preservation case study documenting BootROM access, preloader recovery, preloader analysis, and an incomplete eMMC read attempt on one Lava Iris Alfa L motherboard based on the MediaTek MT6582V platform.

> **Research status: partial recovery.** BootROM communication and preloader extraction succeeded. The Download Agent workflow stopped during DRAM initialization with the MTKClient-reported error `0xBBF`. No sector-level eMMC read or complete firmware image was obtained.

## Whitepaper

Read the main publication: **[whitepaper.md](whitepaper.md)**.

## Research result

- BootROM detection, handshake, and a target-configuration request completed.
- A 122,844-byte preloader was recovered from the board and analyzed.
- A 564-byte DRAM-related payload was extracted for inspection.
- A full-flash read attempt reached loader synchronization and an eMMC information exchange that logged `ACK: 040287`.
- The subsequent DRAM initialization stage failed with `0xBBF`, mapped by MTKClient to `DRAMC_RANK1_CALIBRATION_FAILED`.
- A second USB-backend attempt reproduced the principal failure.
- No sector-level eMMC read was completed. eMMC health therefore remains undetermined.

## Repository documents

| File | Purpose |
|---|---|
| [`whitepaper.md`](whitepaper.md) | Main technical paper and findings |
| [`CREDITS.md`](CREDITS.md) | Tool, project, and research-assistance acknowledgements |
| [`REFERENCES.md`](REFERENCES.md) | External technical and licensing references |
| [`NOTICE.md`](NOTICE.md) | Provenance, privacy, scope, and redistribution notice |
| [`LICENSE.md`](LICENSE.md) | Copyleft license for original written material |

## Evidence handling

This is a documentation-only publication. Raw preloader binaries, extracted binary payloads, full acquisition logs, unique storage identifiers, and private checksums are retained separately and are not distributed here. The public paper reports only the observations needed to understand the investigation.

The paper distinguishes direct observations from interpretation and unresolved questions. It does not claim a complete firmware dump, a healthy or failed eMMC, or a confirmed cause for the DRAM calibration failure.
