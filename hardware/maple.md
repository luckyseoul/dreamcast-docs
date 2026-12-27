# Maple Bus

Sega proprietary serial peripheral bus.

## Local Docs
- [Maple patent PDF](../files/maple/MaplePatent.pdf)
- Offline RE: [`files/mcpp/maplebus.html`](../files/mcpp/maplebus.html), [`files/mcpp/maplewire.html`](../files/mcpp/maplewire.html)
- [VMU](../files/vmu/vmu.pdf)
- Official peripheral function-type manuals (Ft0–Ft11): [`files/kochise/CONTROLR/DOCS/`](../files/kochise/CONTROLR/DOCS/)
- System context: official Hardware Outline / Dev.Box Architecture under `files/official/`

## Features
- 4 ports, hierarchical (hubs), up to 7 devices per port
- ~2 Mbps
- Supports Controller, Analog, VMU, Keyboard, Mouse, Light Gun, Modem, LAN, etc.

## MaplePad v2.0

Open-source Dreamcast controller and peripheral emulator for RP2040 and RP2350, by @YveltalGriffin / mackieks. MIT.

- Announcement (2026-12-23): https://x.com/YveltalGriffin/status/2135861796682813941
- Follow-up: https://x.com/YveltalGriffin/status/2135861801069977690
- Docs: https://maplep.ad
- Source: https://github.com/mackieks/MaplePad

Implemented Maple function types:

- **FT0** controller personalities: HKT-7700 standard controller, HKT-7300 arcade stick, HKT-7500 twin stick, Konami Pop'n Music controller, PantherDC dual analog.
- **FT1** storage: 8 virtual 241-block VMUs, 1928 blocks total. VMUs can be swapped with a button or combo.
- **FT2** LCD: monochrome 128x64 SSD1306 I2C OLED, or full-color 96x64 SSD1331 SPI OLED with per-VMU palettes.
- **FT3** timer/RTC/buzzer: RV-3028-C7 RTC, works with OpenMenu VMU Time Sync to set the BIOS clock; passive piezo buzzer.
- **FT4** microphone: INMP441 and ICS-43434 I2S microphones. Listed as working with Seaman, O.to.i.Re, and voice chat in Alien Front Online and Planet Ring.
- **FT8** rumble: Performance TremorPak emulation, PWM output for ERM and coin motors.

Any virtual peripheral can be mounted in slot 1 and slot 2. New Maple Bus PIO engine by Colin Luoma. Docs claim VMUs and rumble work in all Dreamcast software without flickering or dropouts, and compatibility with Windows CE titles and homebrew.

Also: OLED menu, USB VMU Manager on Windows, turbo, four SOCD modes, stick and trigger curves.

Not yet: fishing rod, mouse and keyboard, maracas, DreamEye, a VMU connected without a controller, standalone VMU emulation. SD card saves are listed as never.
