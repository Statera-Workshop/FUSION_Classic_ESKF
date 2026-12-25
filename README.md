# FUSION_Classic_ESKF

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `state_spatial.state_estimation` |
| Learning paradigm (method) | non_learning |
| Role | non-learning baseline (counted apart from the models, decision 41) |
| weights_origin | not_applicable (non-learning) |
| evidence_level | not_applicable |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 5).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | non-learning algorithm |
| Data | KITTI tracking OXTS (IMU) with simulated position fixes |
| Verdict | **pass** - below holding the last fix |
| Metric | position RMSE m (lower is better) = **1.7674** (reference: chance / trivial baseline = 4.9148) |
| Compute | CPU, seed 777 |
| Seed repeats (778-781) | 4/4 pass |


## Notes

Error-state Kalman filter (Sola 2017): 15 states, own numpy implementation; 21 sequences, 8008 frames, IMU only 310.3 m; fixes are the OXTS position plus 1 m noise, so the reference trajectory and the fixes share one source; 0 s CPU; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/nb_state.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/nb_state.py --model eskf
python - <<'EOF'
import json; print(json.load(open("runs/nbs_eskf/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
