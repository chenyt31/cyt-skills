# cyt skills

Cursor Agent Skills for robotics / ML work under `Desktop/cyt`. Maintained as a standalone repo and symlinked into Cursor.

## Layout

```
skills/
├── README.md
├── configure-github/              # Git + GitHub HTTPS setup
├── cyt-agent-guidance-preferences/  # How this user steers agents
├── extract-session-to-skills/     # Turn a chat into skills + push
├── find-dataloader-in-ml-repo/    # Locate Dataset/DataLoader in ML codebases
├── worldmodel-wrist-sft-dataset/  # Wrist trajectory SFT dataloader (WorldModel)
├── mano-wrist-camera-coords/      # Correct MANO wrist in camera frame
├── visualize-wrist-on-video/      # Episode wrist overlay videos
└── visualize-sft-training-io/     # SFT input vs target diagrams
```

## Use in Cursor

```bash
mkdir -p ~/.cursor/skills
for d in /home/pndguys/Desktop/cyt/skills/*/; do
  name=$(basename "$d")
  [[ "$name" == "README.md" ]] && continue
  ln -sf "$d" ~/.cursor/skills/"$name"
done
```

Invoke explicitly (e.g. “按 `mano-wrist-camera-coords` skill 修手腕点”) or rely on description-based discovery.

## Skills index

| Skill | When to use |
|-------|-------------|
| [configure-github](configure-github/SKILL.md) | GitHub remote, PAT auth, local git identity |
| [cyt-agent-guidance-preferences](cyt-agent-guidance-preferences/SKILL.md) | Working with this user: scope, `@data`, viz-first validation |
| [extract-session-to-skills](extract-session-to-skills/SKILL.md) | Summarize a completed chat into skills and push |
| [find-dataloader-in-ml-repo](find-dataloader-in-ml-repo/SKILL.md) | Find video/image dataloaders in LLaVA-style repos |
| [worldmodel-wrist-sft-dataset](worldmodel-wrist-sft-dataset/SKILL.md) | Build/load wrist SFT data under `data/` |
| [mano-wrist-camera-coords](mano-wrist-camera-coords/SKILL.md) | Wrist 3D from `transl_worldspace` + `extrinsics` |
| [visualize-wrist-on-video](visualize-wrist-on-video/SKILL.md) | Full-epoch wrist overlay mp4 + mask plots |
| [visualize-sft-training-io](visualize-sft-training-io/SKILL.md) | Explain one training sample INPUT vs TARGET |

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` + `description` frontmatter.
2. Keep `SKILL.md` under ~500 lines.
3. **Never** commit secrets.
4. Symlink into `~/.cursor/skills/` and update this index.

## Repo

GitHub: `https://github.com/chenyt31/cyt-skills` (after push)
