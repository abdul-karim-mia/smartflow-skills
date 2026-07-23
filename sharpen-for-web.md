# Sharpen for Web Export

> Sharpen a layer appropriately for its final export size, then export it

## Description

Applies an unsharp mask tuned for on-screen viewing (web/social), then resizes and exports —
sharpening before resizing tends to hold up better than sharpening after, since resampling can
soften the sharpening.

## Variables

- `layer_name` — layer to sharpen (default: active/topmost layer)
- `target_width` — output width in pixels (required)
- `format` — `png` or `jpeg` (default: jpeg)
- `file_path` — full output path (required)

## Instructions

1. Call `get_document_state` to confirm the current canvas size and `{{layer_name}}`.
2. Call `apply_unsharp_mask` on `{{layer_name}}` with `amount` 80, `radius` 1.0, `threshold` 2 —
   a moderate web-safe sharpen. For smaller `{{target_width}}` (under ~800px), increase `amount`
   to ~120 since downsizing softens sharpening.
3. Call `resize_image` with `width` = `{{target_width}}`, `height` computed to preserve the
   original aspect ratio (compute from the state fetched in step 1).
4. Call `export_jpeg` (quality 10) or `export_png` (transparency true) depending on
   `{{format}}`, with `file_path` = `{{file_path}}`.

## Notes

- This mutates the open document (resize is destructive) — if the user wants to keep working on
  the full-res version, warn them first or use `run_jsx` to duplicate the document
  (`app.activeDocument.duplicate()`), and run steps 2-4 against the duplicate instead.
