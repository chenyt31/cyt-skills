---
name: mano-wrist-camera-coords
description: >-
  Extracts MANO hand wrist position in camera coordinates from WorldModel-style
  npy annotations. Uses transl_worldspace and extrinsics, not joints_camspace[0].
  Use when overlay points miss the wrist or when defining wrist labels for training.
---

# MANO Wrist in Camera Coordinates

## Symptom

Projected `joints_camspace[:, 0]` lands on knuckle/palm, ~100px off true wrist in 640×368 video.

## Root cause

In this dataset, **joint index 0 ≠ MANO root**. Closest joint to root translation is often index **9**, but the canonical fix is **`transl_worldspace`**.

## Correct extraction

```python
def wrist_cam(ann, hand_key: str, t: int) -> np.ndarray | None:
    hand = ann[hand_key]
    if not hand["kept_frames"][t]:
        return None
    transl = hand["transl_worldspace"][t]
    if np.allclose(transl, 0):
        return None
    pos = (ann["extrinsics"][t] @ np.append(transl, 1.0))[:3]
    if pos[2] <= 1e-4:
        return None
    return pos.astype(np.float32)
```

## Validation checks

```python
# transl_cam should ≈ joints_camspace[t, 9], not [t, 0]
tc = (ext @ np.append(transl, 1))[:3]
np.linalg.norm(tc - hand["joints_camspace"][t, 9])  # ~0.006 m
np.linalg.norm(tc - hand["joints_camspace"][t, 0])  # ~0.095 m
```

## Project to pixels

```python
u = fx * X/Z + cx
v = fy * Y/Z + cy
# intrinsics from ann["intrinsics"]; video often 640×368 with cx=320, cy=184
```

## Hand validity

Use `kept_frames[t]` **and** non-zero transl. Left hand may be invalid for entire episode (`anno_type='right'`).
