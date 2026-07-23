# smartflow-skills

Skills marketplace for [SmartFlow AI](https://github.com/abdul-karim-mia/smartflow) — a
Photoshop CEP plugin. Each skill is a markdown file of reusable instructions the AI can
install and follow for a specific kind of Photoshop task.

Fetched at runtime via `list_marketplace_skills`/`install_skill` from
`https://raw.githubusercontent.com/abdul-karim-mia/smartflow-skills/main` — no build step,
no auth required (public repo). Add a skill by dropping a new `.md` file here and adding an
entry to `index.json`; it's live immediately.

## Format

```markdown
# Skill Name

> One-line tagline

## Description

What this skill does.

## Variables

- `var_name` — what it's for (default: ...)

## Instructions

1. Step-by-step, referencing SmartFlow's actual tool names
   (get_document_state, create_layer, apply_levels, run_jsx, etc.)

## Notes

- Caveats, edge cases, things to warn the user about.
```

## index.json

```json
{
  "skills": [
    { "id": "...", "name": "...", "path": "....md", "category": "...", "author": "...", "version": "1.0", "tags": [...], "description": "..." }
  ]
}
```
