# Getting Started

## 1. Printer profiles
GooSlicer uses the printer, resin and support profiles from **your own ELEGOO SatelLite install**. It doesn't ship them.

- On first start it looks in the default Wine location (`~/.wine/drive_c/Program Files/ELEGOO SatelLite`).
- If they're somewhere else, use **File → Locate SatelLite profiles…** and pick the install's `resources/machines/printer/officialPlatform.ini`.
- GooSlicer copies the profiles into its own data folder the first time, so **SatelLite can be uninstalled afterwards**. See [SatelLite Profiles](SatelLite-Profiles).

The Log (View → Logs) says how many printer and resin profiles were loaded.

## 2. Choose the printer and resin
In the **Printer settings** tab (right side):
1. **Printer**: your Saturn 4 model. The ⓘ button shows its build volume and resolution.
2. **Resin profile**: the resin you're printing with. Click a star in the list to make it a favourite; favourites are listed first.
3. **Advanced settings** (folded away) holds layer height, exposures, delays, light power and where in each layer the model is cut. Choosing a resin fills them in.

## 3. Import a model
**File → Import model…** (Ctrl+I), or drop STL, OBJ or 3MF files on the window. Each model is placed on the plate and checked; problems show in the **Mesh** pane of the Models tab, where **Repair** fixes them.

## 4. Orient, hollow and support
In the **Models** tab:
1. **Auto Position** turns the part to the angle needing the fewest supports (or rotate it yourself).
2. Optionally **Hollow…** it and **Add drain holes…**.
3. **Generate supports**, then **Detect islands** to check nothing is left floating.

See [Preparing Models](Preparing-Models), [Hollowing and Drain Holes](Hollowing-and-Drain-Holes) and [Supports](Supports).

## 5. Slice
**Models → Slicing → Slice** builds the `.goo` in memory and shows the print time, resin volume, weight and cost. Then:
- **Export…** saves the `.goo` file (e.g. to a USB stick), or
- **Send to printer** uploads it over the network.

Before slicing, GooSlicer checks for sealed cavities (trapped resin) and unsupported islands and warns you about either.

## 6. Print over the network
At the top of the **Printer settings** tab: **Find printers**, pick yours, **Connect**. Uploaded files appear under **Files on printer**; select one and click **Print**. Progress, layer, time remaining and temperatures update live, and the **Camera** fold-out shows the printer's camera. See [Printer Control](Printer-Control).
