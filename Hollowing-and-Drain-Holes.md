# Hollowing and Drain Holes

Hollowing saves resin and reduces peel forces. A hollow part needs drain holes so uncured resin can escape; GooSlicer checks for trapped resin before slicing.

All of this is in the **Hollowing** pane of the Models tab and the Edit menu.

## Hollow…
Hollows the selected part (Ctrl+Shift+H). The settings and defaults are SatelLite's:

| Setting | Default | Meaning |
|---|---|---|
| Wall thickness | 1 mm | thickness of the remaining shell |
| Accuracy | 1 mm | voxel size of the calculation (smaller is finer and slower) |
| Type | Inside | **Inside**: wall inside the surface. **Outside**: wall grown outward, the original shape becomes the cavity. **Center**: wall centred on the surface. **Open bottom**: inside, open through the floor |
| Cavity filter | off | keep only the largest N cavities |

The outer surface is never changed; only an inner surface is added. Thickness is in true millimetres even on non-uniformly scaled parts.

## Add drain holes…
Opens a small panel at the top-left of the 3D view (Ctrl+Shift+D). The view stays live: you can still orbit, zoom and click.

- Move the cursor over a part: a **translucent blue preview** shows exactly the hole a click would cut, including the part inside the model.
- **Click** to drill. Drilling runs in the background, so you can keep clicking; holes queue up. Each hole is one undo step.
- **Done** or **Esc** ends the mode.

| Setting | Default | Meaning |
|---|---|---|
| Outer radius | 2 mm | radius at the outer end |
| Inner radius | 2 mm | radius at the inner end (different radii make a cone) |
| Extend outside | 2 mm | how far the hole starts outside the surface |
| Depth inside | 2 mm | how far it reaches into the part |
| Direction | Along surface normal | or Vertical (straight up from below) |

The **padlock** beside each pair links them: while it's closed, changing one value sets the other. Click it to set them separately. The settings and padlocks are remembered.

## Check for voids
Finds **sealed cavities** that would trap resin, in the background. Each cavity is:
- shown in red through the model, with a numbered label and guide line,
- listed in the **Flaws** tab with its volume and lowest point (the best place for a drain hole).

**Seal cavity** turns sealed hollows back to solid instead. The check also runs before every slice; you can slice anyway.

Very small openings (under about 0.1 mm) can't be resolved, and open cups that hold resin by suction aren't detected.
