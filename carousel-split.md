# Carousel Split

> Split a wide document into equal vertical slices for Instagram/TikTok carousels

## Description

Duplicates the active document, splits it into N equal vertical slices, and exports each as a sequentially numbered file for a seamless social media carousel.

## Variables

- `slides` — number of slices, 2-10 (required)
- `slide_width` — optional final width for each slide in pixels, e.g. 1080
- `slide_height` — optional final height for each slide in pixels, e.g. 1350
- `format` — output format: `jpg` or `png` (default: jpg)
- `quality` — JPEG quality 1-12 (default: 8, ignored for PNG)

## Instructions

1. Call `get_document_state` to confirm an active document. Note its width must be >= `{{slides}}` pixels.
2. For each slide i from 0 to `{{slides}}-1`:
   - Duplicate the document via `run_jsx`: `app.activeDocument.duplicate()`.
   - Calculate slice bounds: left = i * (docWidth / slides), top = 0, right = (i+1) * (docWidth / slides), bottom = docHeight.
   - Crop the duplicate to these bounds via `run_jsx`: `app.activeDocument.crop(bounds)`.
   - If `{{slide_width}}` and `{{slide_height}}` are provided, resize via `run_jsx` to those dimensions.
   - Export using `export_jpeg` or `export_png` with a sequentially numbered filename (e.g. "carousel-01.jpg").
   - Close the duplicate without saving via `run_jsx`.
3. Present the output paths in slide order.

## Notes

- The source document is never modified.
- For Instagram: 1080x1080 (post), 1080x1920 (story). For TikTok: 1080x1920.
- Slide order in the filenames matches the upload order for carousel posts.
- If the document uses artboards, consider exporting each artboard instead.
