# GooSlicer

GooSlicer is a native Linux slicer and printer controller for **ELEGOO Saturn 4** MSLA resin printers (Saturn 4, Saturn 4 Ultra, Saturn 4 Ultra 16K). It replaces the Windows-only ELEGOO SatelLite workflow:

**import → orient and arrange → hollow and drill drain holes → support → slice to `.goo` → send, print and watch over the LAN**

GooSlicer is an independent project. It is not affiliated with or endorsed by ELEGOO.

## Start here
- [Installation](Installation): Flatpak or from source
- [Getting Started](Getting-Started): first run, printer profiles, your first print
- [User Interface](User-Interface): the window, tabs, mouse and keyboard

## Using GooSlicer
- [Preparing Models](Preparing-Models): import, move, rotate, scale, Auto Position, mesh repair
- [Hollowing and Drain Holes](Hollowing-and-Drain-Holes): shells, drain holes, the void check
- [Supports](Supports): automatic EVO and tree supports, manual editing, island detection
- [Slicing](Slicing): resin profiles, print settings, CPU and GPU slicing, the `.goo` output
- [Resin Profiles](Resin-Profiles): SatelLite's library, `.satres` import and export, your own copies
- [Printer Control](Printer-Control): discovery, status, uploads, starting and stopping prints
- [Printer Camera](Printer-Camera): the live camera feed
- [Preferences](Preferences): every setting, by category
- [SatelLite Profiles](SatelLite-Profiles): where printer, resin and support profiles come from

## Help and development
- [Troubleshooting](Troubleshooting)
- [Development](Development): building, tests, code layout and specifications

## Supported printers
| Printer | Slicing | LAN control | Camera |
|---|---|---|---|
| Saturn 4 Ultra 16K | ✔ (byte-identical to SatelLite on test parts) | ✔ (tested) | ✔ (tested) |
| Saturn 4 Ultra | ✔ | ✔ (SDCP V3) | if fitted |
| Saturn 4 | ✔ | ✔ (SDCP V3) | — |

Printers that speak only the older SDCP protocol (for example the Saturn 3 Ultra) are listed when found but can't be connected.
