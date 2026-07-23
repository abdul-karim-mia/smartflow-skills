# Black &amp; White Punch

> Convert a layer to a high-contrast black and white look

## Description

Desaturates a layer and boosts contrast for a punchy, editorial black-and-white result —
more deliberate than just dropping saturation to zero.

## Variables

- `layer_name` — name of the layer to convert (default: the active/topmost layer)
- `contrast_boost` — how much extra contrast to add on top of desaturation, 0-100
  (default: 20)

## Instructions

1. Call `get_document_state` to confirm `{{layer_name}}` exists.
2. Call `apply_hue_saturation` on `{{layer_name}}` with `saturation` set to -100.
3. Call `apply_brightness_contrast` on `{{layer_name}}` with `contrast` set to
   `{{contrast_boost}}` and `brightness` 0.
4. If the user wants deeper blacks specifically (not just more contrast), prefer `apply_levels`
   instead of/in addition to step 3 — raise `input_black` slightly (e.g. 15-25) and lower
   `output_white` slightly (e.g. 235-245).

## Notes

- Desaturating first, then adjusting contrast, gives more predictable results than the reverse
  order.
- If the user asks for a specific classic film look (e.g. "Tri-X style"), mention that this skill
  gives a general punchy B&W base — finer grain/tone-curve work would need `apply_curves` with
  custom points, which this skill does not attempt to guess.
