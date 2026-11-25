# Troubleshooting

The **Log** (View → Logs) records what GooSlicer did and why something failed. Check it first.

## "No printer profiles found"
GooSlicer couldn't find a SatelLite install. Use **File → Locate SatelLite profiles…**; in the Flatpak, grant read access to the install folder first. See [SatelLite Profiles](SatelLite-Profiles).

## A model shows warnings in the Mesh pane
Click **Repair**. Hollowing, drain holes and supports need a closed mesh. "Drain hole failed: mesh is not a closed manifold" means the same thing.

## The printer isn't found
- The printer and computer must be on the same network, and UDP broadcast on port 3000 must be allowed (check your firewall).
- Use **Add by IP…** with the address shown on the printer.
- Printers with older firmware (SDCP V1/V2, such as the Saturn 3 Ultra) are listed as not compatible.

## The camera shows nothing
- The first picture takes a few seconds (the camera waits for a keyframe).
- The stream uses **UDP**. A firewall blocking incoming UDP from the printer stops it.
- "Viewer limit is reached" in the Log is usually harmless: the picture still comes. If it doesn't, restart the printer.

## GPU slicing falls back to the CPU
The Slicing pane's ⓘ button and the Log say why. GPU slicing needs OpenGL 3.3; in the Flatpak it also needs `--device=dri` (granted by default).

## The window layout is a mess
**View → Restore all windows to default.**
