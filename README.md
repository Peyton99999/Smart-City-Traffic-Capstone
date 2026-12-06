# Smart-City-Traffic-Capstone
AI, ML &amp; Data Science Capstone Project
# Metro Interstate Traffic Volume — Python Data Engineering Pipeline

Develop a reliable, reproducible workflow for real-world traffic and weather data using **Python**, modular data engineering practices, and structured pipeline stages.

## Overview
This module builds a multi-stage data pipeline for the **Metro Interstate Traffic Volume** dataset, turning raw CSV records into clean, feature-rich analytical datasets, diagnostic visualisations, persistent execution logs, and a command-line interface (CLI).

## Pipeline Stages & Capabilities
* **Data Cleaning & Validation:** Parse timestamps, handle missing or malformed entries, enforce schema and range checks, and verify record integrity before downstream processing.
* **Feature Engineering:** Construct deterministic calendar, cyclical time (`sin`/`cos`), weather severity, interaction, and scaled/standardised features ready for analytics and modeling.
* **Visualisation:** Generate clear exploratory and diagnostic charts to inspect distributions, temporal patterns, and data quality.
* **Logging:** Record structured `INFO` and `WARNING` milestones across pipeline runs with timestamps, logger context, and persistent file output.
* **Command-Line Application:** Expose pipeline execution through a clean CLI entrypoint so runs can be triggered consistently with parameters and reproducible outputs.

## Workflow
1. Ingest raw traffic CSV data and run cleaning and validation checks.
2. Transform validated records through reproducible feature-engineering steps.
3. Export ML-ready data, generate visualisations, and log run milestones.
4. Run and verify the end-to-end pipeline via the command-line application.
