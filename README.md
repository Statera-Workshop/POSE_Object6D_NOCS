# POSE_Object6D_NOCS

**PAI-SG Phase 11 `NOCS` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| NOCS | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.984 | 8 / 8 |

## Method

Per-pixel normalised object coordinates (32 bins) and mask, then a robust similarity fit to the depth map. Reference: the best constant pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Wang et al., Normalized object coordinate space for category-level 6D object pose and size estimation, CVPR 2019

## Results

Data: synthetic objects made of five coloured ellipsoids, ray-cast at 64x64; 1,024 fixed test images (unseen instances of one category, RGB-D).

Value: share of images within 10 degrees and 0.1 object units.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_nocs` | 0.984 | 0.001 | 0.201 | 1.762 -> 0.890 | pass |
| 778 | `pp_nocs_s778` | 0.984 | 0.000 | 0.200 | 1.765 -> 0.890 | pass |
| 779 | `pp_nocs_s779` | 0.987 | 0.000 | 0.200 | 1.760 -> 0.888 | pass |
| 780 | `pp_nocs_s780` | 0.985 | 0.000 | 0.200 | 1.787 -> 0.891 | pass |
| 781 | `pp_nocs_s781` | 0.989 | 0.001 | 0.201 | 1.760 -> 0.889 | pass |
| 782 | `pp_nocs_s782` | 0.989 | 0.001 | 0.201 | 1.783 -> 0.894 | pass |
| 783 | `pp_nocs_s783` | 0.985 | 0.000 | 0.200 | 1.765 -> 0.892 | pass |
| 784 | `pp_nocs_s784` | 0.993 | 0.001 | 0.201 | 1.780 -> 0.891 | pass |

All 8 finished seeds: mean 0.987, range 0.984 - 0.993 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 2094593 |
| bs | 32 |
| simple_reference | 0.001 |
| train_min | 2.9 |
| peak_vram_gb | 0.45 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_nocs_model.pth` (8.4 MB), SHA-256 `b12bd2abf9e78fcc2a551e9f2d884a21ff17f78157c0ed8b6b5b334b2bfc8b80`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model nocs --name pp_nocs
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
