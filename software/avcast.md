# AVcast

Hybrid SH-4 + PowerVR2/HACC video codec layer and player by @JiltedValkyrie. Living upstream (not vendored here). Uses SH4ZAM / KOSMOS Maths acceleration and Audio Lab for stereo, Pro Logic II, and binaural headphone output.

- Repository: https://github.com/JiltedValkyrie/avcast
- Announcement (2026-12-25): MPEG-2 and Pro Logic II decoding playable on real Dreamcast hardware. https://x.com/JiltedValkyrie/status/2136616727240667326
- v0.1.2 (2026-12-27): native H.264 playback, plus MPEG-1 alongside MPEG-2. MP4 playback uses a custom assembly decoder. H.264 is offered as a compact alternative to VQ video. MP4 size is restricted because decoding is software. A 44-minute video fits below 200 MB. https://x.com/JiltedValkyrie/status/2137107074198769716

See also [`hardware/holly.md`](../hardware/holly.md), [`hardware/aica.md`](../hardware/aica.md), [`software/sh4zam.md`](sh4zam.md), and [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

## Decode and upload

From the AVcast README:

- Decode produces planar YUV420 on the SH-4.
- MPEG-2 uses `ksma_idct8x8_int32`, reported 1.50x: 23.0 ms → 15.4 ms at 320x240, within 1 LSB.
- MPEG-1 uses a quarter-scale `ksma_idct2x2_q4_regs` path.
- H.264 uses a shift-add 6-register quarter-pel kernel, 1.70x: 50.5 ms → 29.8 ms at 640x480, bit-exact.
- Frames are uploaded through the Holly `PVR_TA_YUV_CONV` FIFO with `shz_sq_memcpy32`. The README says never `sq_cpy` and never PVR-DMA channel 0.
- VRAM holds a multi-slot `X32_STRIDE` YUV422 ring. Display is one `OP_POLY` YUV422 quad, with an optional 2-quad ACC2 post effect.
- 320x240 YUV420 is 112.5 KB per frame.
- Dreamcast FFmpeg patches trim FFmpeg 7.1 FFT tables and apply the qpel kernel.

## Measured VDEC times

- MPEG-2 320x240: VDEC 26.2 ms before the int32 IDCT, about 18.6 ms after. Primary 25–30+ FPS codec.
- MPEG-1 1080p decoded to 480x270: VDEC 96.7 ms, about 8–10 FPS. Transcode to 320x240 or 480x270 for 24–30 FPS.
- H.264 640x480: VDEC 149.5 ms, CPU-bound, about 6–8 FPS.

## Recommended encodes

- MPEG-2 at 320x240 or 480x270, 24–30 fps, 800–1500 kbps, with WAV 22050 Hz or 44100 Hz stereo PCM16.
- H.264 direct: at most 320x240, 24 fps, `-tune fastdecode`, AAC-LC stereo.

## Build and disc notes

- Never use PVR-DMA / DMAC channel 0 alongside GD-ROM. Channel 0 shares arbitration with GD-ROM reads and hangs on disc I/O. Use store queues (`sq_lock` + `shz_sq_memcpy32`) for `PVR_TA_YUV_CONV` and TA submission, with `dma_enabled = 0`.
- Build KallistiOS with `-m4-single`, never `-m4-single-only`. On Windows MSYS2, use `MSYSTEM=MINGW64` or KOS falls back to `-m4-single-only`.
- Disc image: `mkdcdisc -N` for an unpadded GDemu CDI.
