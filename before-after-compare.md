# Before/After Compare Layer

> Set up a duplicate layer for quickly toggling or blending between an edited and original look

## Description

Duplicates the current state of a layer before further edits are applied, so the user (or the
AI in a later turn) can toggle visibility or blend mode to compare before/after — a common
manual habit worth automating.

## Variables

- `layer_name` — layer to snapshot (default: active/topmost layer)
- `label` — suffix for the duplicate's name (default: "Before")

## Instructions

1. Call `get_document_state` to confirm `{{layer_name}}`.
2. Call `duplicate_layer` with `layer_name` = `{{layer_name}}` and
   `new_name` = `"{{layer_name}} ({{label}})"`.
3. Call `reorder_layer` on the new duplicate with `placement` "backward" if it needs to sit
   below the original (it's created directly above by default).
4. Leave the duplicate at full opacity and normal blend mode — it's a plain snapshot. If the
   user specifically wants a live difference view, call `set_layer_blend_mode` on the original
   (not the snapshot) to `"difference"` afterward, and mention that's a temporary diagnostic
   view they'll want reverted before exporting.

## Notes

- This is purely a setup step — it doesn't itself apply any edit. Use it right before running
  another skill or a batch of adjustment tools, so the original state is preserved as a
  toggleable layer.
