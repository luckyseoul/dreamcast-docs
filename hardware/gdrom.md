# GD-ROM

Yamaha GD-ROM drive (GigaDisk, ~1 GB Mode 1).

## Local Docs
- [Hardware Specification Outline](../files/official/Dreamcast_Hardware_Specification_Outline.pdf)
- Manuals & controller datasheets: [`files/gdrom/`](../files/gdrom/)
  - [`gdrom-manual.pdf`](../files/gdrom/gdrom-manual.pdf)
  - OTI / CXD part PDFs in the same folder
- Offline RE: [`files/mcpp/gdrom.html`](../files/mcpp/gdrom.html)

## Interface
- Via G1 bus through HOLLY
- CAV speeds 4x-12x
- Digital audio output to AICA
- Boot process loads IP.BIN from data track

## DMA note

AVcast documents that PVR-DMA / DMAC channel 0 shares arbitration with GD-ROM reads and hangs on disc I/O. Use store queues for TA / YUV uploads while the drive is in use. See [`software/avcast.md`](../software/avcast.md) and [`reverse-engineering/quirks.md`](../reverse-engineering/quirks.md).

Drive mechanical checks (holder height, motor resistances) are in [`hardware/repair.md`](repair.md).
