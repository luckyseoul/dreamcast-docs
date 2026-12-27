# dcsplat (Gaussian splatting)

Real-time 3D Gaussian splatting demo on a real Dreamcast, by Peter Bridger / MaverickUK. Demo code is MIT; splat captures are downloaded separately and are not MIT.

- Repository: https://github.com/MaverickUK/dcsplat
- Project notes used here: `docs/why-dreamcast.md` and `docs/performance.md` in that repository
- Radiance Fields write-up cited by a Japanese summary post: https://radiancefields.com/the-sega-dreamcast-now-runs-3d-gaussian-splatting

See also [`hardware/holly.md`](../hardware/holly.md) and [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

## Why the Dreamcast can draw splats

From `docs/why-dreamcast.md`:

- PowerVR2 can sort translucent layers per pixel inside each 32x32 tile (autosort). In that mode splats can be submitted in any order. Intersecting surfaces, including the glass case and scan plane, sort correctly per pixel.
- Blending happens in the on-chip tile buffer, so many translucent layers do not cost external memory bandwidth for every blend.
- `ftrv` multiplies a vector by a 4x4 matrix in one instruction. `fsrra` is a fast reciprocal square root. Per-splat projection uses these and avoids divides and square roots.
- Store queues send splats to the Tile Accelerator 32 bytes at a time, without a vertex buffer in main RAM.
- A projected splat is a parallelogram drawn as one sprite from three corners: 96 bytes per splat versus 128 bytes for a triangle strip, and one primitive instead of two.
- Autosort cost grows with the square of the overlap in each tile, so the **default is a CPU bucket sort of 4,096 buckets and PowerVR presort**, submitted far to near. Hold Start to compare.
- Limits: sorting cost grows with overlapping layers, CPU time per splat caps the count, and spherical harmonics (view-dependent color) are dropped. Scenes are cut to 16,000 splats.

A Japanese summary post (2026-12-22) said hardware sorting composites the translucency: https://x.com/mirai_chirami/status/2135587278097690963. The project's own performance page says the opposite in practice: autosort is much slower once splats overlap, and CPU presort is the default. Use the project measurements, not the summary post, for the sorting conclusion.

## Real-console sorting cost

From `docs/performance.md`, measured on a PAL Dreamcast over VGA. Render times are PowerVR times from its own counters.

| Splats | Autosort | CPU presort |
|--------|----------|-------------|
| 1,000 | 64 ms | 33 ms |
| 4,000 | 284 ms | 66 ms |
| 8,000 | 560 ms | 124 ms |
| 15,500 | 1,049 ms | 216 ms |

Flycast reports about 7 ms for all of these because it does not model PowerVR fill rate or sorting cost.

Even presorted, the chip is fill-rate bound at about 13 µs per splat, because each splat is a large soft blended quad. The demo measures render time every frame and draws as many splats as fit a target rate: 15 fps by default, or 10, 20, 30, or every splat.

## Texture cache: 16x16 vs 64x64

Ways to make a splat cheaper, PowerVR render time in ms:

| Change | 4,000 splats | All, Plush on a Sled | All, Splat Garden |
|--------|--------------|----------------------|-------------------|
| Original: 64x64 texture, 2.5σ, 640x480 | 76 | 154 | 210 |
| 2.0σ quad instead of 2.5σ | 57 | 117 | 148 |
| 16x16 texture instead of 64x64 | 34 | 59 | 113 |
| Point sampling instead of bilinear | 62 | 124 | 174 |
| 320x240 | 28 | 64 | 84 |
| All of the above, plus a size cap | 10 | 21 | 25 |

A 64x64 texture does not fit the PowerVR texture cache. A 16x16 texture looks the same once stretched over a soft splat, and is the default along with 2.0σ quads. Point sampling shows texels and stays off.

## SH4ZAM acceleration

@falco_girgis pulled SH4ZAM into the code and reduced CPU frame time by about 30%, moving the bottleneck from the SH-4 back to the PVR. The demo then ran mostly at a solid 30 FPS, limited by PVR fill rate on overlapping transparencies. Falco said a cleaned-up fork would be offered upstream as a PR.

- 2026-12-21: https://x.com/falco_girgis/status/2135241191553675565
- 2026-12-22: more SH-4 cycle savings allowed higher splat counts. Scenes mostly at 30 FPS except a heavier rainbow ribbon. Dynamic point lighting, with all lighting color calculations including offset color moved to the SH-4, was still faster than the PVR could draw, so the demo is GPU-limited. https://x.com/falco_girgis/status/2135514120099090531

Flycast CPU-side optimization history, plush scene, 15,500 splats. These are **emulator CPU timings, not console timings**:

| Version | CPU per frame |
|---------|---------------|
| First C version, `fdiv`/`fsqrt`, triangle strips | 25.0 ms |
| `ftrv` covariance factor, `fsrra`, sprites, 2.5σ quads | 19.0 ms |
| Diffuse lighting recomputed every frame | 28.6 ms |
| Diffuse lighting cached, one quarter relit per frame | 21.4 ms |
