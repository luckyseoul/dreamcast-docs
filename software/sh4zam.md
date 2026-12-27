# SH4ZAM

Hand-scheduled SH-4 math and memory library by @falco_girgis / gyrovorbis. Living upstream (not vendored here).

- Repository: https://github.com/gyrovorbis/sh4zam
- Latest tagged release at research time: [v0.11.0](https://github.com/gyrovorbis/sh4zam/releases/tag/v0.11.0) (2026-11-29)
- Announcement: https://x.com/falco_girgis/status/2127113995588907264

No tagged release after v0.11.0 was listed by the GitHub releases API on the 2026-12-27 research pass. `memcpy`, `memset`, `memmove` and FFT work below is on **master**, not in a numbered release after v0.11.0.

See also [`software/kos.md`](kos.md), [`software/sh4der-pvr.md`](sh4der-pvr.md), and [`hardware/sh4.md`](../hardware/sh4.md).

## v0.11.0 (2026-11-29)

- Drop-in replacements for `math.h` routines.
- Rotation and billboard gains. Principal-axis, Euler, angle-axis and quaternion rotations rewritten in hand-scheduled SH-4 assembly. Billboard transforms added to the Matrix and XMTRX APIs.
- Vector inversion, division and square root improved with a pseudo-SIMD approach that interleaves lanes across pipeline stages.
- In-place vector and quaternion rotations that avoid setting up a matrix or clobbering XMTRX.
- Conversion adapters between layout-compatible vector and quaternion types that do not violate strict aliasing.
- Cached-cycle examples from the release material: `shz_saturatef` 130 → 15 (8.67x), `shz_clampf` 136 → 16 (8.50x), `shz_fminf` 72 → 13, `shz_fmaxf` 71 → 13.
- Changelog summary: 107 routines faster, 4306 fewer cached cycles and 8949 fewer uncached cycles versus v0.10.0, GCC 15.2.0.

## Master: memory routines and FFT

These landed after v0.11.0. Commit times below are America/Chicago (CT).

| Routine | Commit | When (CT) | Notes |
|---------|--------|-----------|-------|
| `shz_memcpy` | `d4b5318` | 2026-12-19, about 4:17 PM | Beats Newlib `memcpy` (KallistiOS libc copy); ties or beats STMicroelectronics libfastmem from kos-ports |
| `shz_memset` | `cd3a6f2` | 2026-12-20, 1:35 AM | Includes `SHZ_MEMSET_SMALL` |
| `shz_memmove` | `e4785be` | 2026-12-20, 4:45 AM | SH4-optimized overlap handling and libc overrides; later the same day, `SHZ_MEMMOVE_SMALL` |
| size-optimized paths | `1365c49` | 2026-12-20, 10:13 AM | Size-optimized memory paths by default at `-Os` |
| `shz_fft` | `206fa7f` | 2026-12-20, 9:13 PM | Pipelined stages, fused bit reversal, integer twiddle angles |
| `shz_ifft` | `1565dfd` | 2026-12-20, 9:35 PM | Inverse FFT |

### `shz_memcpy`

Announcement: https://x.com/falco_girgis/status/2134506990923641294

A compile-time constexpr path emits optimal load/store code for fixed-size small copies whose alignments are known at compile time. That is the path LZ4 decompression relies on most. Reported LZ4 decompression gains: 34% versus Newlib and 24% versus fastmem.

From `test/memcpy/README.md` in the SH4ZAM tree:

- Benchmarks run on a real Dreamcast against newlib and `memcpy_fast()`, in four code layouts, taking the median, because code placement changes timings.
- `shz_memcpy()` expands inline at each call site. `SHZ_MEMCPY_SMALL` is on by default for `-Os` or `-Oz`.
- With `SHZ_MEMCPY_SMALL`: about 24 fewer instructions per call site for runtime-sized copies whose pointers are not known to be 4-byte aligned; misaligned runtime-sized copies of 1 to 32 bytes are roughly 30–50% slower; aligned or compile-time-sized copies are unchanged.
- Define it to 0 to keep the faster code in an `-Os` build. A bare `#define SHZ_MEMCPY_SMALL` does not compile.
- Existing `memcpy()` calls can be redirected with `#define memcpy(...) shz_memcpy(__VA_ARGS__)` after every other include. In C++, a later `<cstring>` include removes the macro. `std::memcpy()` and `::memcpy()` do not work with the macro.

### FMOV.D and interleave

- SH GCC does not emit 8-byte `FMOV.D` loads and stores, even though they move two words for the price of one. The author says this is key to peak `memcpy()` performance when alignment is at least 8 bytes. https://x.com/falco_girgis/status/2134543462888259638
- On hardware, interleaving showed a random extra cycle penalty compared with long stretches of postincrement loads and predecrement stores. The author does not know the DRAM-level cause. https://x.com/falco_girgis/status/2135055417340252453

## KOSMOS Maths

KOSMOS Maths ([JiltedValkyrie/kosmaths](https://github.com/JiltedValkyrie/kosmaths)) uses a `ksma_` prefix and is a bridge to SH4ZAM. It is not affiliated with Falco.

SH4ZAM does not yet have batch transforms and skinning, which can be worth the last ~10% in some applications because C compiler scheduling is suboptimal. KOS-maths temporarily fills that gap for bulk operations. Falco recommends combining SH4ZAM, SH4DER-PVR and KOSMOS Maths, and calls that combination the closest thing the Dreamcast scene has to the N64 Tiny3D library. https://x.com/falco_girgis/status/2134332716606697480

@JiltedValkyrie likewise recommends SH4ZAM, SH4DER-PVR and Kosmaths together: SH4ZAM supplies transforms used for skinning; SH4DER-PVR has performance work for skinned and boned characters. Reported 40k vertices at 30 fps. https://x.com/JiltedValkyrie/status/2134136839405510808
