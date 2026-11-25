# Preparing Models

## Importing
- **File → Import model…** (Ctrl+I) or drag and drop. STL, OBJ and 3MF are supported; a file with several bodies becomes several parts.
- Each part is dropped onto the plate and checked. The **Mesh** pane (Models tab) shows triangles, shells and volume, and any problems: open (hole) edges, non-manifold edges, duplicate triangles, inconsistent orientation.

## Repairing meshes
**Repair** in the Mesh pane (or Edit → Repair mesh) fixes the problems above in one undo step. The status bar shows each step. Repair:
- removes duplicate and paper-thin debris triangles and stray fins,
- makes every triangle face the same way, outward,
- fills holes,
- and repeats until the mesh is closed.

Separate solid bodies are kept. Hollowing, drain holes and supports need a closed mesh, so repair first if the Mesh pane shows a warning.

## Moving, rotating and scaling
- Drag parts on the plate, or use **Position, size and scale** (folded under Transform) for exact numbers. **Uniform scale** keeps proportions.
- **Rotate**: drag a ring around the selection, use the −45° buttons, or type an angle and click Rotate.
- **Lay flat…** (L): click a face to put it on the plate.
- **Drop to plate**, **Center** and **Reset** do what they say.
- Right-click a part to duplicate it, add several instances, or delete it. **Edit → Arrange all** (A) spreads the parts out.

Everything is undoable (Ctrl+Z).

## Auto Position
**Auto Position** (below Lay flat) turns the selected parts to the angle that needs the fewest supports. It runs in the background and is one undo step.

It estimates, for about 460 candidate angles, how many support contacts the chosen support type would place:
- overhangs (faces tilted less than the critical angle from horizontal), with large flat undersides counted extra because they peel hard off the vat film,
- lowest points and down-facing ridges,
- and a little for print height, so near-ties go to the faster print.

The part only turns if that saves at least 3 % of the supports. It doesn't consider where support marks land on visible surfaces, or suction cups, so check the result.

Examples: a flat plate tilts about 50° (520 → 15 contacts); a cylinder lying down stands up; a sphere stays as it is.
