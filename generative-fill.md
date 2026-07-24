# Generative Fill

> Use AI to fill a selection with new generated content

## Description

Fills the current selection using Adobe Firefly's Generative Fill AI. Works best when there's an active selection to define the area to fill.

## Variables

- `prompt` — description of what to generate inside the selection (required)
- `selection_source` — how to create the selection: `active`, `subject`, `rectangle`, or `ask` (default: active)
- `feather_px` — edge feather before generating, 0-20 (default: 0)

## Instructions

1. Call `get_document_state` to confirm an active document and check whether a pixel selection exists.
2. If no selection exists and `{{selection_source}}` is:
   - **subject**: use `run_jsx` to run Select Subject (`selectSubject()`).
   - **rectangle**: use `run_jsx` to define a rectangular selection around the area to fill. Ask the user for coordinates if unsure.
   - **ask**: use `ask_user` to ask where to apply the fill.
3. If `{{feather_px}}` > 0, feather the selection via `run_jsx`.
4. Use `run_jsx` to invoke Generative Fill: use the Action Manager to call the `contentAwareFill` or `generativeFill` command with the `{{prompt}}` text.
5. Call `get_document_state` to verify the result.

## Notes

- Generative Fill requires an internet connection and a Photoshop version that supports Firefly.
- It produces a new Generative Layer — the original pixels are preserved.
- For removing objects from a selection, use the `remove-distraction` skill or content-aware fill instead.
- If Generative Fill is unavailable, fall back to content-aware fill via `run_jsx`.
