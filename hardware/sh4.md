# SH-4 CPU

Hitachi SuperH SH-4 (SH7091 variant in Dreamcast) @ 200 MHz.

## Local Official Manuals
- Programming Manual: [`files/sh4/h14tp003d2.pdf`](../files/sh4/h14tp003d2.pdf)
- Hardware Manual: [`files/sh4/h14th002d2.pdf`](../files/sh4/h14th002d2.pdf)
- Product Overview: [`files/sh4/h14sf001d2.pdf`](../files/sh4/h14sf001d2.pdf)
- SH-4 Software Manual, Renesas REJ09B0318 Rev. 6.00: [`files/kochise/CPU/DOCS/REJ09B0318-SH-4-Software-Manual-Rev6.00.pdf`](../files/kochise/CPU/DOCS/REJ09B0318-SH-4-Software-Manual-Rev6.00.pdf)
- SH7750 errata: [`files/kochise/CPU/ERRATA/`](../files/kochise/CPU/ERRATA/)

Offline RE notes: [`files/mcpp/cpu.html`](../files/mcpp/cpu.html)

## Key Specs (from Hardware Outline)
- 32-bit RISC, superscalar, 5-stage pipeline
- FPU (IEEE754), 360 MIPS / 1.4 GFLOPS
- Caches: 8 KB instruction, 16 KB operand (base)
- MMU, 4-channel DMAC, SCI, etc.
- External bus 100 MHz, little-endian in Dreamcast config
- Useful graphics math: `ftrv` (4x4 matrix-vector) and `fsrra` (fast reciprocal square root)

See also [Dev.Box System Architecture](../files/official/DreamcastDevBoxSystemArchitecture.pdf) for integration details and memory mapping.

## Homebrew math and memory

- [SH4ZAM](../software/sh4zam.md) — hand-scheduled SH-4 math; master also has `shz_memcpy`, `shz_memset`, `shz_memmove`, and FFT. SH GCC does not emit 8-byte `FMOV.D` loads and stores.
- Store queues send 32-byte bursts (used by SH4DER-PVR geometry senders, dcsplat TA submission, and AVcast YUV upload).
