# Memory Map

## Primary Regions (from Hardware Outline)
- Main SDRAM: 16 MB (64-bit, 100 MHz)
- Texture memory: 8 MB (via HOLLY)
- Sound/wave memory: 2 MB (AICA)
- Boot ROM: 2 MB
- Flash: 128 KB
- Various control registers via HOLLY and G2

## Local Docs
- [Hardware Outline](../files/official/Dreamcast_Hardware_Specification_Outline.pdf)
- [Dev.Box Architecture](../files/official/DreamcastDevBoxSystemArchitecture.pdf)
- Offline RE map: [`files/mcpp/memory.html`](../files/mcpp/memory.html)
- SH-4 manuals: [`files/sh4/`](../files/sh4/)

## VA1 BIOS dump (preservation note)

Japanese dump notes for VA1 BIOS MPR-21931 (IC501). Adjacent IC502 is the flash. A successful dump had CRC 89F2B1A1, matching MAME `mpr-21931.ic501`. The flash read is 256 KB; keep the last 128 KB. Full summary and URL: [`hardware/repair.md`](repair.md).

Source: https://milkchoco.info/archives/13569
