# Batch Watermark

> Apply a text or logo watermark to every image in a folder

## Description

Opens each image in a folder, applies a text or logo watermark at a configurable position and opacity, saves a JPEG copy, and closes the original unmodified.

## Variables

- `assets_dir` — absolute path to the folder of images to watermark (required)
- `watermark_text` — text for the watermark, e.g. "© Jane Doe 2026" (required if no logo)
- `logo_path` — absolute path to a logo image, PNG recommended (required if no text)
- `position` — one of: `bottom_right`, `bottom_left`, `top_right`, `top_left`, `center` (default: bottom_right)
- `opacity` — watermark opacity 0-100 (default: 40)

## Instructions

1. Use `read_file` or `list_directory` to confirm `{{assets_dir}}` exists and contains images.
2. Use `ask_user` if both `{{watermark_text}}` and `{{logo_path}}` are missing — at least one is required.
3. Call `list_directory` on `{{assets_dir}}` to get the list of image files (jpg/png/tif/webp).
4. For each image:
   - Use `run_jsx` to open the file (`app.open(File(path))`).
   - If using text: use `run_jsx` to create a text layer with `{{watermark_text}}`, white color, positioned per `{{position}}`.
   - If using a logo: use `run_jsx` to place the logo image as a layer, scaled to ~15% of image width.
   - Set the watermark layer opacity to `{{opacity}}`% via `run_jsx`.
   - Export as JPEG using `export_jpeg` to the same directory with "_watermarked" suffix.
   - Use `run_jsx` to close the document without saving (`app.activeDocument.close(SaveOptions.DONOTSAVECHANGES)`).
5. Report how many images were watermarked and list any failures.

## Notes

- Source files are never modified — only new watermarked copies are created.
- Transparent PNG logos work best for logo watermarks.
- Text watermarks render in the default Photoshop font unless specified otherwise.
