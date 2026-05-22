---
name: cyt-agent-guidance-preferences
description: >-
  Captures how the cyt user steers Cursor agents: minimal diffs, run tools
  yourself, @path data references, Chinese summaries, outputs/ gitignore,
  fix bugs with evidence then re-visualize. Use when working with this user
  on robotics/ML repos under Desktop/cyt.
---

# cyt User Guidance & Preferences

## How the user directs work

| Pattern | What to do |
|---------|------------|
| `@data` / `@path` | Treat as **source of truth**; inspect that directory first (structure, `.npy`, videos), do not guess schema |
| “只要 SFT dataloader” | **Scope down** — no full training stack unless asked |
| “继续” | Resume last blocked step (e.g. fix env, rerun viz); do not restart unrelated work |
| “fix bug” + visual complaint | Reproduce → find root cause in **data semantics** (not only draw code) → fix parser → **regenerate** outputs for verification |
| “总结成技能 / push skills” | Extract **reusable** workflows + user prefs; never commit secrets |

## Coding preferences (from user rules + session)

- **Minimal scope**: smallest correct diff; no drive-by refactors
- **Match existing conventions** in the repo before adding new modules
- **Run commands yourself** in the real environment; do not stop at “you can run…”
- **No over-engineering**: no extra abstractions for one-off helpers
- **Tests** only when they add real coverage or user asks
- **No commits** unless explicitly requested
- **`outputs/`** and local viz → add to `.gitignore`, not tracked

## Communication

- Clear technical prose; Chinese is fine when user writes in Chinese
- Use **code citations** ` ```start:end:path ` for navigation
- Proportional answers — simple tasks stay short
- After viz/debug tasks, point to **concrete output paths** under `outputs/`

## Robotics / ML context (this user)

- Episodic video + `.npy` annotations (WorldModel / MANO-style hands)
- Wrist = **3D position in camera frame**, 2 hands × 3 DoF; missing hand = `None` / NaN + mask
- Training intent: **history video + history wrists → future K wrist positions** (often K=16), not future video

## When stuck

1. Inspect binary annotations with a short Python probe (`allow_pickle=True`, print keys/shapes)
2. Validate against video frame count and `video_name` field
3. Visual overlay on video before claiming alignment is correct

## Security

If user pastes a GitHub PAT in chat: use for push setup only, **never** store in skill/repo files; remind them to **revoke and rotate** the token.
