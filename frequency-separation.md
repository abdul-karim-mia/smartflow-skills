# Frequency Separation

> Set up a frequency separation stack for independent tone and texture retouching

## Description

Prepares the active layer for frequency separation retouching by splitting it into Low Frequency (tone/color) and High Frequency (texture/detail) layers. The user then paints on each layer independently — smooth tones on Low, fix texture on High.

## Variables

- `radius_px` — Gaussian blur radius for the low frequency layer, 1-50 (default: 6)
- `layer_name` — the layer to split (default: active layer). Must be a raster (NORMAL) layer.

## Instructions

1. Call `get_document_state` to confirm an active document with a raster (NORMAL kind) layer `{{layer_name}}`. If it's text, Smart Object, or a Background layer, ask the user to rasterize first.
2. Use `run_jsx` to duplicate `{{layer_name}}` twice. Name the copies "FS Low" and "FS High".
3. Select the "FS Low" layer. Apply Gaussian blur via `run_jsx` with radius `{{radius_px}}`.
4. Select the "FS High" layer. Use `run_jsx` to subtract the Low layer from High:
   - Run Apply Image: `app.activeDocument.activeLayer.applyImage(srcLayer, ApplyImageOperation.SUBTRACT)`.
   - Set the High layer's blend mode to Linear Light via `run_jsx`.
5. Group both layers under a "Frequency Separation" group folder via `run_jsx`.
6. Inform the user: "Paint with a soft brush on FS Low to smooth tones, or on FS High to repair texture. Do not edit pixels on the original layer."

## Notes

- This is a setup skill — the actual retouching painting is manual.
- Radius controls the split: 4-8px for portraits, 10-20px for products.
- Smaller radius keeps more texture detail on the High layer.
- The original layer is preserved and untouched below the group.
