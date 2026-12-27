# Reverse Engineering Notes & Quirks

Compiled from emulator sources (Flycast, etc.), mc.pp.se, community forums, and 2026 homebrew measurements on retail hardware.

Still thin in official docs, and still worth expanding from emulator changelogs and game-specific RE:

- AICA ARM7 driver loading and DSP programming gaps in official docs
- GD-ROM security and command sequencing
- Maple device hotplug / enumeration behaviors

Concrete items below are attributed to the project or article that reported them. They are not Sega-published errata sheets unless noted.

## Holly 2.42 (HACC, author-verified)

Source: [JiltedValkyrie/HACC](https://github.com/JiltedValkyrie/HACC) specification and architecture notes. Summary: [`hardware/hacc.md`](../hardware/hacc.md).

- **PVR-021:** render-to-texture passes must be at least 2 scanlines taller than the sampled area. Virtual VRAM registers `%r2..%r5` are allocated as `w x (h + 2)` for that reason.
- **PVR-227:** set `opb_overflow_count = 3` in `pvr_init_params_t`.
- Non-twiddled bump maps must use `PVR_FILTER_NONE`; bilinear filtering on them hangs Holly 2.42.
- Do not point a 32-bit linear `PVR_RENDER_ADDR` at a 64-bit interleaved `pvr_mem_malloc()` block. Use `PM_RGB0888` for 32-bit framebuffer readback.
- Exclusion modifier volumes follow `flag && !inside` on Holly 2.42.
- Blend weight 255 is treated as 256: `k(x) = x + (x == 255)`. A color multiplied by white is one step low: `(v * 255) >> 8`.
- If `PVR_COLOR_CLAMP_MIN > PVR_COLOR_CLAMP_MAX`, the clamp is inverted.

## Fill rate and full-screen blends

- The PVR is weakest on large partially transparent polygons. Offscreen RTT plus a full-screen blend is fill-rate heavy. @falco_girgis, 2026-12-19: https://x.com/falco_girgis/status/2134379507716862332
- dcsplat, PAL Dreamcast over VGA: even with CPU presort the chip is fill-rate bound at about 13 µs per splat. A 64x64 splat texture does not fit the PowerVR texture cache; 16x16 is the default. [`software/dcsplat.md`](../software/dcsplat.md)

## Real-console autosort vs CPU presort (dcsplat)

PowerVR2 can autosort translucent layers per pixel inside each 32x32 tile, so intersecting surfaces sort correctly. Autosort cost grows with the square of the overlap in each tile. dcsplat therefore defaults to a CPU bucket sort of 4,096 buckets and PowerVR **presort**, submitted far to near.

Measured PowerVR render time, PAL VGA (`docs/performance.md`):

| Splats | Autosort | CPU presort |
|--------|----------|-------------|
| 1,000 | 64 ms | 33 ms |
| 4,000 | 284 ms | 66 ms |
| 8,000 | 560 ms | 124 ms |
| 15,500 | 1,049 ms | 216 ms |

Flycast reports about 7 ms for all of these because it does not model PowerVR fill rate or sorting cost. A Japanese summary post that said hardware sorting composites the translucency should not override these project measurements.

## DMA channel 0 hang during GD-ROM reads (AVcast)

AVcast README: never use PVR-DMA / DMAC channel 0 alongside GD-ROM. Channel 0 shares arbitration with GD-ROM reads and hangs on disc I/O. Use store queues (`sq_lock` + `shz_sq_memcpy32`) for `PVR_TA_YUV_CONV` and TA submission, with `dma_enabled = 0`. The README also says never `sq_cpy` for that YUV upload path.

[`software/avcast.md`](../software/avcast.md)

SH4DER-PVR bidirectional texture paging is a separate PowerVR DMA path (RAM↔VRAM) with 32-byte alignment and a single channel owner. Do not treat it as permission to run channel 0 during disc I/O. [`software/sh4der-pvr.md`](../software/sh4der-pvr.md)

## Cache and DMA

- SH4DER-PVR download path invalidates only the written range instead of purging the whole cache, which returns 16 KB of RAM that the old KallistiOS purge pulled in.
- Texture paging buffers must be 32-byte aligned; lengths must be whole 32-byte units. One DMA channel: refuse a new start while a copy is running.
- SH-4 store-queue instructions cannot be cancelled (SH7750 technical note TN-SH7-203A/E, [`files/kochise/CPU/ERRATA/tnsh7203ae.pdf`](../files/kochise/CPU/ERRATA/tnsh7203ae.pdf)).

## SH-4 compiler and DRAM observations

- SH GCC does not emit 8-byte `FMOV.D` loads and stores. @falco_girgis: https://x.com/falco_girgis/status/2134543462888259638
- On hardware, interleaving showed a random extra cycle penalty compared with long stretches of postincrement loads and predecrement stores. DRAM-level cause unknown. https://x.com/falco_girgis/status/2135055417340252453

## Impulse micro-kick timing (HACC)

Re-triggering `PVR_ISP_START` without resubmitting TA geometry: measured 51 µs per kick at 32x32 and 97 µs at 64x64. The architecture note also gives 65 µs per 32x32 kick.

## Repair measurements (community, not quirks of the ASICs)

Controller-port fuse values, motor resistances, disc-holder height, and the backup-battery warning are collected in [`hardware/repair.md`](../hardware/repair.md). The Japanese guide's 0.39 Ω F1 fuse and the French Metagames 4.7/5.1 Ω controller-port resistor are recorded as separate published values.
