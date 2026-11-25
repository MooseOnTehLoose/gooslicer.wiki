# Printer Control

GooSlicer talks to Saturn 4 printers over the local network using ELEGOO's **SDCP V3** protocol (WebSocket for control, HTTP for uploads). The controls are at the top of the **Printer settings** tab and in the **Printer** menu.

## Connecting
1. **Find printers** broadcasts on your network. Printers reply within a couple of seconds.
2. If yours isn't found (another subnet, a VPN, a blocked broadcast), use **Add by IP…** with the printer's IP address (on the printer: Settings → Network).
3. Pick it under **Network printer** and click **Connect**.

GooSlicer remembers the printers it has found and preselects the one you used last. Saved printers can be forgotten in Preferences → Network.

## Status
While connected, the **Status** box shows the state, the file, layer and progress, the time remaining and the UV LED and vat temperatures.

- **Pause/Resume** and **Stop** control the current print. Stopping asks first; a stopped print can't be resumed. Pausing finishes the current layer first, which can take about a minute on the 16K.
- If the printer pauses itself before the first layer, that's usually its empty-vat check: top up the resin, then Resume or Stop.

## Files on the printer
- **Refresh** lists the files stored on the printer.
- **Send .goo…** uploads a file, with progress and **Cancel upload**.
- Select a file to **Print** or **Delete** it.

**Send to printer** in the Slicing pane, and **File → Slice and send to printer…**, upload the current slice directly.

Before sending, GooSlicer checks the file's printer model and resolution against the connected printer, and refuses a file made for another printer.

## Camera
See [Printer Camera](Printer-Camera).
