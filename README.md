# cyt skills

Cursor Agent Skills maintained under this directory.

## Layout

```
skills/
├── README.md                 # This file
└── configure-github/
    └── SKILL.md              # Git + GitHub HTTPS setup workflow
```

## Use in Cursor

Skills are loaded from `~/.cursor/skills/` by default. To use skills from this repo, symlink or copy:

```bash
mkdir -p ~/.cursor/skills
ln -sf /home/pndguys/Desktop/cyt/skills/configure-github ~/.cursor/skills/configure-github
```

After linking, invoke explicitly in chat (e.g. “按 configure-github skill 配置 GitHub”) or rely on description-based discovery if `disable-model-invocation` is not set.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with YAML frontmatter (`name`, `description`).
2. Keep `SKILL.md` under ~500 lines; put long references in sibling files.
3. Never store secrets (tokens, passwords) in skill files—use placeholders.
4. Symlink new skill folders into `~/.cursor/skills/`.

## Skills index

| Skill | When to use |
|-------|-------------|
| [configure-github](configure-github/SKILL.md) | Set up GitHub remote, PAT auth, local git identity for a repo |
