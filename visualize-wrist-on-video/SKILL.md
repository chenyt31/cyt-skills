---
name: visualize-wrist-on-video
description: >-
  Visualizes full episodic wrist trajectories on video: mask plots, 3D→2D
  projection, cubic spline for gaps, export mp4/png to outputs/. Prefers PIL+
  imageio when OpenCV breaks on NumPy 2.x. Use to verify annotation alignment.
---

# Visualize Wrist on Video

## Workflow

1. `WristEpisodeReader(data_root).load(episode)` — full epoch frames + wrists
2. Plot **xyz + mask** per hand → `*_wrist_mask.png`
3. Spline valid `(t → xyz)` per hand, project to UV, draw trail + dots → `*_wrist_overlay.mp4`

## Scripts (Moneky)

```bash
python3 scripts/visualize_wrist_epoch.py --all
# outputs/wrist_viz/
```

## Drawing rules

| Element | Meaning |
|---------|---------|
| Solid dots | `mask=True` measured wrist |
| Polyline | Cubic spline through valid samples (display only) |
| White ring | Current frame |

Colors: left cyan `#00b4ff`, right orange `#ff5020`.

## OpenCV / NumPy 2.x

If `import cv2` fails (`_ARRAY_API`), use **PIL.ImageDraw** + **imageio.mimsave** — do not block on fixing cv2.

## Prerequisites

- `decord` for frame read
- `scipy.interpolate.CubicSpline` for gaps
- `outputs/` in `.gitignore`

## After wrist definition fix

Re-run viz whenever parser changes; user validates by **watching overlay mp4**, not only loss curves.
