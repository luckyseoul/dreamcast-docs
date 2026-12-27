# Katana SDK Index

## Offline

Full multi-revision SDK trees (0.20–R9, Shinobi/Kamui sources, tools) are **not** stored in this git repository (≈3.8 GB). On this machine:

```
/mnt/storage/models/archive/docs-mirrors/Kochise-dreamcast-docs/SDK/
```

Related official PDFs that *are* in-repo:

- [`files/official/Dreamcast_Hardware_Specification_Outline.pdf`](../files/official/Dreamcast_Hardware_Specification_Outline.pdf)
- [`files/official/DreamcastDevBoxSystemArchitecture.pdf`](../files/official/DreamcastDevBoxSystemArchitecture.pdf)
- [`files/official/scstandards.pdf`](../files/official/scstandards.pdf)

Each Katana release historically contains varying sets of hardware docs, library manuals, samples, and tools. Japanese documentation predominates in early sets; later include English.

## Catalog notes (not new offline files)

These pages are indexes or historical articles. SDK dumps stay off git. Download URLs for listed archives were not extracted in the 2026-12-27 research pass.

- French SDK index: https://www.sega-dreamcast-info.com/dreamcast-develppement-sdk-library-archive — lists Windows CE Toolkit 1.1 for Dreamcast, SDK Release 9 Europe, SDK 8 Europe, Sega Library Ver.1.00J, Katana 1.0B2 dated 1998-10-06, 0.40 Pre.2, 0.20 Pre.7, the VMU SDK, and Shinobi and Kamui source. A later curl returned HTTP 403; that is not treated as proof the page is gone.
- VMU SDK article, English: https://www.sega-dreamcast-info.com/en/dreamcast-vmu-sdk-memory-card-utility
- VMU SDK article, French: https://www.sega-dreamcast-info.com/dreamcast-vmu-sdk-memory-card-utility  
  The Memory Card Utility dated Jan 12, 1999 has, in its single-density area, `0VMUSUTIL.BIN`, `.ELF` and `.MAP` with debug symbols, and refers to the Visual Memory Programmer's Guide revision 1.01. This repo already has [`files/official/02_VMS100e.pdf`](../files/official/02_VMS100e.pdf) and Kochise VMU material. Reshare: https://x.com/CombyLaurent1/status/2137261901536956740
- Japanese Shinobi/Kamui manuals (SDK 2.00J): http://www.obscuregamers.com/threads/dreamcast-sdk-translation-and-jp-shinobi-kamui-manuals.1186/  
  A 2019 thread says the US Shinobi/Kamui docs are sparse, while the Japanese SDK 2.00J manuals are better written, with diagrams and definitions of macros. US Shinobi does not mention the Fibre Library, a simple threading library that is in the SDK. The Japanese manuals were not downloaded or compared with the Kochise SDK tree on this pass. If they are already on the local Kochise disk, the addition would be a translated summary or an index entry, not a new git download.
