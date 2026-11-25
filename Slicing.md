# Slicing

## Print settings
In the **Printer settings** tab:
- **Printer**: the Saturn 4 model to slice for.
- **Resin profile**: fills in the print settings. *Printer default* uses the printer's own values.
- **Advanced settings**: layer height, bottom layers, bottom exposure, exposure, transition layers, wait after retract, light-off delay, light PWM, bottom light PWM, and **Slice at** (where in each layer the model is cut; SatelLite's default is the layer middle).

## Slicing
**Models → Slicing → Slice** builds the whole `.goo` in memory and shows:
- print time, layer count and layer height,
- resin volume, weight and cost,
- **Sliced on**: CPU or GPU, and how long it took. The ⓘ button shows the hardware used.

While nothing changes, **Export…** saves that slice and **Send to printer** uploads it without slicing again. Once the plate or settings change, the panel says so and slices afresh.

**File → Slice and save .goo…** (Ctrl+R) and **Slice and send to printer…** (Ctrl+Shift+R) do it in one step.

Before slicing, GooSlicer runs the trapped-resin and island checks and warns if either finds something.

## Accuracy
- Layers are rasterised at the printer's native resolution, with non-square pixels on the 16K.
- A 10 mm cube slices **byte-identical** to SatelLite's output. Curved models differ by a few edge pixels per layer.
- The `.goo` header (print time, volume, previews) is filled in as SatelLite does.

## GPU slicing (experimental)
**Use the GPU (experimental)** in the Slicing pane slices with OpenGL instead of the CPU. It's several times faster (a full plate: about 8.5 s against 19 s on the CPU, on a Radeon RX 9070 XT). Results match the CPU path apart from a few outline pixels. If no GPU context is available, it falls back to the CPU and says why.

## Inspecting `.goo` files
**File → Open .goo for inspection…** (Ctrl+Shift+O) loads any `.goo` file into the Layers window (View → Layers), where you can step through the layers.
