# AICA Sound Processor

Yamaha AICA (FQ8005) with integrated ARM7DI core.

## Local Docs
- Official: [`files/official/AICA_E.pdf`](../files/official/AICA_E.pdf)
- Community notes: [`files/aica/aica.txt`](../files/aica/aica.txt), [`files/aica/aica_v08.txt`](../files/aica/aica_v08.txt)
- ARM7TDMI technical reference manuals (core used by AICA): all PDFs in [`files/aica/`](../files/aica/)
- System context: [Hardware Outline](../files/official/Dreamcast_Hardware_Specification_Outline.pdf), [Dev.Box Architecture](../files/official/DreamcastDevBoxSystemArchitecture.pdf)

## Specs
- 64 channels PCM/ADPCM/FM
- DSP, mixer, DAC interface
- 2 MB wave memory (expandable)
- RTC (battery backed)
- G2 bus interface to HOLLY
- ARM7 for driver execution (~2.8 MHz effective clock domain)

## Audio Lab (homebrew, 2026)

Native Dreamcast audio library by @JiltedValkyrie. Living upstream (not vendored here).

- Repository: https://github.com/JiltedValkyrie/audio-lab
- Announced with AVcast on 2026-12-25: https://x.com/JiltedValkyrie/status/2136616727240667326
- Credits [AICAflow](https://github.com/dfchil/AICAflow) for AICA DSP documentation and hardware test reports. No code was copied.

From the Audio Lab README:

- AICA 128-step DSP, positional voices, room reverb, Pro Logic II Hilbert matrix, binaural Woodworth ITD/ILD/low-pass.
- Advertised features: Pro Logic II, binaural headphone output, and 3D positional reverb called "Alcove Room Sound", on the AICA DSP.
- Build with `-m4-single`, never `-m4-single-only`. Use SH4ZAM math, not `<math.h>`, in runtime audio headers.
- Do not send `AL_OUTPUT_PLII_RECEIVER` anti-phase rear buses to headphones. Use `AL_OUTPUT_HEADPHONES_BINAURAL` with the AICA room ring.

**Prototype / hardware confirmation.** The README says to check the maturity page before assuming a module or DSP path is confirmed on physical hardware. Earlier inspection found **Pro Logic II encode and mono reverb labeled prototype**. Treat DSP paths as **not fully hardware-confirmed** unless the maturity page says otherwise. The wiki page `wiki/hardware/ledger-aica.md` returned 404 during research even though it was listed; it is not cited here as a source.

AVcast uses Audio Lab for stereo, Pro Logic II, and binaural headphone output: [`software/avcast.md`](../software/avcast.md).
