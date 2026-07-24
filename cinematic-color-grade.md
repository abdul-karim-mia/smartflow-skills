# Cinematic Color Grade

> Apply professional color grading presets using non-destructive adjustment layers

## Description

Creates a layer group of adjustment layers (Curves, Hue/Saturation, Selective Color) to apply a named cinematic color grade. Fully non-destructive — one undo reverts everything.

## Variables

- `preset` — grade style: `cinematic`, `vintage`, `teal_orange`, `bw`, `warm_film`, `cool_dusk` (default: cinematic)
- `layer_name` — target layer or group (default: affects entire composition)

## Instructions

1. Call `get_document_state` to confirm an active document in RGB color mode. If CMYK or Grayscale, warn the user and stop.
2. Create a new layer group named "Color Grade - {{preset}}" via `run_jsx`.
3. Based on `{{preset}}`, create adjustment layers inside the group:
   - **cinematic**: desaturated shadows, lifted blacks, slight S-curve via `run_jsx` creating a Curves adjustment layer.
   - **vintage**: lifted blacks, warm highlights, mild magenta cast — Curves + Hue/Saturation with lower saturation.
   - **teal_orange**: Curves on blue channel (teal shadows) + Hue/Saturation warming skin tones.
   - **bw**: Black & White adjustment layer + Curves for high local contrast.
   - **warm_film**: Color Balance (warm highlights) + Hue/Saturation (+5 saturation).
   - **cool_dusk**: Photo Filter (cooling) + Curves (cool shadows, mild green-magenta shift).
4. Call `get_document_state` to verify the result.

## Notes

- All adjustments are non-destructive layers — the original pixels are untouched.
- If the user wants to tweak, adjusting the opacity of the Curves adjustment layer is the cheapest change.
- For a pure black & white conversion with more control, use the `bw` preset and then refine with individual color sliders.
