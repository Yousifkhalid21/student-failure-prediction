# AGENTS.md

Guidance for AI coding agents (Capy, Copilot, Claude, Codex) working in this repository.

## Project

Predict which students are at risk of failing a course, using data mining on a university-style data warehouse.
The pipeline: raw academic records -> star-schema data warehouse -> feature extraction -> ML models -> risk report.

## Planned layout

```
data/
  raw/            # source CSVs (never commit real student data)
  synthetic/      # generated sample data, safe to commit
warehouse/
  schema.sql      # star schema: fact_enrollment + dim_student, dim_course, dim_term, dim_instructor
  etl/            # scripts that load raw/synthetic data into the warehouse
features/         # SQL + Python that build model features from the warehouse
models/           # training, evaluation, saved model artifacts (gitignored)
reports/          # generated charts and risk reports
notebooks/        # exploration only; logic that matters moves into src/
src/              # importable Python package
tests/
```

Create folders only when a task needs them. Keep this file updated when the layout changes.

## Stack

- Python 3.11+, pandas, scikit-learn, XGBoost or LightGBM
- SQLite for local development; SQL kept portable to PostgreSQL
- matplotlib for charts
- pytest for tests

## Rules

1. **Privacy first.** Never commit real student records, names, or IDs. Use `data/synthetic/` for anything in the repo. Anonymize before any processing.
2. **No leakage.** Features may only use information available *before* the final grade (attendance, midterms, prior GPA, assignment scores, term history). Never use the final grade or pass/fail status as a feature.
3. **Split by term or by student**, not randomly by row, so the same student never appears in both train and test.
4. **Imbalanced target.** Failing students are a minority. Report recall, precision, F1, and ROC-AUC for the "fail" class, not accuracy alone. Try class weights or SMOTE and compare.
5. **Baselines first.** Every new model is compared against logistic regression and a decision tree.
6. **Explainability.** Each model run outputs feature importance (or SHAP values) so a lecturer can see *why* a student is flagged.
7. **Reproducible.** Fix random seeds. Training scripts take a config, not hard-coded paths.
8. **Small PRs.** One change per PR, with a short description of what changed and how it was tested.

## Commands

```
pip install -r requirements.txt
pytest -q
python -m src.etl.load --source data/synthetic
python -m src.train --config configs/baseline.yaml
```

Add commands here as they become real.

## Definition of done

- Tests pass
- No real data committed
- Metrics for the fail class are printed and saved to `reports/`
- README updated if usage changed
