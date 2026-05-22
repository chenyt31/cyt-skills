---
name: extract-session-to-skills
description: >-
  Turns a completed Cursor chat into multiple Cursor Agent Skills under
  Desktop/cyt/skills: task workflows, domain fixes, and user guidance prefs.
  Use when the user asks to summarize a conversation into skills and push to GitHub.
---

# Extract Session to Skills

## What to capture

1. **Task workflows** — repeatable steps (find dataloader, build dataset, viz, push)
2. **Domain facts** — bugs and correct formulas (e.g. MANO transl vs joint 0)
3. **User steering** — `@data`, minimal scope, 继续, verify with viz, outputs gitignore
4. **Repo-specific paths** — scripts, modules, output dirs

Split into **multiple small skills** (one concern each), not one giant file.

## Skill layout

```
skills/<skill-name>/SKILL.md   # YAML: name, description; body <500 lines
```

Follow [create-skill](~/.cursor/skills-cursor/create-skill/SKILL.md): third-person `description`, trigger terms, concise body, optional `reference.md`.

## Never include

- GitHub PATs, passwords, API keys (placeholders only)
- User tokens from chat — remind revoke after push

## Update `skills/README.md`

Table: skill name | when to use | symlink hint to `~/.cursor/skills/`.

## Push workflow (`/home/pndguys/Desktop/cyt/skills`)

Follow **configure-github** skill:

```bash
cd /home/pndguys/Desktop/cyt/skills
git init   # if needed
git config --local user.name "<user>"
git config --local user.email "<email>"
# credential.helper store + ~/.git-credentials (token NOT in repo)
git add .
git commit -m "Add skills from <session topic>"
gh repo create <repo-name> --public --source=. --remote=origin --push
# or git remote add origin + git push -u origin main
```

Default GitHub user for cyt: `chenyt31`. Repo name: e.g. `cyt-skills` or `skills`.

## Quality check

- [ ] Each skill has WHAT + WHEN in description
- [ ] Actionable commands and paths tested in session
- [ ] User preferences skill separate from domain skills
