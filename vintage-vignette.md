# Vintage Vignette

> Darken the edges of the canvas to draw focus toward the center, classic vintage-photo style

## Description

Adds a soft vignette by darkening a ring around the edges of the canvas while leaving the
center untouched. Works on the active layer, non-destructively selectable to a duplicate first.

## Variables

- `layer_name` — name of the layer to vignette (default: the active/topmost layer — call
  `get_document_state` first if unsure)
- `strength` — how strong the darkening is: `subtle` (-15), `medium` (-35), `strong` (-55)
  (default: medium)

## Instructions

1. Call `get_document_state` to get the canvas width/height and confirm `{{layer_name}}`.
2. Optionally call `duplicate_layer` first if the user wants the effect non-destructive, and
   operate on the duplicate instead.
3. Call `select_ellipse` with a bounding box inset ~12% from each edge (e.g. for an 800x600
   canvas: left=96, top=72, right=704, bottom=528) — this defines the untouched bright center.
4. Call `invert_selection` — now the selection is the outer ring.
5. Call `apply_brightness_contrast` on `{{layer_name}}` with `brightness` set from
   `{{strength}}` (subtle=-15, medium=-35, strong=-55) and `contrast` around -10.
6. Call `deselect` to clear the selection.

## Notes

- If the result looks too hard-edged, this is an approximation (ExtendScript has no native
  feathered ellipse) — consider running a small `apply_gaussian_blur` on the selection mask via
  `run_jsx` for a softer transition if the user asks for it.
- Always confirm the final look via `get_document_state` or by asking the user, since blur/darken
  amounts are approximate.
