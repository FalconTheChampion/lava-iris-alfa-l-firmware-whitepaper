# Credits and acknowledgements

## Device and primary research

- **FalconTheChampion** — supplied and examined the Lava Iris Alfa L motherboard, performed the device-side and host-side recovery attempts, retained the original acquisition artifacts, and provided the observations and logs summarized in this paper.
- **bkerler and MTKClient contributors** — authors and maintainers of [MTKClient](https://github.com/bkerler/mtkclient), the MediaTek utility used for BootROM communication, target configuration, preloader extraction, and read attempts. The project is GPL-3.0 licensed upstream. No MTKClient source code or binaries are redistributed in this repository.
- **daynix and UsbDk contributors** — authors and maintainers of [UsbDk](https://github.com/daynix/UsbDk), used for Windows USB-device enumeration during the investigation. UsbDk is separately licensed upstream under Apache-2.0. No UsbDk source or binaries are redistributed here.
- **Microsoft** — Windows Device Manager and its diagnostic reporting were part of the host-side observation environment. Microsoft documentation is cited only for the general meaning of Device Manager Code 43; that code does not establish the cause of this board's earlier MTKClient failure.

## Research assistance disclosure

The initial whitepaper draft and source-pack preparation were assisted by **GLM 5.3 Max**, as described in the project history. The revised Markdown paper, evidence qualification, bibliography, credits, and publication notice were prepared with assistance from **ChatGPT (GPT-6)** on 30 December 2026. These AI systems are acknowledged as writing and analysis assistants, not as primary sources, device witnesses, or manufacturers of the hardware. The maintainer remains responsible for checking the factual accuracy of the published work.

## Attribution and independence

Third-party names and projects are credited to identify the tools and references consulted. Their inclusion does not imply endorsement, affiliation, warranty, or participation in this device investigation. Their own license terms remain separate from this repository's documentation license.
