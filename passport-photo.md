# Passport Photo

> Convert a portrait into a passport or ID photo with official dimensions

## Description

Takes an open portrait and produces a passport/ID photo: white background, subject properly framed, exact official pixel size at 300 DPI, with optional print sheet.

## Variables

- `spec` — target size: `us_2x2` (US 2x2 in), `eu_35x45` (EU 35x45 mm), `tr_50x60` (Turkiye 50x60 mm) (default: us_2x2)
- `make_sheet` — also export a 4x6 inch print sheet with multiple copies (default: no)
- `output_path` — where to save the result (default: ask user)
- `layer_name` — the portrait layer to process (default: active layer)

## Instructions

1. Call `get_document_state` to confirm an active document with a portrait of a single person.
2. Duplicate the document via `run_jsx` to work non-destructively.
3. Run Select Subject via `run_jsx` (`selectSubject()`), then invert selection.
4. Fill the background with white via `run_jsx`: `app.activeDocument.selection.fill(white)`.
5. Determine the spec dimensions via `run_jsx`:
   - US 2x2: 600x600 px at 300 DPI
   - EU 35x45: 413x531 px at 300 DPI
   - TR 50x60: 591x709 px at 300 DPI
6. Crop around the subject (subject ~72% of frame height, ~10% headroom).
7. Resize canvas to exact spec dimensions at 300 DPI via `run_jsx`.
8. Export via `export_jpeg` to `{{output_path}}`.
9. If `{{make_sheet}}` is enabled:
   - Create a new document at 4x6 inches (1200x1800 px) at 300 DPI.
   - Place multiple copies of the passport photo in a grid arrangement via `run_jsx`.
   - Export as JPEG alongside the main photo.
10. Present the output path(s) to the user.

## Notes

- Head-size rules are approximated from subject bounds (no face detection) — official acceptance is not guaranteed.
- Manual crop beforehand improves results.
- Different countries have different specific requirements; verify against the official specs of the target country.
