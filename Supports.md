# Supports

The **Supports** pane of the Models tab and the **Supports** menu.

## Support types
- **Built-in defaults (EVO 30-60 mm values)** and **Built-in tree (Tree Medium values)**
- Every **EVO** and **Tree** template from your SatelLite install (`EVO_0-30mm`, `EVO_30-60mm`, `EVO_60-100mm`, `EVO_100+mm`, `Tree_Small/Medium/Large`).

GooSlicer suggests the EVO template matching the part's height, as SatelLite does.

## Generating supports
**Generate supports** (or Supports → Auto-support…, Ctrl+Shift+A) supports the selected parts, or all of them. EVO supports have tips, pillars, bracing and a raft with holes. Tree supports branch from a trunk.

Contacts go on:
- overhangs (faces steeper than the template's critical angle),
- the lowest points of the part,
- and any islands the island check finds (up to three passes).

Supports follow the part when you move, rotate or scale it. **Remove supports** deletes them and drops the part back onto the plate.

## Editing
**Supports → Edit supports** (S):
- **click** on the model to add a support there,
- **Ctrl+click** a support to remove it,
- **Esc** to finish.

Each change is one undo step.

## Detect islands
An **island** is a region of a layer with nothing below it to hold it: it would print into the vat and fail.

**Detect islands** slices the model and supports at the layer height and follows every region up from the plate. Each island is:
- drawn in **red** on the model, with a white guide line and a numbered label at the edge of the plate (click it to highlight),
- listed in the **Flaws** tab with its height, area and how far it hangs.

Tiny specks that join the supported area a layer or two later are ignored. **Fix islands** adds supports under every island. The check also runs before each slice.

## The Flaws tab
Every island and sealed cavity is listed, numbered per kind. Click a row to highlight it in the 3D view. The red **×** dismisses a false positive: later checks and the warnings before slicing leave it out until that part changes.
