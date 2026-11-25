# Development

## Setup
```sh
git clone https://github.com/MooseOnTehLoose/gooslicer.git
cd gooslicer
python3 -m venv .venv
.venv/bin/pip install -e '.[test]'
.venv/bin/gooslicer
```

## Tests
```sh
.venv/bin/python -m pytest      # core tests
scripts/test-gui.sh             # everything, including OpenGL tests, on a virtual X server (needs xvfb-run)
```

LAN features are tested against a printer simulator (`tests/sim_printer.py`). Some tests need data that isn't in the repository and are skipped without it:
- `samples/`: SatelLite-sliced reference files
- `captures/`: runtime captures from a real printer
- `GOOSLICER_SATELLITE_DIR`: a SatelLite install folder, for the template tests

`GOOSLICER_PROFILE_INI` points GooSlicer at an `officialPlatform.ini` to read in place, without copying it.

## Code layout
| Path | Contents |
|---|---|
| `gooslicer/` | Qt-free core: profiles, mesh repair, scene, hollowing, supports, Auto Position, slicer, CPU and GPU rasterisers, estimates |
| `gooslicer_qt/` | PySide6 desktop app |
| `elegoo_goo/` | `.goo` file reader and writer |
| `elegoo_lan/` | SDCP V3 LAN client: discovery, WebSocket control, HTTP upload, camera |
| `tests/` | unit and GUI tests, plus the printer simulator |
| `flatpak/` | Flatpak manifest, desktop entry, metainfo, icon |

## Specifications
The specifications in the repository were written before the code for each part. Every fact is tagged with how it was established (observed in SatelLite, seen at runtime on a printer, inferred, or GooSlicer's own design).

1. [Static inventory](https://github.com/MooseOnTehLoose/gooslicer/blob/main/01-static-inventory.md)
2. [LAN / SDCP protocol](https://github.com/MooseOnTehLoose/gooslicer/blob/main/02-lan-sdcp-spec.md)
3. [`.goo` format](https://github.com/MooseOnTehLoose/gooslicer/blob/main/03-goo-format-spec.md)
4. [Desktop app plan](https://github.com/MooseOnTehLoose/gooslicer/blob/main/04-desktop-app-plan.md)
5. [Slicing](https://github.com/MooseOnTehLoose/gooslicer/blob/main/05-slicing-spec.md)
6. [Support and hollow defaults](https://github.com/MooseOnTehLoose/gooslicer/blob/main/06-support-hollow-defaults-spec.md)
7. [Hollowing and drain holes](https://github.com/MooseOnTehLoose/gooslicer/blob/main/07-hollow-drain-spec.md)
8. [Supports](https://github.com/MooseOnTehLoose/gooslicer/blob/main/08-supports-spec.md)

## Flatpak
`scripts/build-flatpak.sh` builds, installs and bundles the app. `scripts/build-flatpak.sh --deps` also regenerates `flatpak/python3-deps.json` (pinned wheels) from the versions installed in `.venv`.

## License
[MIT](https://github.com/MooseOnTehLoose/gooslicer/blob/main/LICENSE).
