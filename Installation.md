# Installation

## Flatpak (recommended)
GooSlicer is packaged as a Flatpak (`io.github.mooseontehloose.GooSlicer`). To build and install it from a checkout:

```sh
git clone https://github.com/MooseOnTehLoose/gooslicer.git
cd gooslicer
flatpak install --user flathub org.flatpak.Builder
scripts/build-flatpak.sh
flatpak run io.github.mooseontehloose.GooSlicer
```

The script builds the app, installs it for the current user and writes a bundle to `dist/GooSlicer.flatpak`. To install that bundle on another machine:

```sh
flatpak install --user GooSlicer.flatpak
```

### Permissions
| Permission | Why |
|---|---|
| `wayland`, `fallback-x11`, `ipc`, `dri` | the window and the OpenGL 3D view |
| `network` | finding printers (UDP broadcast), control (WebSocket), uploads (HTTP), the camera (RTSP) |
| `~/.wine:ro` | reading your SatelLite profiles the first time; see [SatelLite Profiles](SatelLite-Profiles) |

Models and `.goo` files are opened and saved through the desktop's file portal.

If SatelLite is installed somewhere other than `~/.wine`, let GooSlicer read it once:

```sh
flatpak override --user --filesystem="/path/to/SatelLite:ro" io.github.mooseontehloose.GooSlicer
```

## From source
Requires Python ≥ 3.12.

```sh
python3 -m venv .venv
.venv/bin/pip install -e '.[test]'
.venv/bin/gooslicer
```

The dependencies (PySide6, numpy, scipy, trimesh, manifold3d, shapely, PyOpenGL, PyAV and others) are listed in `pyproject.toml` and install as wheels.

## Command-line tools
Installing GooSlicer also gives you:
- `elegoo-goo`: inspect `.goo` files, extract layers as images, build `.goo` files
- `elegoo-lan`: discover printers, upload files and start prints from a terminal

Run either with `--help` for the commands.
