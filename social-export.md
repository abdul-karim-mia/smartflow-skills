# Social Media Export

> Export the document at the correct dimensions for various social media platforms

## Description

Produces one image per requested social media platform from the active document, each resized and cropped to the platform's recommended dimensions.

## Variables

- `platforms` — comma-separated list of platforms (default: instagram_post, instagram_story, x_post)
- `format` — `jpeg` or `png` (default: jpeg)
- `quality` — JPEG quality 1-12 (default: 9)
- `output_dir` — directory to save exports (default: ask user)

## Instructions

1. Call `get_document_state` to confirm an active document and note its dimensions.
2. For each platform in `{{platforms}}`:
   - Duplicate the document via `run_jsx`.
   - Resize/crop to the platform's recommended dimensions:
     - **instagram_post**: 1080x1080 (square), center crop
     - **instagram_story**: 1080x1920 (vertical), center crop
     - **instagram_reel**: 1080x1920 (vertical)
     - **x_post**: 1600x900 (16:9), center crop
     - **x_header**: 1500x500 (banner), center crop
     - **facebook_post**: 1200x630 (1.91:1), center crop
     - **facebook_cover**: 851x315 (banner)
     - **linkedin_post**: 1200x627, center crop
     - **linkedin_banner**: 1584x396
     - **youtube_thumbnail**: 1280x720 (16:9)
     - **tiktok_vertical**: 1080x1920
     - **pinterest_pin**: 1000x1500 (2:3)
   - Export using `export_jpeg` or `export_png`.
   - Close the duplicate without saving.
3. Present the output paths grouped by platform.

## Notes

- The source document is never modified.
- Center cropping means important content near the edges may be cropped out.
- For best results, set up the document with safe margins before running this skill.
- Platform dimensions change occasionally — verify current specs if results look off.
