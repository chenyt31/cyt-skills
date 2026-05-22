---
name: worldmodel-wrist-sft-dataset
description: >-
  Builds SFT dataloaders for WorldModel episodic video + wrist annotations
  under data/episodic_annotations and data/videos. Sliding-window history
  video+wrists → future K wrist positions in camera frame. Use for Moneky/cyt
  hand trajectory prediction training.
---

# WorldModel Wrist Video SFT Dataset

## Data layout

```
data/
├── episodic_annotations/WorldModelV1_*_task*_ep_*.npy
└── videos/gpu*_task*.mp4
```

Pairing: each `.npy` has `video_name` → `data/videos/{video_name}`.

## Annotation probe (always run once on new data)

```python
ann = np.load(path, allow_pickle=True).item()
# keys: extrinsics (T,4,4), intrinsics (3,3), video_decode_frame,
#       left/right: transl_worldspace, joints_camspace, kept_frames, ...
```

## Wrist definition (camera frame)

```python
wrist_cam = (extrinsics[t] @ [*transl_worldspace[t], 1.0])[:3]
```

Valid if `kept_frames[t]==1` and transl not all-zero. Missing hand → `None` → batch as **NaN + mask=False**.

**Do not** use `joints_camspace[:, 0]` as wrist — wrong by ~10cm in this dataset.

## Training sample at hist_end = t

| Role | Content |
|------|---------|
| INPUT | frames `0..t` + wrists `0..t` (time-synced) |
| TARGET | wrists `t+1 .. t+K` (default K=16), **no future video** |

Episode length T → **T − K** samples per episode (sliding window).

## Code in Moneky repo

| Module | Role |
|--------|------|
| `datasets/wrist_video_sft.py` | `WristVideoSFTDataset`, collator, `make_wrist_sft_dataloader` |
| `datasets/epoch_reader.py` | Full-episode load for viz |
| `datasets/WRIST_SFT_IO.md` | I/O tensor shapes |

## Tensor shapes (single sample)

- `history_frames`: `(T_hist, 3, H, W)`
- `history_wrists`: `(T_hist, 2, 3)` + `history_wrist_mask`: `(T_hist, 2)`
- `future_wrists`: `(K, 2, 3)` + `future_wrist_mask`: `(K, 2)`

Batch: history **right-aligned** pad to `T_max`; `history_len` per item.

## Config knobs

- `future_k` (default 16)
- `max_history` (0 = full history from frame 0)
- `image_size` (default 224×224)
