# Smart-City-Traffic-Capstone
AI, ML &amp; Data Science Capstone Project

# Metro Interstate Traffic Volume — End-to-End Mobility Analytics & AI Capstone
An end-to-end smart-city mobility analytics and machine learning project analyzing **48,187 hourly traffic and weather records** along westbound **I-94 (Minneapolis–St Paul)** to improve corridor traffic management and commuter travel timing.

## Project Architecture & Workflow

### Part 1: Exploratory Data Analytics & Business Intelligence
* **SQL & Statistical Analysis:** Queried hourly traffic volumes across time-of-day windows, weekday vs. weekend splits, and weather categories using SQL, descriptive statistics, correlation analysis, and conditional probabilities.
* **Power Query & Power BI:** Cleaned raw records and built interactive Power BI dashboards communicating rush-hour peaks (>5,000 vehicles/hr), weekend traffic drops, and adverse-weather congestion probabilities to non-technical stakeholders.

### Part 2: Python Data Engineering Pipeline
* **Modular Cleaning & Validation:** Built a reproducible Python pipeline (`NumPy`, `Pandas`) to parse timestamps, handle missing entries, validate schemas, and remove anomalies.
* **Feature Engineering:** Engineered 33 ML-ready variables including cyclical time encodings (`Hour_Sin`, `Hour_Cos`, `DayOfWeek_Sin`, `DayOfWeek_Cos`), standardized weather metrics (`Temp_Celsius_ZScore`), interaction terms (`TempC_x_Cloud_Ratio`), and congestion targets (`Metro_Interstate_Traffic_Volume_ML Ready.csv`).
* **Observability, Visualisation & CLI:** Added `Matplotlib` diagnostic charts, persistent file logging (`MLflow logs`), and a command-line interface (CLI) for repeatable execution.

### Part 3: Applied Machine Learning, AI & MLOps
* **Supervised Learning:** Compared baselines against tree ensembles—`RandomForestClassifier` achieved `ROC AUC = 0.9978` (`F1 = 0.9503`) for proxy high-risk congestion, while `HistGradientBoostingRegressor` cut demand error by `68.6%` (`MAE = 259.41`, `R² = 0.9474`) over `LinearRegression`.
* **Unsupervised Discovery:** Segmented 4 operational traffic regimes via K-means clustering and extracted high-lift association rules (e.g., weekday morning rush + rain $\rightarrow$ `High` congestion with `Lift = 3.49`, `87.3%` confidence).
* **Deep Learning & Explainability:** Trained a multi-layer neural network (`MLPRegressor`, `Test MAE = 284.21`, `R² = 0.9454`) paired with feature attribution analysis confirming cyclical hour features as primary demand drivers.
* **Travel-Timing Recommendation Engine:** Translated historical hourly and weather profiles into plain-language departure window recommendations tailored to day type and conditions.
* **MLOps & Responsible AI:** Versioned models (`v1.0` Ridge, `v2.0` HistGradientBoosting, `v3.0` Stacking Ensemble with `MAE = 244.56`, `R² = 0.9562`), tracked runs in **MLflow** (SQLite backend), simulated a `/predict` API service, monitored error/PSI drift (`PASS / Normal` vs. `ALERT / Requires investigation`), and evaluated proxy-label bias, governance, and compute sustainability.
