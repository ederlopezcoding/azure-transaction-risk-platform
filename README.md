# Azure Transaction Risk Platform

## Overview

This project builds a **cost-efficient, end-to-end transaction risk scoring system** on Azure.
It ingests raw financial transaction data, transforms it into structured datasets, computes behavioral features, and applies both **rule-based logic and machine learning** to produce actionable risk decisions.

The system is designed to reflect how real-world fraud platforms operate: not just predicting fraud, but **supporting operational decisions** such as allowing, reviewing, or blocking transactions.

---

## Business Problem

Financial systems process large volumes of transactions where only a small fraction are fraudulent.
Without an effective risk scoring system, organizations face two major issues:

* **Missed fraud** → direct financial loss
* **Excessive false positives** → overwhelmed analysts and poor customer experience

This project simulates a **fraud decisioning platform** that balances fraud detection performance with analyst review capacity, using both interpretable rules and ML-based risk scoring.

---

## Architecture

The system follows a **batch-first cloud architecture**:

* **Azure Blob Storage** → raw and intermediate data storage
* **Azure Data Factory (ADF)** → data ingestion and pipeline orchestration
* **Azure SQL Database** → structured data layers (staging, curated, features, scoring)
* **Python (local)** → feature engineering, model training, and batch scoring
* **Outputs** → scored transactions and analyst-facing views in SQL

This design prioritizes **realism, cost efficiency, and strong data engineering signal**.


The structure separates:

* **data engineering (SQL, pipelines)**
* **ML logic (Python)**
* **documentation and system design**

## Tech Stack

* **Cloud:** Azure Blob Storage, Azure Data Factory, Azure SQL Database
* **Languages:** Python, SQL
* **ML:** scikit-learn (logistic regression, gradient boosting)
* **Data Processing:** pandas
* **Version Control:** Git, GitHub
