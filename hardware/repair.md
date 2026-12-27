# Repair and maintenance notes

Community repair measurements and diagnostics. These are **not** Sega service-manual values. Summaries only; follow the linked articles for the original wording and photos.

The EU service manual and VA0 sheets remain the official local copies: see the Service manuals section of [`README.md`](../README.md). Early VA0 boards take a 5 V BIOS flash; VA1 and VA2.1 take 3.3 V.

## Japanese maintenance and repair guide

- Title: ドリームキャスト維持/修理関連情報 (Dreamcast maintenance and repair information)
- Language: Japanese
- URL: http://pso.aa2.netvolante.jp/dreamcast_repair/REP_01.HTM
- Checked during research: HTTP 200

Translated technical details:

- Disc-holder check: the rubber face of the disc holder should sit about **1.1 mm** above the drive surface, be level with that surface, and be firmly fixed to the spindle motor shaft. If not, the holder can cut circumferential scratches into the disc.
- Do not power the console if the spindle is seized, very heavy, or makes a grinding "kari-kari" sound. A broken brush may be jammed or shorted, and powering it can cause further damage.
- Lid switch: closing the lid should show the "checking, please wait" message. If it does not appear, disappears, or flickers, suspect lid-switch contact failure. Pressing the rear-right of the lid, above the switch, can reveal intermittent contact.
- After the check message starts, open the lid briefly. If the disc is not spinning, suspect a shorted spindle motor and power off. If the pickup has not moved from the inner position it was pushed to, suspect a shorted sled motor and power off.
- With the top case off and no disc, close the lid switch. After the sled stops, the lens should move up and down for focus, and a red laser should be visible. Failure of either suggests a broken pickup flat cable or a BTL driver fault.
- Spindle torque: if the spindle does not turn, or turns slower than 3 revolutions per second, suspect a worn spindle motor or the BTL driver.
- Motor resistance, measured with the shaft stopped, at several angles through one rotation: a good **spindle motor is about 18–19 Ω**, a good **sled motor about 7–8 Ω**. Large deviation, or a large change with angle, suggests a bad motor. A reading near 0 Ω at some angle means a broken brush is shorting the motor. A 3 V battery can be used to see whether the motor starts from different angles.
- Both motors are brushed. The guide suggests adding a fuse in one motor lead to protect the BTL driver if a brush shorts. Insulate the fuse if it sits on metal.
- Controller-port fuse resistor: the controller board has two axial resistor-like parts. The fuse is the one marked with the fuse symbol and **`F1`**, with a green fourth band. The other is an ordinary resistor marked `R1`. A continuity check that fails means the fuse is open. Some units use a polyfuse instead.
- Replacement given by this guide: **0.25 W / 0.39 Ω** fuse resistor, or a glass fuse rated 125–250 V / 0.5–1.5 A. Bridging the fuse lets the controller work, but a sustained short can damage the main board, so the guide says never to bridge it. Find the cause, or the fuse will blow again.
- Removing the controller-port board's flat cable disconnects the backup battery from the main board, so the clock backup is lost.
- Clock backup battery: a **rechargeable lithium** coin cell. Original sizes vary, including 2020, 2032 and 2430. A replacement of similar size and capacity is acceptable. Do **not** substitute a primary CR manganese-dioxide coin cell. The guide says never to use one.
- Laser power adjustment uses a roughly 3 mm trimmer near the pickup flat-cable connector. Adjustment range is about 2 Ω to about 1,500 Ω, or up to about 5,300 Ω on some units. If the laser and BTL receiver are healthy, the trimmer is typically about 1,100 Ω.

## Japanese controller-board repair log

- Title: ドリームキャストコントローラー動かない問題修理
- Language: Japanese
- URL: https://ameblo.jp/synergywave/entry-12885698155.html
- Checked during research: HTTP 200
- Date: the page image path is dated 2025-02-09, and the text refers to Feb 8, 2025.

Additional details:

- Three related faults are treated together: controller-board fuse open (controllers dead), backup battery **ML2032** (date resets), and a **47 µF 16 V** capacitor (controller misbehavior).
- The author suspects inserting or removing a vibration pack blew the controller-board fuse, after which the ML2032 stopped charging and the clock was lost. The battery also ages on its own.
- The original fuse looked like a resistor and, once blown, read OL. A good fuse measured 0.002 Ω.
- The replacement used was a polyswitch, described as resetting after about 30 seconds unpowered. Marking given: XF050, described as 0.50 A, with a 72 V maximum rating as written by the author.
- The original ML2032 is spot-welded, so the author fitted a socket instead of trying to replace the cell by spot welding.
- The controller board is held by four screws and connects by one flat cable and one connector. The fan power connector beside the short flat cable is easy to damage.

This agrees with the Japanese repair guide that the controller fuse can be a polyfuse on some units, and adds the ML2032 marking and the 47 µF capacitor.

## French Metagames repair articles (Kochise mirror)

French community repair articles archived in Kochise/dreamcast-docs. The copies below were fetched from GitHub during research and returned HTTP 200. The original Metagames site was not independently checked.

### Réparation d'une Dreamcast — Robocop, Dec 8, 2003

https://raw.githubusercontent.com/Kochise/dreamcast-docs/master/HARDWARE/DOCS/RepairGuide/Article94_Reparation-d-une-Dreamcast.htm

- A dead controller port is often the resistor beside the ribbon cable. The article gives **1/4 W, 4.7 or 5.1 Ω**.
- **This value conflicts with the Japanese guide's 0.39 Ω fuse resistor.** Record both as published values for possibly different revisions or different parts. Do not merge them into one specification.
- Random reboots during play are attributed to heat. Clean a dirty or blocked fan. A noisy fan can be replaced or lightly oiled.
- The power-supply connector oxidizes and can cause heating and reboots. Clean the contacts with fine sandpaper or contact cleaner, not oil. The article also mentions aluminum foil as a contact shim, which is a crude repair.
- Read problems: check the disc, clean the lens, then inspect the lens motors and gears. Dirty gears can be cleaned; damaged gears mean replacing the optical block.
- Credits mention cleaning the lid-open sensor and renewing processor thermal paste.

### TUTORIAL REBOOT INTEMPESTIF SUR DREAMCAST — CABOU, Oct 6, 2004

https://raw.githubusercontent.com/Kochise/dreamcast-docs/master/HARDWARE/DOCS/RepairGuide/Article187_TUTORIAL-REBOOT-INTEMPESTIF-SUR-DREAMCAST.htm

- Random reboots that return to the system menu, the same behavior as opening the lid, are often a bad lid-open switch contact. Regular reboots are more likely thermal, and this procedure is not for those.
- The author suspects slamming the lid causes the switch to fail.
- Diagnosis: remove the optical block and its lower aluminum plate, solder two wires to the lid switch, and bring them out the rear vents to an external switch. The switch has four legs; either pair, or a diagonal pair, can be used. If the external switch stops the reboots, the lid switch is the cause.
- Permanent repair: the original switch is not sold as a spare. Fit a flat miniature tact switch on the inside rear, shimmed with plastic so the closed lid just clicks it without forcing it. The author used two layers of phone card. Wire it back to the original switch pads, optionally through a small two-pin connector so the top shell can be removed later.

## Japanese VA1 BIOS dump notes

- Title: Dreamcast BIOS dump article
- Language: Japanese
- URL: https://milkchoco.info/archives/13569
- Checked during research: HTTP 200
- Page image path is dated 2026-05.

Preservation summary (not a programming manual):

- Target is VA1 BIOS **MPR-21931**, **IC501**. The adjacent IC502 is the flash.
- A successful dump had CRC **89F2B1A1**, matching MAME `mpr-21931.ic501`. The chip marking read MPR-21931-X2.
- The flash read is 256 KB; keep the last 128 KB. The article includes a PowerShell slice of bytes 131072 through 262143.
- Flycast and Redream ran with the BIOS. The author notes newer emulators can generate flash, so an existing `dc_nvmem.bin` may be reused.
- Surface-mount BIOS pins were troublesome to seat in the reader.

See also [`hardware/memory.md`](memory.md).
