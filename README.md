<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/eternal-logo-dark.png">
    <img alt="Prusa Firmware Eternal" src="docs/images/eternal-logo-light.png" width="420">
  </picture>
</p>

> ## ⚠️ Unofficial community fork. Not made, reviewed, endorsed or supported by Prusa Research.
> **Prusa Firmware Eternal** is an independent hobby project by a printer owner (with AI assistance). Prusa Research
> has no involvement in it. "Prusa" is a trademark of Prusa Research a.s. and is used here only to say which printers
> and which upstream firmware this is based on. Do not contact Prusa support about problems with this firmware, and
> expect that flashing it may affect your warranty and support eligibility. You flash it at your own risk.
>
> It adds extra MK3S/MK3S+ features (SD-card EEPROM backup, junction deviation, experimental input shaping, a
> no-MMU build and more) on top of upstream [Prusa-Firmware](https://github.com/prusa3d/Prusa-Firmware).
> Read [CUSTOM_CHANGES.md](CUSTOM_CHANGES.md) before flashing. For official firmware, use
> [Prusa Drivers](https://www.prusa3d.com/drivers/).
<br>

# Prusa Firmware Eternal

Prusa Firmware Eternal is a community-modified version of the firmware for the **Original Prusa i3 MK3S / MK3S+**,
made by an MK3S+ owner who likes these printers and wanted to keep improving them.

It is based on [Prusa-Firmware](https://github.com/prusa3d/Prusa-Firmware) (upstream commit `f3e0dfd`: the 3.14.1
release plus 59 later upstream commits), which is in turn based on [Marlin 1.0.x](https://github.com/MarlinFirmware/Marlin/)
by Scott Lahteine (@thinkyhead) et al. Like them it is distributed under the [GNU GPL 3 license](LICENSE).

**Target printer:** MK3S / MK3S+ (the `MK3S` variant, English only). Other variants in the tree (MK3, MK2.5/S, ...)
come from upstream and have not been built or tested here.
<br><br>

## New Features

| Change | Default |
|---|---|
| SD-card **EEPROM backup / restore** (Settings, last entry), works with OctoPrint's Marlin EEPROM Editor | on |
| **Junction deviation** (`M205 J`) | off |
| **Settings that stick**: `M500`/`M501`/`M502` also handle junction deviation and input shaping | on |
| **`M290 Z`** live babystep from G-code | on |
| **Cool nozzle during mesh bed leveling** (`M594 S170` or Settings, Mesh bed leveling), restores and waits afterwards | off |
| **Experimental ZV input shaping** (`M593`) | off at boot |
| **No-MMU build**: all MMU code removed, about 20 KB smaller | separate hex files |
| **"Print from host"** menu entry for OctoPrint (replaces "Set Ready") | on |
| **Status line says `Printing` / `Paused` / `Busy` / `Idle`** instead of "Prusa i3 MK3S OK." | on |
| **Linear Advance K** in the Tune menu | on |
| **PETG preheat 250 C** (stock is 230 C) | on, `_stock_temps` files keep 230 C |
| Planner speedup, small bug fixes, extra `M115` capability lines | on |
| English only, version number = 3.14.1-*commit count* | |

See [CUSTOM_CHANGES.md](CUSTOM_CHANGES.md) for full details, which hex file to pick, and what has and has not been
tested on a real printer. Read it before flashing.

<br>

## Getting the Firmware

Pre-built `.hex` files are attached to the [Releases](../../releases) page of this repository. They are built by the
maintainer, not by Prusa, and not signed. If you would rather not trust a binary, build it yourself (below).

To flash a `.hex` file, use the firmware flashing tool in PrusaSlicer (Configuration, then Flash Printer Firmware) or
any other method you already use for custom firmware. Run `M503` first and keep the output so you can restore your
settings if anything goes wrong.
<br><br>

## Support and Bug Reports

- This project is **not** supported by Prusa Research. Please do not report its problems to Prusa.
- Report bugs and ask questions in this repository's issues. Say which hex file or commit you used, and whether you
  have an MMU.
- It is a hobby project, so expect slow and best-effort answers.
- If a bug also exists in stock firmware, reporting it upstream at
  [prusa3d/Prusa-Firmware](https://github.com/prusa3d/Prusa-Firmware) is the right place for that part.

For official, supported firmware go to [Prusa Drivers](https://www.prusa3d.com/drivers/).
<br><br>

# Build

Build it yourself on Linux or Windows: the steps are in [build_instructions.md](build_instructions.md).
<br><br>

# Credits and license

GPL-3.0, same as upstream. Built on the work of Prusa Research and its contributors, Marlin, GRBL, vdidon (SD EEPROM
backup code) and cp2004's OctoPrint-EEPROM-Marlin plugin. Much of the code and testing of this fork was done with an
AI assistant (Claude), so review it like any other unreviewed patch set. Details are in
[CUSTOM_CHANGES.md](CUSTOM_CHANGES.md).
