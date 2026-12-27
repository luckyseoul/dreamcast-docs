# Emulators (for RE validation)

Source trees are living projects (not bulk-vendored). Use them alongside the offline manuals in `files/`:

- Flycast — active, multiplatform (flyinghead/flycast)
- redream
- WashingtonDC
- Deecy (Zig)
- Historical: reicast

Offline architecture notes useful when validating emulator behavior:

- [`files/mcpp/copetti-dreamcast.html`](../files/mcpp/copetti-dreamcast.html)
- [`files/official/DreamcastDevBoxSystemArchitecture.pdf`](../files/official/DreamcastDevBoxSystemArchitecture.pdf)

## What emulators do not model

dcsplat measured PowerVR render time on a PAL Dreamcast over VGA. Flycast reported about 7 ms for splat counts whose real-console autosort times ran from 64 ms to 1,049 ms, because Flycast does not model PowerVR fill rate or sorting cost. Console measurements: [`software/dcsplat.md`](../software/dcsplat.md).

Japanese KallistiOS samples on macOS 27 ran in Flycast by opening the ELF directly: [`tools/toolchain.md`](toolchain.md).
