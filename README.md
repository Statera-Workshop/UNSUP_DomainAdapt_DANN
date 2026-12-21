# UNSUP_DomainAdapt_DANN

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `not_applicable (learning algorithm; adapted model = perception classifier)` |
| Learning paradigm (method) | supervised (source) + unsupervised (target) |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36 (source, labelled) -> Crop36-C (target, fixed corruption, unlabelled) |
| Verdict | **pass** - converged, target accuracy above the source-only model |
| Metric | target test accuracy = **0.8215** (reference: chance / trivial baseline = 0.0421) |
| Training loss, first 10 % → last 10 % | 1.04874 → 0.20529 |
| Compute | 0.038 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

source 26716 labelled crops, target 26716 unlabelled corrupted crops, test 6699; 3000 steps, source-only reference trained with the same budget; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/uda.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/uda.py --model dann
python - <<'EOF'
import json; print(json.load(open("runs/ua_dann/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
