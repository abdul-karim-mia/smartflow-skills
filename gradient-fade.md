# Gradient Fade

> Fade a layer into the background using a linear gradient on its layer mask

## Description

Creates a reveal-all mask on the active layer and paints a linear black-to-white gradient for a smooth fade transition into the layers below.

## Variables

- `direction` — gradient direction: `top_to_bottom`, `bottom_to_top`, `left_to_right`, `right_to_left` (default: bottom_to_top)
- `feather_pct` — width of the gradient transition zone, 0-50 (default: 15)
- `layer_name` — the layer to fade (default: active layer)

## Instructions

1. Call `get_document_state` to confirm an active document and an active layer `{{layer_name}}`.
2. If `{{layer_name}}` doesn't already have a layer mask, add one via `run_jsx`: `app.activeDocument.activeLayer.addLayerMask()`.
3. Use `run_jsx` to paint a linear gradient on the mask channel:
   - Get document dimensions from `get_document_state`.
   - Calculate gradient start/end points based on `{{direction}}` and `{{feather_pct}}`.
   - Black hides the layer, white reveals it — adjust so the fade goes from visible to transparent.
   - Apply the gradient using the ExtendScript `ArtLayer.applyCustomBrush()` or directly manipulating mask pixels.
4. Call `get_document_state` to verify the result.
5. If the subject isn't isolated (no mask, background still visible), run background removal first (see `remove-background` skill).

## Notes

- This is a mask-based fade, not a Gradient Fill layer — the layer itself is unchanged.
- For more complex blending (e.g. sky replacement), use the `sky-replacement` skill instead.
- If the gradient direction doesn't look right, undo and retry with a different direction.
