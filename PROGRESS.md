# Progress

- [x] Repository created
- [x] Offline PDF/HTML harvest under `files/`
- [x] Official Hardware Outline + Dev.Box Architecture + scstandards
- [x] SH-4 manuals (h14tp/h14th/h14sf)
- [x] AICA notes + ARM7 refs, Maple, GD-ROM, PowerVR, G2, VMU docs
- [x] Comstedt + Copetti HTML snapshots
- [x] Markdown indexes rewritten to local paths
- [x] Full Kochise tree archived at `/mnt/storage/models/archive/docs-mirrors/Kochise-dreamcast-docs` (not in git)
- [x] 2026 holiday homebrew techniques, hardware quirks, and non-English repair/dev notes indexed

## 2026-10-12

- EU service manual 022-EU and VA0 schematic sheets under `files/service/`
- Kochise peripheral, GD-ROM, LAN, modem, Holly/Kamui, and SH7750 manuals under `files/kochise/`
- Renesas SH-4 Software Manual REJ09B0318 Rev. 6.00, SuperH core-architecture note 04-CC-10001, and 25 SH7750 errata under `files/kochise/CPU/ERRATA/`
- VA0 5 V versus VA1/VA2 3.3 V BIOS flash noted from the mmmonkey repair write-up
- SDK tree and KOS sources still stay on `/mnt/storage/models/archive/docs-mirrors/Kochise-dreamcast-docs`

## 2026-12-27

- New [`hardware/hacc.md`](hardware/hacc.md): Holly ACC2 pixel shaders, blend law, Impulse kicks, Holly 2.42 guardrails. Alpha status; `.hacc` language is planned, text assembly is available. Source: https://github.com/JiltedValkyrie/HACC
- [`hardware/holly.md`](hardware/holly.md) cross-links HACC, SH4DER-PVR, dcsplat, AVcast, and the fill-rate caveat for full-screen blends
- New [`software/sh4der-pvr.md`](software/sh4der-pvr.md): bidirectional PVR DMA texture paging numbers, 32-byte alignment, single DMA owner, `ksma_sqsend` versus `pvr_prim`
- New [`software/sh4zam.md`](software/sh4zam.md): v0.11.0 notes; `shz_memcpy` / `memset` / `memmove` / FFT on master (no tagged release after v0.11.0 on this pass); KOSMOS Maths combination
- New [`software/dcsplat.md`](software/dcsplat.md): real-console autosort versus CPU presort table; 16x16 versus 64x64 texture cache; Flycast does not model fill rate
- New [`software/avcast.md`](software/avcast.md): MPEG-2 / MPEG-1 / H.264, `PVR_TA_YUV_CONV` via store queues, DMA channel 0 / GD-ROM hang, `-m4-single`
- [`hardware/aica.md`](hardware/aica.md): Audio Lab PLII / binaural / room reverb, with prototype / unconfirmed-on-hardware caveat
- [`hardware/maple.md`](hardware/maple.md): MaplePad v2.0 FT0–FT4 and FT8, 8 VMUs
- [`reverse-engineering/quirks.md`](reverse-engineering/quirks.md) filled with Holly 2.42 errata, DMA channel 0 hang, autosort versus presort, and related measurements
- New [`hardware/repair.md`](hardware/repair.md): Japanese repair guide, Japanese controller-board log, French Metagames articles (0.39 Ω versus 4.7/5.1 Ω recorded separately), VA1 BIOS dump notes
- New [`tools/toolchain.md`](tools/toolchain.md) and [`tools/bba-dcload.md`](tools/bba-dcload.md) from Japanese development write-ups
- [`official/sdk.md`](official/sdk.md): French SDK index, VMU SDK article, Japanese Shinobi/Kamui thread (manuals not compared with the Kochise disk on this pass)
- Third-party libraries stay upstream; SDK dumps still stay off git

_Updated 2026-12-27_
