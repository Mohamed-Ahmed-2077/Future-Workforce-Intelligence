---
title: Employee Attrition API
emoji: 📊
colorFrom: blue
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# Employee Attrition API

This FastAPI service estimates attrition risk using Logistic Regression, Random Forest and XGBoost. It loads the fitted models and scaler from `powerbi/models/` relative to `app.py`. Only load trusted model files.

See [Getting started](../README.md#getting-started) for installation. From this folder, run `python -m uvicorn app:app --port 7860`.

| Endpoint | Use |
| --- | --- |
| `GET /` | Check service health |
| `GET /fields` | Inspect the 30 input fields and category values |
| `POST /predict` | Submit a single employee record as JSON and compare three predictions |

The [three sample records](test-employees.csv) use the same column names as the source dataset. Send only the fields listed in `raw_columns`. The [HTML interface](src/index.html) points to the hosted API. To preview with a local API, set the `API` variable in a local copy and serve the HTML over HTTP. Use `python scripts/validate.py` on the original hosted configuration to check the UI and DAX files.

The `backup/` folder preserves earlier development files, including a second copy of the prediction service originally stored alongside the assistant. It is excluded from the Docker build.
