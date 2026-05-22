---
name: find-dataloader-in-ml-repo
description: >-
  Locates training dataloaders in unfamiliar ML repos (LLaVA, HF Trainer,
  custom Dataset). Use when the user asks where the dataloader is, how video
  data is loaded, or how to hook a new dataset into training.
---

# Find Dataloader in an ML Repo

## Search order

1. **Grep** `DataLoader`, `Dataset`, `make_.*data_module`, `__getitem__`, `video_folder`
2. **Glob** `**/train*.py`, `**/dataset*.py`, `scripts/**/train*.sh`
3. Read **training entry** (`train.py`, `trainer`) for `Dataset` class + `collate_fn`
4. Check **shell scripts** for CLI args (`--data_path`, `--video_folder`, yaml paths)

## LLaVA-style pattern (this monorepo family)

| Piece | Typical path |
|-------|----------------|
| Dataset + collator | `llava/train/train.py` → `LazySupervisedDataset`, `DataCollatorForSupervisedDataset` |
| DataModule factory | `make_supervised_data_module()` |
| PyTorch DataLoader | `llava/train/llava_trainer.py` → `get_train_dataloader()` |
| Video frame IO | `llava/utils.py` → `process_video_with_decord` |
| Train launch | `scripts/video/train/*.sh`, `exp.yaml` |

Custom SFT for new modalities → **prefer new module** under `datasets/` rather than patching LLaVA unless integration is requested.

## Report back to user

- File paths + class/function names
- What each sample dict contains (keys, shapes)
- How video/annotation paths are wired (CLI vs yaml)

## Do not assume

- A file named `*dataloader*.py` exists
- Video understanding uses a separate dataloader — often **same** `LazySupervisedDataset` with `"video"` key in JSON
