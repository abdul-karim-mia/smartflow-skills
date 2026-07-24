# Remove Background

> Cut out a subject from its background using Select Subject and a layer mask

## Description

Removes the background from the active layer by running Select Subject, inverting the selection, and adding a layer mask. Optionally applies edge feathering and a soft contact shadow.

## Variables

- `feather_px` — edge feather in pixels, 0-20 (default: 0 for product shots, 1-3 for portraits)
- `keep_shadow` — whether to add a soft contact shadow beneath the subject (default: no)
- `layer_name` — the layer to remove background from (default: active layer)

## Instructions

1. Call `get_document_state` to confirm there is an active document with a non-background layer `{{layer_name}}`.
2. If the layer is a Background layer, use `run_jsx` to convert it to a regular layer first (`app.activeDocument.activeLayer.isBackgroundLayer` → set to false).
3. If `{{keep_shadow}}` is yes:
   - Use `run_jsx` to duplicate `{{layer_name}}`, name the copy "Contact Shadow".
   - Apply `run_jsx` with `applyGaussianBlur(5)` on the shadow layer.
   - Apply `run_jsx` with brightness/contrast to darken it (brightness -30).
   - Move the shadow layer below the original.
4. Run Select Subject via `run_jsx`: `app.activeDocument.selection.selectAll()` followed by `selectSubject()`.
5. Invert the selection via `run_jsx`: `app.activeDocument.selection.invert()`.
6. Add a layer mask via `run_jsx`: `app.activeDocument.activeLayer.addLayerMask()`.
7. If `{{feather_px}}` > 0, feather the mask edge via `run_jsx`: `app.activeDocument.selection.feather(feather_px)`.
8. Call `get_document_state` to confirm the result.

## Notes

- This uses a layer mask (not erasing), so original pixels are preserved and reversible.
- For difficult edges (hair, fur), consider asking the user to use Photoshop's Refine Edge tool on the mask.
- Product shots typically need feather=0 for sharp edges; portraits benefit from 1-3px feather.
