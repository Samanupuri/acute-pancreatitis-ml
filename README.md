# AI and Machine Learning in Acute Pancreatitis

[![CI](https://github.com/OWNER/acute-pancreatitis-ml/actions/workflows/ci.yml/badge.svg)](https://github.com/OWNER/acute-pancreatitis-ml/actions/workflows/ci.yml)
![Status](https://img.shields.io/badge/status-design%20phase-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

M.Tech dissertation project (Computer Science & Engineering), J.C. Bose University of Science & Technology, YMCA, Faridabad.
**Author:** Samanu Puri (Roll No. 25001504014) · **Supervisor:** Dr. Komal Bhatia · July–Dec 2026

> **Status: design phase. No model has been trained yet**, because credentialed access to MIMIC-IV and eICU is still being arranged. This repository holds the research design, the literature work, and the tested building blocks for the pipeline. It contains no performance results for the proposed framework. Any numbers quoted in `docs/` come from the cited papers.

## The problem

Acute pancreatitis (AP) affects about 34 per 100,000 people a year. Roughly 80% of cases are mild, but about 20% become moderately severe or severe, with 20–40% mortality reported in those cases. A patient who looks mild on arrival can deteriorate within 48–72 hours. Routine scores (Ranson, BISAP, HAPS, APACHE II) use static inputs and fixed cut-offs, and they discriminate only moderately. In Thapa et al. (2022), BISAP reached an AUROC of 0.682 and HAPS 0.533 for severe AP.

## What this project does

It designs and evaluates a **multimodal, dynamically updating and explainable ML framework** for severity and complication prediction in AP. It is built on public critical-care data: **MIMIC-IV for development and eICU for external testing**.

Research questions:

| | Question |
|---|---|
| RQ1 | Do ML models outperform Ranson, APACHE II and BISAP on the same cohort? |
| RQ2 | How much discrimination is lost when a MIMIC-IV model is applied to eICU without retraining? |
| RQ3 | Does a dynamically updating model beat a single admission-time prediction? |
| RQ4 | Are SHAP explanations clinically plausible and stable across both cohorts? |

## Pipeline

```
MIMIC-IV / eICU -> cohort (ICD-9 577.0 / ICD-10 K85) -> pre-processing -> baselines (Ranson, APACHE II, BISAP)
                                                                       -> static ML (LR, RF, XGBoost, LightGBM)
                                                                       -> dynamic model (risk at 12/24/48/72 h)
                -> evaluation + SHAP -> external validation on eICU (no retraining) -> failure / OOD analysis
```

Four design rules from the literature review are enforced in code and tests:

1. Endpoints are fixed in `configs/endpoints.yaml` before any modelling.
2. All splits are at **patient level** (`src/appred/splits.py`).
3. No variable recorded after the prediction time may enter a feature (`src/appred/leakage.py`).
4. Every ML result is reported next to a like-for-like baseline and an external test.

## Repository layout

```
configs/      cohort, endpoint and experiment definitions (audit these, not the code)
src/appred/   splits, leakage checks, baseline scores, metrics, cohort constants
tests/        unit tests for the rules above
sql/          extraction queries (to be written once data access is granted)
notebooks/    reporting notebooks (tables, calibration curves, SHAP plots)
data/         local only; never committed (see data/README.md)
docs/         project report, slides, survey paper, roadmap, data-access notes
```

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
pytest
```

## Data access (important)

MIMIC-IV and eICU are distributed through [PhysioNet](https://physionet.org/) and need credentialed access, CITI training and a signed data use agreement. **Never commit patient-level data or derived row-level files.** See [`docs/DATA_ACCESS.md`](docs/DATA_ACCESS.md).

## Progress

| Module | Status |
|---|---|
| M1 Data access and extraction | Access being arranged |
| M2 Cohort and endpoints | Queries being defined (`configs/`) |
| M3 Pre-processing and features | Designed |
| M4 Baseline scores | BISAP and Ranson implemented; APACHE II to do |
| M5 Static ML models | Designed |
| M6 Dynamic model | Designed |
| M7 Evaluation and interpretability | Metrics implemented; SHAP to do |
| M8 External validation | Planned |
| M9 CT feature extension | Later phase (needs an annotated CT dataset) |

Full schedule: [`docs/ROADMAP.md`](docs/ROADMAP.md).

## Documents

- [Project report](docs/Project_Report.pdf)
- [Project presentation](docs/Project_Presentation.pptx)
- [Survey paper](docs/Survey_Paper.pdf) (unpublished manuscript)

## Limitations

ICU-only cohorts, possibly inconsistent recording of infected necrosis, cohort sizes (1,054 MIMIC-IV and 764 eICU AP admissions) are reference figures from Si et al. and are to be confirmed on extraction, retrospective data, and no annotated CT dataset chosen yet.

## Citation

See [`CITATION.cff`](CITATION.cff).

## License

Code is released under the [MIT License](LICENSE). The documents in `docs/` are the author's academic work; please cite them if you reuse them.
