# Portrait Retouch

> Non-destructive skin smoothing, tone cleanup, and light sculpting for portraits

## Description

Performs a multi-step portrait retouch: frequency separation for skin smoothing, dodge & burn for light sculpting, and auto-tone for overall balance. All wrapped in an undo-friendly workflow using duplicate layers and groups.

## Variables

- `intensity` — retouch strength: `subtle`, `medium`, or `strong` (default: medium)
- `skin_smoothing` — whether to apply frequency separation skin smoothing (default: yes)
- `layer_name` — name of the layer to retouch (default: active/topmost layer)

## Instructions

1. Call `get_document_state` to confirm an active document with a portrait layer `{{layer_name}}`.
2. Duplicate the active layer with `run_jsx` to create a non-destructive working copy. Name it "Retouch Base".
3. If `{{skin_smoothing}}` is enabled:
   - Select the layer radius based on `{{intensity}}`: subtle=2px, medium=4px, strong=7px.
   - Set up frequency separation: duplicate the working copy twice, name them "FS Low" and "FS High".
   - Apply `run_jsx` with `app.activeDocument.activeLayer.applyGaussianBlur(radius)` on the Low layer.
   - Subtract the Low from High using `run_jsx` with Apply Image, set High to Linear Light blend mode via `run_jsx`.
   - Group both under "Frequency Separation".
4. For dodge & burn: create a new layer filled with 50% gray above the stack via `run_jsx`, set its blend mode to Overlay, name it "Dodge & Burn".
5. Call `run_jsx` with `app.activeDocument.activeLayer.autoTone()` for overall color balance.
6. Call `get_document_state` to verify the result.

## Notes

- Work on a duplicate so the original is untouched — one undo reverts everything.
- Frequency separation radius controls how much skin texture detail is isolated. Smaller values keep more detail on the High layer.
- The dodge & burn layer requires manual painting (white to dodge/lighten, black to burn/darken, 5-15% brush opacity).
- This is a setup skill — the actual retouch painting is manual after the structure is built.
