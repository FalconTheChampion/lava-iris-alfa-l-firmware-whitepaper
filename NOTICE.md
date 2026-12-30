# NOTICE — Lava Iris Alfa L firmware whitepaper

## Scope and provenance

This repository documents a firmware-preservation and recovery investigation of one Lava Iris Alfa L motherboard based on the MediaTek MT6582V platform. The hardware observations and acquisition results are derived from the maintainer's examination of that board, its recovered preloader, and the associated local MTKClient logs.

The investigation recovered the board's preloader and recorded diagnostic output from an incomplete Download Agent workflow. It did **not** recover a complete firmware image or perform a confirmed sector-level eMMC read.

## Firmware and third-party rights

No raw firmware image, preloader binary, extracted binary payload, or other firmware blob is intentionally included in this repository. The maintainer does not claim ownership of firmware code, boot components, vendor software, third-party resources, trademarks, or other material that may be present on the device.

The repository's documentation license does not grant permission to copy, modify, distribute, or use the device firmware or any third-party material. Tool licenses remain those declared by their respective upstream projects.

## Privacy and publication minimization

The public paper intentionally omits unique storage identifiers, full acquisition logs, private file checksums, and raw binary artifacts. No IMEI, IMSI, ICCID, contact data, personal files, or other personal user-volume contents are intentionally published.

The absence of such values in this repository is a publication-minimization measure; readers should not infer that every possible identifier or third-party right in any later contribution has automatically been cleared.

## Findings and limitations

The `0xBBF` error label is attributed to the MTKClient error table. It identifies the reported DRAM calibration failure but does not establish its physical root cause. The observed eMMC information acknowledgement is not a successful sector read and does not establish eMMC health. See [whitepaper.md](whitepaper.md) for the full qualifications.

## Trademarks and no endorsement

Lava, MediaTek, MTKClient, UsbDk, Microsoft, and other names are used only to identify the device, components, tools, or references. All trademarks remain the property of their respective owners. No endorsement or affiliation is implied.

## License boundary

Only original written material for which the maintainer holds the necessary rights is offered under the license described in [LICENSE.md](LICENSE.md). Firmware, third-party works, trademarks, personal data, and other excluded material are not covered by that license.

This notice is not legal advice and does not certify that every possible use, quotation, reverse-engineering activity, or redistribution is lawful in every jurisdiction.
