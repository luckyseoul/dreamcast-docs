# KallistiOS (KOS)

Independent open-source SDK / pseudo-OS for Dreamcast homebrew.

Primary modern development environment. Complements official Katana materials under the storage Kochise `SDK/` tree and the official PDFs in `files/official/`.

Living upstream (not vendored here — clone when developing):

- Project: KallistiOS/KallistiOS on GitHub
- Docs site: kos-docs.dreamcast.wiki
- Wiki: dreamcast.wiki

## Related homebrew libraries (not vendored)

- [`software/sh4zam.md`](sh4zam.md) — SH4ZAM math and master-branch memory/FFT routines
- [`software/sh4der-pvr.md`](sh4der-pvr.md) — PVR DMA texture paging and `ksma_sqsend`
- [`software/dcsplat.md`](dcsplat.md) — Gaussian splatting demo and real-console PVR timings
- [`software/avcast.md`](avcast.md) — MPEG-2 / MPEG-1 / H.264 player
- [`hardware/hacc.md`](../hardware/hacc.md) — Holly ACC2 pixel shaders
- [`hardware/aica.md`](../hardware/aica.md) — Audio Lab (DSP paths marked prototype / unconfirmed unless the maturity page says otherwise)

## Toolchain and hardware load

- Apple Silicon / macOS 27 KallistiOS setup (Japanese write-up): [`tools/toolchain.md`](../tools/toolchain.md)
- BBA dcload-ip workflow: [`tools/bba-dcload.md`](../tools/bba-dcload.md)
- Emulator RE references: [`tools/emulators.md`](../tools/emulators.md)
