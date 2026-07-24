# Web Export

> Export the document as a web-optimized image at the right size and quality

## Description

Duplicates the document, converts to sRGB, downscales the longest edge, sharpens for screen, and exports as JPEG or PNG. The source document is never modified.

## Variables

- `max_dimension_px` — longest-edge pixel cap, 64-8192 (default: 2048)
- `format` — `jpeg` or `png` (default: jpeg)
- `quality` — JPEG quality 1-12, Photoshop scale (default: 9, ignored for PNG)
- `output_path` — where to save the exported file (default: ask user)

## Instructions

1. Call `get_document_state` to confirm an active document and get its dimensions.
2. Duplicate the document via `run_jsx`: `app.activeDocument.duplicate()`.
3. Convert to sRGB via `run_jsx`: `app.activeDocument.convertProfile("sRGB IEC61966-2.1", Intent.RELATIVE_COLORIMETRIC, true, false)`.
4. If the longest edge exceeds `{{max_dimension_px}}`:
   - Calculate the proportional resize dimensions.
   - Use `run_jsx` to resize: `app.activeDocument.resizeImage(newWidth, newHeight, 72, ResampleMethod.BICUBICSHARPER)`.
5. Apply a mild unsharp mask via `run_jsx`: `app.activeDocument.activeLayer.applyUnSharpMask(amount=50, radius=1, threshold=0)`.
6. Export using `export_jpeg` or `export_png` to `{{output_path}}`.
7. Close the duplicate without saving via `run_jsx`.

## Notes

- The source document is never modified — only the duplicate is altered.
- sRGB conversion ensures consistent color across browsers and devices.
- Bicubic Sharper downscaling preserves detail when reducing image size.
- Common max dimensions: 1080px (social), 1600px (blog), 2048px (general web), 2560px (retina-ready).
