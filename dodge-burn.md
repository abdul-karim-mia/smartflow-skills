# Dodge & Burn

> Set up a non-destructive dodge & burn layer for light sculpting

## Description

Creates a 50% gray layer above the active layer in Overlay or Soft Light blend mode. The user then paints with white to dodge (lighten) and black to burn (darken) for non-destructive light sculpting.

## Variables

- `blend_mode` — `overlay` (stronger) or `soft_light` (gentler) (default: overlay)
- `layer_name` — the layer to retouch above (default: active layer)

## Instructions

1. Call `get_document_state` to confirm an active document with a portrait or subject layer `{{layer_name}}`.
2. Create a new layer above `{{layer_name}}` via `create_layer`, name it "Dodge & Burn".
3. Use `run_jsx` to fill the new layer with 50% gray: select the layer, then `app.activeDocument.selection.fill(50% gray)`.
4. Use `run_jsx` to set the layer's blend mode to `{{blend_mode}}` (Overlay or Soft Light).
5. Call `get_document_state` to confirm the layer is set up.
6. Inform the user: "Paint on the Dodge & Burn layer with white to dodge (lighten) and black to burn (darken) at low brush opacity (5-15%)."

## Notes

- This is a setup skill — the actual painting is done manually by the user.
- Overlay mode gives stronger contrast; Soft Light is more subtle.
- Low brush opacity (5-15%) gives the most control — build up gradually.
- For a fully automated retouch, see the `portrait-retouch` skill instead.
