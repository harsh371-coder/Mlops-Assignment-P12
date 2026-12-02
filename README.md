# P12 — Pipeline Orchestration

Implement an Airflow-style task dependency runner in Python for a repeatable ML pipeline.

**Academic coursework:** SCSE3040 Machine Learning Operations, Bennett University. This repository contains the practical notebook and student exercise work, based on the course lab materials.

## Concepts practiced

DAG ordering and cycle detection; validation; training; artifact saving; retries, idempotence and cron schedules.

## Notebook

[Open the practical notebook](P12.ipynb)

## Run locally

Use the existing course Python environment, or create a virtual environment and install Jupyter plus the relevant libraries:

```bash
python -m pip install jupyter numpy pandas scikit-learn joblib
jupyter notebook
```

Open the notebook and execute the cells in order. Follow its environment checks and dataset setup; additional dependencies may be required. 

## Scope

This is a learning exercise, not a production deployment. Refer to notebook outputs and self-checks for results; execution has not been independently verified.

## Course source

[SCSE3040 lab materials](https://github.com/Bennett-MLOps-Lab/SCSE3040-Lab)
