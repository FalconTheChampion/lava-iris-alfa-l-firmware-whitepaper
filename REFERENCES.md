# References and research bibliography

**Access date for web references:** 30 December 2026.

The references below document the external tools and general technical behavior discussed in the paper. They do not independently verify the physical condition of the Lava Iris Alfa L motherboard. Board-specific findings come from the maintainer's direct observations, recovered preloader, and private acquisition logs.

## MediaTek BootROM and preloader tooling

**[R1] bkerler and contributors, MTKClient — MediaTek Flash and Repair Utility.**  
<https://github.com/bkerler/mtkclient>  
Upstream project repository. The project describes its MediaTek communication, flash reading, and flash writing capabilities and identifies its upstream license as GPL-3.0. MTKClient was used for BootROM communication, target-configuration retrieval, preloader extraction, and the attempted read workflow. No MTKClient code is included in this whitepaper repository.

**[R2] bkerler and contributors, MTKClient usage documentation.**  
<https://github.com/bkerler/mtkclient/blob/main/README-USAGE.md>  
Documents the `dumppreloader` workflow and read commands, including `rf` for reading the whole flash. Cited for command semantics only; the paper's statements about what happened on this board are based on the local session logs.

**[R3] bkerler and contributors, `mtk.py` command definitions.**  
<https://github.com/bkerler/mtkclient/blob/main/mtk.py>  
The command definitions describe `rf` as “Read whole flash to file” and `dumppreloader` as an attempt to dump the preloader. This reference supports the distinction between the preloader-recovery operation and a full-flash read attempt.

**[R4] bkerler and contributors, MTKClient error definitions (`mtkclient/Library/error.py`).**  
<https://github.com/bkerler/mtkclient/blob/main/mtkclient/Library/error.py>  
The error table maps `0xBBF` to `DRAMC_RANK1_CALIBRATION_FAILED`. This explains the symbolic label shown in the tool output; it does not establish why the calibration failed on the investigated board.

## USB and host diagnostics

**[R5] daynix and contributors, UsbDk — USB Drivers Development Kit for Windows.**  
<https://github.com/daynix/UsbDk>  
Upstream project used for USB-device enumeration during the host-side investigation. The upstream repository identifies its license as Apache-2.0. No UsbDk source or binaries are distributed here.

**[R6] Microsoft, Code 43 — `CM_PROB_FAILED_POST_START`.**  
<https://learn.microsoft.com/en-us/windows-hardware/drivers/install/cm-prob-failed-post-start>  
Microsoft explains that Device Manager Code 43 indicates that a driver reported a device failure. The paper records the host's later Code 43 observation without treating it as proof of the cause of the earlier DRAM initialization failure.

## Platform-specific documentation gap

No authoritative Lava Iris Alfa L service manual, board schematic, MediaTek MT6582V datasheet, or memory-vendor documentation sufficient to independently verify every board-level component interpretation was available for this publication. Accordingly, physical package markings and preloader strings are reported as observations, not expanded into unsupported component specifications.

## Research limitations

The external sources above describe the tools and diagnostic labels. The actual board-specific evidence is held in the maintainer's separate private archive and is not linked from this public repository. No external source is cited as proof that eMMC sectors were read, that the eMMC is healthy or failed, or that a particular DRAM configuration was active at runtime.
