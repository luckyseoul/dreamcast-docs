# HOLLY / PowerVR2 Graphics

HOLLY ASIC (NEC/VLSI) integrates PowerVR Series 2 (CLX2) core @ 100 MHz + system interfaces.

## Local Docs
- [Hardware Specification Outline](../files/official/Dreamcast_Hardware_Specification_Outline.pdf) — Image Drawing Processor sections
- [Dev.Box System Architecture](../files/official/DreamcastDevBoxSystemArchitecture.pdf) — registers, TA, PVR, buses
- PowerVR notes directory: [`files/powervr/`](../files/powervr/)
  - e.g. [`dreamcast_portal_techniques.pdf`](../files/powervr/dreamcast_portal_techniques.pdf), [`dcgfx.pdf`](../files/powervr/dcgfx.pdf), [`dc-video.pdf`](../files/powervr/dc-video.pdf)
- Kochise Holly interrupt note, Kamui, TA / PowerVR register notes: [`files/kochise/POWERVR/DOCS/`](../files/kochise/POWERVR/DOCS/)
- Offline RE: [`files/mcpp/pvr.html`](../files/mcpp/pvr.html)

## Key Features
- Tile-based deferred rendering
- Texture memory 8 MB (expandable), 64-bit bus
- G1/G2/Maple interfaces
- Video output (RGB, NTSC/PAL/VGA modes)
- TA (Tile Accelerator) for display list processing from SH-4 DMA
- In-tile translucent autosort (32x32 tiles); blending in the on-chip tile buffer
- Holly YUV converter (`PVR_TA_YUV_CONV`) used by recent video players

## Community techniques (2026)

These are living homebrew libraries, not official Sega manuals. Summaries live in this repo; sources stay upstream.

- **HACC** — ACC2 pixel shaders on Holly 2.42: [`hardware/hacc.md`](hacc.md). Alpha library; `.hacc` language is planned, text assembly is what exists today.
- **SH4DER-PVR** — bidirectional PVR DMA texture paging, and `ksma_sqsend` versus `pvr_prim`: [`software/sh4der-pvr.md`](../software/sh4der-pvr.md).
- **dcsplat** — real-console autosort versus CPU presort, 16x16 versus 64x64 texture-cache behavior: [`software/dcsplat.md`](../software/dcsplat.md).
- **AVcast** — MPEG-2 / MPEG-1 / H.264, Holly YUV converter via store queues: [`software/avcast.md`](../software/avcast.md).
- Hardware quirks from these projects: [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

### Multi-pass render-to-texture

HACC bloom on retail Holly 2.42 is a 6-pass 640x480 chain: bright-pass at 96x64, three downsample octaves, upsample, then additive present. Five RTT passes cost 1.33 ms in that demo. Details: [`hardware/hacc.md`](hacc.md).

@falco_girgis notes that the PVR is weakest on large partially transparent polygons. An offscreen RTT pass uses VRAM, and blending that texture over the whole screen is fill-rate heavy. Late commercial examples include Tennis 2K2 motion blur and Rez heat effects. https://x.com/falco_girgis/status/2134379507716862332

dcsplat is likewise fill-rate bound: even with CPU presort, about 13 µs per large soft blended splat on a PAL VGA console. Flycast does not model that fill-rate or sorting cost.
