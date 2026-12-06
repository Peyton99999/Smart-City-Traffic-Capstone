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

## Ethics, Governance & Sustainability
* **Governance & Transparency:** Maintain structured logging, versioned models, and explainable feature attributions to support auditable decisions.
* **Ethics & Fairness:** Avoid over-relying on proxy congestion/risk labels without operational context, and communicate uncertainty clearly to road users.
* **Sustainability:** Use efficient tabular/tree/ensemble models and bounded inference runs to reduce unnecessary compute overhead while supporting smarter travel timing.
