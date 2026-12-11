# student-failure-prediction

My Computer Science graduation project: predicting which students are at risk of failing a course, using data mining on a university-style data warehouse.

## Goal

Flag at-risk students early in the term, with a clear reason for each flag, so lecturers can step in before the final exam.

## Approach

- Star-schema data warehouse built from academic records (enrollments, courses, terms, assessments)
- Features drawn only from data available before the final grade
- Baseline models (logistic regression, decision tree) compared with gradient boosting
- Metrics focused on the "fail" class: recall, precision, F1, ROC-AUC
- Explainable output (feature importance / SHAP) for every prediction

## Status

Early stage. Built with AI coding agents, including Capy. See AGENTS.md for the rules agents follow in this repo.

## Data

Only synthetic or fully anonymized data is committed. No real student records are stored here.
