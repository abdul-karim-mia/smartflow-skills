# Organize Layers

> Clean up a messy PSD by renaming and grouping layers consistently

## Description

Renames layers using a consistent naming scheme and optionally auto-groups them by type (text, image, shape, adjustment) into folders. Never deletes, merges, or flattens — the visual output is unchanged.

## Variables

- `naming_scheme` — one of: `type_index`, `content_summary`, `preserve` (default: type_index)
- `auto_group` — whether to group layers by kind into folders (default: yes)

## Instructions

1. Call `get_document_state` to get the full layer tree of the active document.
2. If the layer count is very low (< 3 layers), tell the user there's nothing to organize and stop.
3. Based on `{{naming_scheme}}`:
   - **type_index**: Use `run_jsx` to iterate all layers. Rename each to `<kind>_<n>` (e.g. `text_01`, `image_02`, `shape_03`) using `rename_layer`.
   - **content_summary**: For text layers, extract content via `run_jsx` and slugify as the name. Keep other layer names.
   - **preserve**: Skip renaming entirely.
4. If `{{auto_group}}` is enabled:
   - Use `run_jsx` to determine each layer's kind.
   - Create group folders ("Text Layers", "Image Layers", "Shape Layers", "Adjustment Layers") via `run_jsx`.
   - Move layers into their respective groups.
5. Call `get_document_state` to verify the new structure.
6. Summarize what changed (count of renames + count of new groups).

## Notes

- This operation only renames and groups — visual output is identical.
- If the user has a specific naming convention, adjust the `run_jsx` logic accordingly.
- Adjustment layers are grouped separately so the user can easily toggle whole effect categories.
