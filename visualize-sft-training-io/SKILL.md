---
name: visualize-sft-training-io
description: >-
  Produces diagrams that explain ML SFT sample input vs target tensors
  (timeline, frame strip, future labels). Use when the user cannot intuit
  dataloader I/O or asks what the model sees vs predicts.
---

# Visualize SFT Training I/O

## When to use

User asks: “模型的输入输出是什么？” or needs intuition beyond tensor shape tables.

## One-sample story

At `hist_end = t`:

```
INPUT:  video[0:t] + wrists[0:t]  (synced)
TARGET: wrists[t+1:t+K] only      (no future video)
```

## Moneky script

```bash
python3 scripts/visualize_sft_io.py --hist_end 40 --future_k 16
# → outputs/sft_io_viz/*_io_diagram.png, *_in_vs_out.png
```

## Diagram contents

1. **Timeline** — green INPUT bar, red TARGET bar, tensor shape cheat sheet
2. **Frame strip** — subsampled history frames with projected wrist dots
3. **Future plot** — xyz vs frame index (target only)

## Doc

`datasets/WRIST_SFT_IO.md` — shapes for `__getitem__` and batched collator.

## Tips

- Pick `hist_end` mid-episode (e.g. 40) so history is visible but not 81 thumbnails
- Compare **episode-level** (81 frames) vs **training sample** (one window) explicitly in text
