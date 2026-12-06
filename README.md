# Smart-City-Traffic-Capstone
AI, ML &amp; Data Science Capstone Project
# Metro Interstate Traffic Volume — Applied ML, AI & MLOps (Part 3)

Transform earlier data analytics and data-engineering workflows into an intelligent, data-driven corridor solution using **machine learning**, **unsupervised discovery**, **deep learning with explainability**, **travel-timing recommendations**, and **MLOps simulation**.

## Key Components
* **Supervised ML & Baselines:** Benchmark linear/logistic baselines against tree ensembles across regression (`MAE`, `R²`) and classification (`Accuracy`, `Precision`, `Recall`, `F1-Score`, `ROC AUC`), ranking top temporal and weather drivers.
* **Unsupervised Learning:** Apply K-means clustering to segment traffic regimes and association rule mining to uncover high-lift temporal and weather rules linked to congestion levels.
* **Deep Learning & Explainability:** Train a neural network for hourly traffic demand prediction (`traffic_volume`) paired with explainability analysis (SHAP with permutation importance fallback) and fit diagnostics.
* **Travel-Timing Recommendation System:** Convert historical traffic and weather patterns into plain-language travel-window recommendations tailored to day type and conditions.
* **MLOps Simulation:** Version candidate models, track parameters/metrics/artifacts in MLflow (SQLite backend), mock a `/predict` inference service, monitor error and feature drift (`PSI`), and report `PASS / Normal` versus `ALERT / Requires investigation`.

## 1. Travel-Timing Recommendation Engine
Because the I-94 dataset represents a single corridor, the engine optimizes **travel timing** (`Hour`, `Day_Type`) and **weather context** rather than route selection. It aggregates historical hourly volumes, ranks candidate departure windows, and generates plain-language guidance—for example, recommending off-peak windows like `08:00 PM–09:00 PM` (~2,842 vehicles/hr) over peak weekday rush hours (>5,000 vehicles/hr) or rainy morning commutes (`Lift = 3.49` for high congestion).

## 2. Deployment & MLOps Simulation
* **Model Versioning (6.1):** Benchmarked `v1.0` Ridge (`MAE = 813.81`, `R² = 0.7257`), `v2.0` HistGradientBoosting (`MAE = 248.57`, `R² = 0.9559`), and `v3.0` Stacking Ensemble (`MAE = 244.56`, `R² = 0.9562`), promoting `v3.0` as the production candidate.
* **MLflow Tracking (6.2):** Logged parameters, metrics, model version tags, and prediction artifacts in SQLite (`mlflow.db`) under `Metro_Interstate_Traffic_MLOps_Simulation`.
* **Deployment Mock-Up (6.3):** Simulated a `POST /predict` microservice (`TrafficDemandDeploymentService`) validating payloads, imputing missing values, and returning predicted volume plus congestion tiers.
* **Monitoring & Alerting (6.4–6.5):** Tracked error drift (`MAE`) and feature drift (`PSI`). Normal batches returned **`PASS / Normal`** (`MAE = 244.56`, `Max PSI = 0.0008`), while simulated weather/timing drift triggered **`ALERT / Requires investigation`** (`MAE = 1,327.59`, `Max PSI = 2.4082`).

## Ethics, Governance & Sustainability
* **Governance & Transparency:** Maintain structured logging, versioned models, and explainable feature attributions to support auditable decisions.
* **Ethics & Fairness:** Avoid over-relying on proxy congestion/risk labels without operational context, and communicate uncertainty clearly to road users.
* **Sustainability:** Use efficient tabular/tree/ensemble models and bounded inference runs to reduce unnecessary compute overhead while supporting smarter travel timing.
