# Sky Replacement

> Replace a dull or blown-out sky with a new sky image using a gradient mask blend

## Description

Places an external sky image into the document and blends it at the horizon using a gradient layer mask. A multi-step alternative to Photoshop's Sky Replacement (which isn't scriptable via ExtendScript).

## Variables

- `sky_image_path` — absolute path to the sky image file (JPEG/PNG) — required
- `horizon_pct` — where sky meets landscape as % of document height, 0-100 (default: 50)
- `feather_pct` — width of the transition zone around the horizon, 0-50 (default: 15)
- `layer_name` — the landscape layer to place sky above (default: topmost layer)

## Instructions

1. Call `get_document_state` to confirm an active document and note its dimensions.
2. If `{{sky_image_path}}` is empty, use `ask_user` to get the file path.
3. Place the sky image using `import_image_as_layer` with `{{sky_image_path}}`. Name the new layer "Sky Blend".
4. Move the sky layer below `{{layer_name}}` using `run_jsx` to reorder.
5. Add a layer mask to `{{layer_name}}` via `run_jsx`.
6. Use `run_jsx` to paint a linear gradient on the mask:
   - Calculate the horizon position as a percentage of document height.
   - Black hides the landscape below horizon, white reveals it above.
   - The feather controls the gradient ramp width.
7. Call `get_document_state` to confirm the result.
8. If placement is off, undo and adjust horizon_pct or feather_pct.

## Notes

- This is a composite approach — the sky is a separate layer, not destructive.
- For best results, use a sky image that matches the lighting direction of the original scene.
- The gradient mask creates a soft blend; complex horizons (trees, buildings) may need manual mask refinement.
