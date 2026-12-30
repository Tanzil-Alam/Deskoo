# Deskoo — KiCad schematic spec

Format per Sir via TANZIO: KiCad source + PDF/PNG export. Prepare-only.

## Tooling status (checked 2026-12-29)

KiCad is **not installed** in Kanzio's VM (`kicad`, `kicad-cli`, `eeschema` not found), so no `.kicad_sch` was produced — a hand-written file could not be opened/verified/exported here and would risk being a faked native format. Remaining step: create the KiCad project from the exact spec below on a machine with KiCad, run ERC, then export PDF/PNG from KiCad and replace the interim exports.

Interim readable exports genuinely produced here from `schematic.svg` via LibreOffice: `schematic.pdf`, `schematic.png` (plus the SVG itself). These are **not** KiCad exports.

## KiCad recreation instructions (general)

1. New KiCad project named as the repo; single-sheet schematic, A4 landscape, title block: project name, date, "Prepare-only — not for fabrication".
2. Use generic/module symbols (no PCB footprints assigned unless Sir confirms a PCB): a rectangular module symbol per board/module below with exactly the named pins, `Device:R`/`Device:LED`/`Switch:SW_Push`/`power:GND`/`power:+3V3`/`power:+5V` where listed.
3. Wire exactly the net table below; add net labels as named; common GND net everywhere stated; power flags (PWR_FLAG) on supply nets to satisfy ERC.
4. Add text notes for every "TBC/unconfirmed" item — do not wire invented connections for them; leave those pins unconnected with no-connect markers and a note.
5. Run ERC, resolve/annotate every warning, export PDF (File > Plot) + PNG, verify exports open and match this spec pin-for-pin before any upload (Sir's explicit yes required for GitHub).

## Symbols / pins

- U1 ESP32/ESP32-C3 board (exact board NOT STATED — module symbol, note): GPIO8, GPIO9, GPIO21, GPIO5, VCC_TBC, GND
- U2 SH1106 OLED 128x64 I2C 0x3C (size/colour/pin-order TBC): SDA, SCL, VCC_TBC, GND
- U3 Touch device, TTP223-type per code comment (exact device TBC): OUT, VCC_TBC, GND
- BZ1 Active buzzer (form/voltage/driver TBC): IN/+, GND (note: confirm driver need)
- Power source symbol: **not drawn as a part** — text note only until Sir confirms USB/battery/charger

## Net table (verified signal pins: Keychain-Robot.ino Wire.begin(8,9), touch GPIO21 active-HIGH, buzzer GPIO5 active-HIGH)

| Net | Connect |
|---|---|
| OLED_SDA | U1.GPIO8 — U2.SDA |
| OLED_SCL | U1.GPIO9 — U2.SCL |
| TOUCH_OUT | U3.OUT — U1.GPIO21 |
| BUZZER_DRIVE | U1.GPIO5 — BZ1.IN/+ |
| GND | U1.GND — U2.GND — U3.GND — BZ1.GND (**common-ground intent; physical wiring not stated in repo — note on sheet**) |
| MODULE_SUPPLY_TBC | U2.VCC_TBC, U3.VCC_TBC, U1.VCC_TBC — **leave unconnected + no-connect + note** until Sir confirms supply voltages/source |

Notes: printed case (7 STLs) is mechanical, not on schematic; RoboEyes GPL-3.0-or-later credit in docs, not schematic.
