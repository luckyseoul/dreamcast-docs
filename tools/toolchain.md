# KallistiOS toolchain notes

Living upstream setup notes. KallistiOS itself is not vendored here; see [`software/kos.md`](../software/kos.md).

## Apple Silicon / macOS 27 (Japanese write-up)

- Title: Dreamcast開発環境をMacに入れた話（KallistiOS＋GCC 15.2、macOS 27）
- Language: Japanese
- URL: https://note.com/akipoo/n/nf398886264da
- Checked during research: HTTP 200
- Shared by @akipoo, 2026-12-27: https://x.com/akipoo/status/2137148566758207797
- Article timestamp shown as 2026-12-27 20:28; the note.com timezone was not confirmed.

Apple Silicon MacBook Air, macOS 27, native KallistiOS. Translated summary:

- KOS v2.2.x with GCC 13.2 does not match the macOS 27 SDK, including a C++ locale conflict. Use KallistiOS master, stable profile, GCC 15.2.0. The chain directory is kos-chain; copy `Makefile.dreamcast.cfg` to `Makefile.cfg`.
- Homebrew gettext is keg-only and is not linked into `/opt/homebrew/include`. Adding its path to `CPATH` then collided with GCC gettext macros. Fix: enable `disable_nls=1` in kos-chain `Makefile.cfg`, and add the gettext keg-only paths to `CPATH` and `LIBRARY_PATH`.
- GCC 15.2 `plugin.cc` failed because `RTLD_NOW` was undeclared. Fix: add `#include <dlfcn.h>` immediately after `#include "plugin.h"` in `gcc-15.2.0/gcc/plugin.cc`.
- kos-ports: macOS `install` lacks GNU `-D` and `-t`, which stb_image, SDL_ttf and freetype expect. Install coreutils and put its `gnubin` first on `PATH`.
- libzip download from libzip.org failed with curl error 35 (SSL). The tarball was taken from the GitHub mirror.
- raylib4dc needs functions KOS does not provide, including `pthread_attr_setschedpolicy`, and `dlfcn.h`. It was left unbuilt.
- Source `environ.sh` before every build. Building GCC from source takes tens of minutes.
- Samples ran in Flycast by opening the ELF directly. Writing the PVR framebuffer directly flickered. `PVR_CULLING_NONE` drew back faces.

## Float ABI used by recent homebrew codecs and audio

AVcast and Audio Lab both say to build KallistiOS with `-m4-single`, never `-m4-single-only`. On Windows MSYS2, AVcast says to use `MSYSTEM=MINGW64` or KOS falls back to `-m4-single-only`. See [`software/avcast.md`](../software/avcast.md) and [`hardware/aica.md`](../hardware/aica.md).
