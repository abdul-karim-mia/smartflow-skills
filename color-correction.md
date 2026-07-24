# Color Correction

> Fix flat or dull tonality with automatic or manual color adjustments

## Description

Improves overall image tone and contrast using auto levels, auto tone, brightness/contrast, or curves adjustments. Works non-destructively on a duplicate layer.

## Variables

- `method` — correction approach: `auto_levels`, `auto_tone`, `auto_contrast`, `manual` (default: auto_levels)
- `brightness` — brightness adjustment for manual mode, -150 to 150 (default: 10)
- `contrast` — contrast adjustment for manual mode, -50 to 100 (default: 15)
- `layer_name` — layer to correct (default: active layer)

## Instructions

1. Call `get_document_state` to confirm an active document with a raster layer `{{layer_name}}`.
2. Optionally duplicate the layer via `run_jsx` for non-destructive workflow, and operate on the duplicate.
3. Based on `{{method}}`:
   - **auto_levels**: use `run_jsx` to run `app.activeDocument.activeLayer.autoLevels()`.
   - **auto_tone**: use `run_jsx` to run `app.activeDocument.activeLayer.autoTone()`.
   - **auto_contrast**: use `run_jsx` to run `app.activeDocument.activeLayer.autoContrast()`.
   - **manual**: use `run_jsx` to apply brightness/contrast with `{{brightness}}` and `{{contrast}}` values.
4. Call `get_document_state` to verify the result.
5. If the image still looks flat, try a different auto method or offer to apply a color grade (see `cinematic-color-grade` skill).

## Notes

- Auto adjustments work best on well-exposed images with a normal tonal range.
- For stylistic looks (cinematic, vintage), use the `cinematic-color-grade` skill instead.
- Working on a duplicate preserves the original for easy comparison.
- For more precise control, consider using Curves via `run_jsx` with the `search_ps_api` tool to find the correct API.
