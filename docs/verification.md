# Verification status

Checked November 26, 2026 against source commit `4468d8215f0a92960ed901ab64e43b1753eb8cae`, using Python 3.12.12 on macOS arm64.

## What ran

```sh
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
python -m pytest tests/test_state_labeling.py tests/test_calibration.py tests/test_metrics.py
```

**26 tests passed.** These test state-labeling rules, calibration utilities, and metrics using test inputs. They are software checks, not clinical validation or evidence of predictive performance.

## What is blocked

Running the full suite with `python -m pytest` fails during collection:

```text
ModuleNotFoundError: No module named 'cgm_risk_eval.data'
```

The tracked source does not include the `cgm_risk_eval.data` or `cgm_risk_eval.models` packages referenced by the evaluation runner. The full baseline/evaluation commands are therefore not reproducible from this checkout. No patient data was loaded and no model comparison, calibration result, or clinical outcome is reported.

## What reviewers can inspect now

- [State definitions](../configs/state_definitions.yaml) and [labeling](../src/cgm_risk_eval/states/labeling.py): how observations are assigned state tags.
- [Calibration metrics](../src/cgm_risk_eval/metrics/calibration_metrics.py): probability quality is evaluated separately from point forecast error.
- [Evaluation protocol](evaluation-protocol.md): intended splitting and evaluation procedure.
- [Runner](../src/cgm_risk_eval/evaluation/runner.py): the current baseline probability conversion is a fixed-scale sigmoid, explicitly a placeholder rather than a calibrated risk model.

To complete the pipeline, restore or implement the missing data/model packages, pass the full suite, and run the complete path on a clearly labeled synthetic fixture before using an approved research dataset. Any later empirical report should name its dataset, split, model versions, uncertainty estimates, and limitations.

The root ignore rules for dataset and model artifacts were narrowed to `/data/` and `/models/` so future Python source packages with those names can be tracked. This does not restore the missing code.
