# HACC (Holly ACC2 pixel shaders)

Custom shader language for the Dreamcast that treats Holly's secondary accumulation register (ACC2) as a second pixel register. Blend-unit inversion and color-clamp comparators let the pixel blender act as a 2-register ALU, so per-pixel math runs on PowerVR2 with no CPU pixel work.

Library: [JiltedValkyrie/HACC](https://github.com/JiltedValkyrie/HACC) (MIT). Author: @JiltedValkyrie. Verified by the author on retail Holly 2.42.

See also [`hardware/holly.md`](holly.md) and [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

## Status

HACC is **ALPHA** as of the 2026-12-22 library post. Pixel shaders can be written in GLSL-like or PTX-like syntax. C or ASM routines convert the program into what Holly executes. The repo ships an offline wiki and demos.

The alpha announcement says GLSL-like or PTX-like syntax is usable. The HACC specification says the text assembly (`hacc_asm`) exists today and that a `.hacc` shader language and the KOSMOS Designer visual graph are **planned, not implemented**. Document the assembly syntax as available and the `.hacc` compiler as planned.

- Introduction (2026-12-18): https://x.com/JiltedValkyrie/status/2133835632266957075
- Library release, ALPHA (2026-12-22): https://x.com/JiltedValkyrie/status/2135393838055231978
- Where to run pixel work (2026-12-20): https://x.com/JiltedValkyrie/status/2134872727630631381

## Register model

From the HACC specification and architecture notes (author-verified on Holly 2.42):

- Register file: 6 RGB registers `%r0..%r5`, two 8-bit scalar alpha lanes `%a0` (`R0.a`) and `%a1` (`ACC2.a`), and a 1-bit per-pixel predicate `%m` from modifier volumes.
- `%r0` is the on-chip tile accumulator. `%r1` is ACC2, selected through KallistiOS `cxt.blend.src_enable` / `cxt.blend.dst_enable`.
- Primary registers named in the alpha post are `%r0` and `%r1` (ACC2). While a TA burst is in progress there are four more virtual registers, `%r2..%r5`.
- `%r2..%r5` are virtual VRAM registers, RGB565, non-twiddled, allocated as `w x (h + 2)` because of PVR-021 guard rows. They are moved by Impulse Engine micro-kicks.
- `hacc_asm` parses PTX-style text once at load time. A program holds at most 32 instructions.

## Blend law and pixel ops

- A weight of 255 is treated as 256: `k(x) = x + (x == 255)`. `out = clamp255((s * k(src_w) + d * k(dst_w)) >> 8)`.
- A color multiplied by white is one step low: `(v * 255) >> 8`.
- Saturating subtract `max(A - B, 0)` is three layers: invert, add, invert, using `INVDESTCOLOR`.
- `oargb` with `cxt.gen.specular = true` computes `clamp(tex * argb + oargb)` in one layer.
- PAL8BPP provides four 256-entry ARGB8888 LUT banks, used for reciprocal divide, sqrt, pow2, ACES tonemap and cel steps.
- YUV422 non-twiddled reads feed Holly's signed decode. Bump format with decal and a black base vertex evaluates a trig expression in one pass.
- If `PVR_COLOR_CLAMP_MIN > PVR_COLOR_CLAMP_MAX`, the clamp is inverted. The fog table is 128 entries and can apply a custom depth curve inside a pass.

## Impulse micro-kicks

Impulse micro-kicks re-trigger `PVR_ISP_START` without resubmitting TA geometry. Measured 51 µs per kick at 32x32 and 97 µs at 64x64. The architecture note also gives 65 µs per 32x32 kick.

Earlier RTT passes wait for idle before ending the tile cut; the final full-screen pass does not wait immediately. One measured overlap: 1.25 ms of SH-4 animation and projection overlapping a 6.40 ms display pass, locked 59.9 FPS, 4 render passes per frame.

## Materials and VRAM

PBR material inputs are supported. The bundled material textures are heavy, so the author recommends 128x128 VQ for multilayer materials: four 128x128 VQ textures are about the size of one 256x256 VQ texture. VRAM is 8 MB, less the reserve, so layers and shells should be reduced to fit.

## Demonstrated effects

**Bloom** (2026-12-18), captured from Dreamcast VRAM over the BBA. Twin-sun bloom on retail PowerVR2 (Holly 2.42): 6-pass multi-octave bloom at 640x480, locked 30 FPS, zero CPU pixel maths. https://x.com/JiltedValkyrie/status/2133996596677300579

- Pass 0, 96x64 render-to-texture, 0.81 ms. TA, ISP depth test, TSP blender and ACC2. Sky feeder, twin suns, horizon flare and a dark dome occluder binned into 3x2 tiles. Bright-pass `max(scene - threshold, 0)` using ACC2 and blend-unit inversion.
- Passes 1–3, 48x32 → 24x16 → 12x8, 0.39 ms total. Three-octave downsample pyramid. Each step is a 5-tap symmetric Gaussian (1 center tap + 4 bilinear corner taps).
- Pass 4, 48x32, 0.13 ms. Bilinear upsample merges the three octaves. The five render-to-texture passes together cost 1.33 ms.
- Pass 5, 640x480 present. ISP translucent autosort, bilinear filter, additive blend. PowerVR2 has no FP16 HDR buffers, so the chain fakes warm HDR rolloff in 8-bit RGB565.

**Parallax occlusion mapping** (2026-12-19): first HACC iteration plus PBR master/instanced materials. https://x.com/JiltedValkyrie/status/2134175785674047814  
Follow-up the same day: the PVR supplies a depth test from the bump unit, the combined alpha of the two layers is taken, and the shader register pipeline produces the final pixel. https://x.com/JiltedValkyrie/status/2134309868290879534

If pixel shading is being done in software on the SH-4, as much of SH4DER-PVR does, moving it to the PVR takes the load off the CPU. Volumetric clouds run better on the PVR than on the SH-4.

## Holly 2.42 guardrails

Author-verified errata and programming constraints. Also listed in [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

- **PVR-021:** render-to-texture passes must be at least 2 scanlines taller than the sampled area.
- **PVR-227:** set `opb_overflow_count = 3` in `pvr_init_params_t`.
- Non-twiddled bump maps must use `PVR_FILTER_NONE`; bilinear filtering on them hangs Holly 2.42.
- Do not point a 32-bit linear `PVR_RENDER_ADDR` at a 64-bit interleaved `pvr_mem_malloc()` block. Use `PM_RGB0888` for 32-bit framebuffer readback.
- Exclusion modifier volumes follow `flag && !inside` on Holly 2.42.

## Fill-rate context

@falco_girgis, 2026-12-19: the PVR is weakest on large partially transparent polygons. An offscreen render-to-texture pass uses VRAM, and blending that texture over the whole screen is fill-rate heavy. Commercial examples of advanced framebuffer effects are late titles such as Tennis 2K2 motion blur and Rez heat effects. https://x.com/falco_girgis/status/2134379507716862332
