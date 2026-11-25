# SatelLite Profiles

GooSlicer uses three kinds of profiles from **your own ELEGOO SatelLite install**. They stay ELEGOO's, so GooSlicer doesn't ship them.

| What | In the SatelLite install |
|---|---|
| Printer profiles | `resources/machines/printer/officialPlatform.ini` |
| Resin profiles (about 2,000) | `resources/resin/material/*.data` |
| Support templates (EVO and Tree) | `resources/script/common/**/*.satsup` |

## GooSlicer's own copy
The first time GooSlicer finds them, it **copies all three into its data folder** (about 25 MB) and reads only that copy from then on. **SatelLite can then be uninstalled.**

| Install | Copy location |
|---|---|
| From source | `~/.local/share/GooSlicer/satellite/` |
| Flatpak | `~/.var/app/io.github.mooseontehloose.GooSlicer/data/GooSlicer/satellite/` |

**Edit → Preferences → Printer** shows where the copy came from and when, with the number of resin profiles and templates.

## Finding SatelLite the first time
- GooSlicer looks in the default Wine location: `~/.wine/drive_c/Program Files/ELEGOO SatelLite` (also `ELEGOO_Satellite` and `Program Files (x86)`; `$WINEPREFIX` is honoured).
- Otherwise use **File → Locate SatelLite profiles…** and pick `officialPlatform.ini`. The resin profiles and templates are found next to it.
- **Flatpak:** the sandbox can read `~/.wine` only. For another location, grant access first:
  ```sh
  flatpak override --user --filesystem="/path/to/SatelLite:ro" io.github.mooseontehloose.GooSlicer
  ```
  Without that, the file picker exposes only the one file you pick, so resins and templates can't be found next to it.

## Updating the copy
After a SatelLite update, use **File → Locate SatelLite profiles…** (or **Copy again…** in Preferences → Printer) to refresh the copy. Folders that can't be found keep what the copy already has.

**Replace…** in Preferences → Printer copies a different folder of resin profiles or support templates over the copy.

## Upgrading from an older GooSlicer
Older versions read the resin profiles and templates from SatelLite directly. On first start, the new version copies them from wherever the old one read them, and says so in the Log.
