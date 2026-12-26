# Community firmware for the Prusa MK3S/MK3S+ (3.14.1-8317)

Unofficial fork of [prusa3d/Prusa-Firmware](https://github.com/prusa3d/Prusa-Firmware), based on upstream commit `f3e0dfd`
(the 3.14.1 release plus 59 later upstream commits). English only. **Use at your own risk**: this is not Prusa Research
firmware and nobody has audited it. Read `CUSTOM_CHANGES.md` before you flash.

## Which file?

| File | For |
|---|---|
| `MK3S+_custom_no_shaping.hex` | Everything below except input shaping. **Start here** if you use an MMU. |
| `MK3S+_custom_no_shaping_stock_temps.hex` | The no-shaping build with Prusa's original 230 C PETG preheat instead of 250 C. Also available as `..._noMMU_stock_temps.hex`. |
| `MK3S+_custom_no_shaping_noMMU.hex` | The same with all MMU code removed (about 20 KB smaller). Only for printers **without** an MMU. |
| `MK3S+_custom_SHAPING_experimental.hex` / `..._noMMU.hex` | The same plus experimental ZV input shaping (`M593`, off unless you turn it on). |
| `MK3S+_custom_DIAGNOSTIC.hex` | Shaping build plus a stepper load meter and stack monitor, for testing only. |

Run `M503` and keep the output before you flash. Settings normally survive flashing.

## What's in it

- **EEPROM backup / restore to SD** (Settings -> EEPROM, last entry): backup, verify, restore, undo restore. CRC-checked, never restores the serial number, refuses a backup from another printer type.
- **Marlin-style `M503`/`M500` fixes** for OctoPrint's Marlin EEPROM Editor.
- **Junction deviation** (`M205 J`), off by default (`J0` is the stock jerk logic).
- **Settings that stick**: `M500` stores junction deviation and input shaping, `M501` reads them back, `M502` resets them. Stored in EEPROM bytes the stock map lists as free; nothing is written if you don't use them.
- **Cool nozzle during mesh bed leveling** (`M594 S<C>` or Settings -> Mesh bed leveling -> Cool nozzle), off by default. Lowers the nozzle target while the bed is probed, then restores it and waits for it.
- **Status line** shows `Printing` / `Paused` / `Busy` / `Idle` instead of "Prusa i3 MK3S OK.".
- **`M290 Z<mm>`** live babystep from G-code, same offset and limits as the menu.
- **`M115` capability lines** for the community features.
- **Linear Advance K** in the Tune menu, **"Print from host"** (`//action:start`) for OctoPrint, PETG preheat 250 C (the `_stock_temps` files keep 230 C).
- **Planner speedup**: skips redundant trapezoid recalculation (about 11 to 21 % less time per G-code line on dense G-code, same output).
- **`NO_MMU` build option** (`-DNO_MMU=ON`) for printers without an MMU.
- Experimental **input shaping** (ZV), compile-time and run-time off switch.

## What has been tested

On a real MK3S+ (one printer):

- EEPROM backup, verify, restore and undo restore, and the OctoPrint EEPROM Editor.
- A 10 hour print on the no-shaping build, and 3 to 4 prints on the first no-MMU build (3.14.1-8302): menus, filament unload, no MMU entries.

In the AVR emulator only (not yet on a printer): stored settings, the `M594` setting (not the leveling itself, which needs heaters and the probe), `M290`, the `M115` lines, the newest builds (3.14.1-8317), the planner change, and input shaping.

**Not tested at all:** input shaping on a printer (start with the diagnostic build and read the load figures), crash detection, Power Panic, other printer variants.

## Credits

Prusa Research and contributors; vdidon (SD EEPROM backup/restore code, `chdir()` fix); Marlin and GRBL (junction deviation, ZV shaper); cp2004's OctoPrint-EEPROM-Marlin plugin (used to find the `M503` ordering issue). GPL-3.0, like upstream. Much of the code and testing was done with an AI assistant (Claude): review it like any unreviewed patch set.
