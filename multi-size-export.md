# Multi-Size Export

> Export the current document as PNG/JPEG at several widths without shrinking the original

## Description

Exports the same artwork at multiple widths (e.g. thumbnail, medium, full) by duplicating the
document for each size rather than repeatedly resizing the one open document, so the original
stays untouched throughout.

## Variables

- `widths` — list of target widths in pixels, e.g. `[400, 800, 1600]` (required)
- `base_path` — folder + filename prefix, e.g. `C:/Users/me/Desktop/export` (required)
- `format` — `png` or `jpeg` (default: png)

## Instructions

1. Call `get_document_state` first to get the current width/height (needed to preserve aspect
   ratio per size).
2. For each `width` in `{{widths}}`:
   a. Use `run_jsx` to duplicate the whole document: `app.activeDocument.duplicate()` — this
      returns the new duplicate and makes it `app.activeDocument`.
   b. Call `resize_image` on the duplicate with `width` and a proportionally computed `height`.
   c. Call `export_png` or `export_jpeg` (per `{{format}}`) with `file_path` built from
      `{{base_path}}` + the width (e.g. `export-800.png`).
   d. Use `run_jsx` to close the duplicate without saving:
      `app.activeDocument.close(SaveOptions.DONOTSAVECHANGES)` — this also restores the original
      document as `app.activeDocument` for the next iteration.
3. Confirm all files were written by checking the tool results; report the final list of paths
   to the user.

## Notes

- Never call `resize_image` directly on the user's original open document for this workflow —
  always operate on a duplicate, since resizing is destructive and there's no way to recover the
  original resolution afterward except via History (which won't survive closing/reopening).
- If any single export fails partway through the loop, don't retry the whole loop — report which
  sizes succeeded and which failed.
