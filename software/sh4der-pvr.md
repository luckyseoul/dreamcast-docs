# SH4DER-PVR

Performance-oriented PowerVR submission and texture-paging library by @JiltedValkyrie. Living upstream (not vendored here).

- Repository: https://github.com/JiltedValkyrie/SH4DER-PVR
- PVR Hacks demo disc: https://github.com/JiltedValkyrie/SH4DER-PVR/releases/tag/PvrHacksDemo(cdi)
- Companion math: [KOSMOS Maths](https://github.com/JiltedValkyrie/kosmaths) (`ksma_` prefix; bridge to SH4ZAM)

See also [`hardware/holly.md`](../hardware/holly.md), [`hardware/hacc.md`](../hardware/hacc.md), [`software/sh4zam.md`](sh4zam.md), and [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

## Geometry submission: `ksma_sqsend` vs `pvr_prim`

PVR Hacks demo disc, 2026-12-09: SH4DER-PVR warns when `pvr_prim` is used to send geometry and points to KOSMOS Maths `ksma_sqsend`, the single polygon header, and the triangle-strip senders. The author says switching saves roughly 30% of render time.

https://x.com/JiltedValkyrie/status/2130794204326506621

## Bidirectional PVR DMA texture paging

2026-12-11: the PowerVR DMA channel moves textures both ways, RAM to VRAM and VRAM to RAM, while the SH-4 keeps running.

https://x.com/JiltedValkyrie/status/2131467665134796860

Real Dreamcast, 100 HUD swaps, KallistiOS `pvr_mem` versus a RAM-side slot allocator:

| Operation | pvr_mem average / worst | Slot allocator average / worst |
|-----------|-------------------------|--------------------------------|
| Allocate | 7.9 / 20.7 µs | 1.3 / 1.7 µs |
| Free | 7.0 / 9.8 µs | 1.5 / 2.0 µs |

The author describes this as 5–6x faster. Purpose: VRAM is 8 MB and tends to run out before the 16 MB of RAM. Instead of dropping a texture and rereading it from the GD-ROM, an unseen texture is moved to spare RAM and brought back by DMA, avoiding a disc seek and a hitch.

Measured throughput: download (VRAM to RAM) about 35 MB/s, 0 of 524,288 bytes wrong. Upload (RAM to VRAM) 28 MB/s, over 100 spike tests. The CPU writes the source cache lines back, sets addresses, starts the transfer, and continues. Completion is signaled by the DMA interrupt rather than by polling.

Calls:

- `sh4der_pvrx_vram_upload_start(vram, src, bytes, area)`
- `sh4der_pvrx_vram_upload_busy()`
- `sh4der_pvrx_vram_upload_end()`
- blocking `sh4der_pvrx_vram_upload(vram, src, bytes, area, timeout_us)`
- matching download calls

Buffers must be 32-byte aligned and lengths must be whole 32-byte units. There is one channel, so a new start is refused while a copy is running; give the channel one owner. The download path now invalidates only the written range instead of purging the whole cache, which returns 16 KB of RAM that the old KallistiOS purge pulled in. The upload side is about 600 bytes of code.

Do not confuse this PVR texture-paging channel with PVR-DMA / DMAC channel 0. AVcast documents that channel 0 shares arbitration with GD-ROM reads and hangs on disc I/O. See [`software/avcast.md`](avcast.md).

## Related demos

- Library combination (2026-12-18): SH4ZAM + SH4DER-PVR + Kosmaths; 40k vertices at 30 fps. https://x.com/JiltedValkyrie/status/2134136839405510808
- Stencil shading (2026-12-19): full-level stencil shading with 40K vertices, Doom 3 style case, with a note to dial settings back. The post said the HACC shader language was coming in 2027; the library itself was published in alpha on 2026-12-22. https://x.com/JiltedValkyrie/status/2134399937005637904
- Halo port lessons (2026-12-22): Xbox Covenant AI was the largest bottleneck because the SH-4 does transform and lighting plus collision and AI; meshes had to be hand-decimated and given custom LODs; custom vertex sorting and culling were needed; resident code did not fit and had to be approximated. https://x.com/JiltedValkyrie/status/2135604178609222056
- CD-R boot (2026-12-23): CD-R loading for Halo was fixed on main after a suggestion to check `mkdcdisc` flags. An earlier post the same day said CD-R was not playable and GDemu or Flycast should be used meanwhile. The exact flag change is not stated in the post. https://x.com/JiltedValkyrie/status/2135899700905599271 and https://x.com/JiltedValkyrie/status/2135831031726977103
