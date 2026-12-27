# BBA dcload-ip development workflow

Japanese write-up of a "burn once, then develop over LAN" loop using the Dreamcast broadband adapter, DreamSDK, dcload-ip and dc-tool-ip.

- Title: ドリームキャストの実機開発を「焼かずに」回す ― ブロードバンドアダプター用 開発・デバッグツールを公開
- Author: いわ
- Language: Japanese
- Article date: 2026-11-01
- URL: https://note.com/iwa_30/n/n8404519dbba4
- Code: https://github.com/iwa-kasoutuuuuuka/Dreamcast-Dev-Tools-for-BBA
- Both checked during research: HTTP 200

Local BBA and RTL8139 documents: [`files/kochise/LAN/DOCS/`](../files/kochise/LAN/DOCS/), including [`bba_manual.pdf`](../files/kochise/LAN/DOCS/bba_manual.pdf).

## Workflow

- Uses the broadband adapter HIT-0400 / HIT-0401, DreamSDK, dcload-ip and dc-tool-ip. The dcload-ip disc is burned once; later builds are sent over LAN.
- The LAN adapter HIT-0300 is about 1 MB/s and more unstable, so the BBA is recommended.
- Features: run a program seconds after build; show `printf` on the PC and save the log; read and write PC files through `/pc/`; serve `/cd/` from a PC ISO with `-CdDir` style hosting, so game files can be read without burning; GDB breakpoints and variable inspection on hardware; VS Code F5 builds, transfers and starts debugging.
- GDB: include `<arch/gdb.h>` and call `gdb_init()` at startup so the program waits for the debugger.

## dcdev button commands

- L+R+A saves a BMP screenshot to the PC
- L+R+X backs up VMU saves to the PC
- L+R+Y restores them and overwrites same-named saves
- L+R+B shows a timing profile
- Can also reload images or text edited on the PC

## Limits and cautions

- dcload has no encryption and no authentication. The Windows dc-tool-ip makes the whole drive it was started from visible to the Dreamcast. Use it only on a trusted LAN.
- The program must fit in 16 MB.
- CDDA tracks cannot be read from the PC, so final checks should use a real disc.
- Status stated by the author as of 2026-11-01: builds, boot-disc creation, scripts, and 46 dcdev tests in a simulated environment were checked. A full pass on real hardware with a BBA had not yet been done.
