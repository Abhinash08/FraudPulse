# FraudPulse

A real-time machine learning fraud detection and transaction monitoring system built with Python, Scikit-learn, Apache Kafka, PySpark Structured Streaming, MySQL, and FastAPI.

> **Note:** Source code modules are currently being organized into this repository. UI previews and architecture documentation are available below.

---

## Key Features

- **Real-Time Streaming Pipeline:** Ingests and processes live financial transactions using Apache Kafka and PySpark Structured Streaming.
- **ML Fraud Classification:** Evaluates Logistic Regression and Random Forest classifiers on imbalanced financial transaction datasets with preprocessing and feature engineering.
- **Transaction Monitoring API:** Integrates ML predictions with MySQL and FastAPI for low-latency scoring, alerting, and audit logging.
- **Interactive Monitoring Dashboard:** Visualizes live transaction throughput, risk scores, flagged anomalies, and model evaluation metrics.

---

## Tech Stack

- **Machine Learning & Data:** Python, Scikit-learn, Pandas
- **Streaming & Big Data:** Apache Kafka, PySpark (Structured Streaming)
- **Backend & Storage:** FastAPI, MySQL

---

## UI Previews

### Real-Time Fraud Monitoring Dashboard
![FraudPulse Live Dashboard](docs/images/live_dashboard.png)

### ML Model Comparison & Feature Importance
![FraudPulse ML Analytics](docs/images/ml_analytics.png)

---

## Repository Structure

```text
FraudPulse/
│
├── backend/                  # FastAPI Service & Streaming ML Pipeline
│   ├── api/                  # FastAPI endpoints for transaction scoring & alerts
│   ├── database/             # MySQL connection & transaction log models
│   ├── models/               # Scikit-learn models (Random Forest, Logistic Regression)
│   ├── preprocessing/        # Data cleaning & feature engineering pipelines
│   ├── streaming/            # Apache Kafka producers/consumers & PySpark Structured Streaming
│   └── utils/                # Helper utilities & config loaders
│
├── data/
│   └── sample/               # Sample/schema references for transaction data
│
├── notebooks/                # Exploratory data analysis & model experimentation
├── tests/                    # Unit & pipeline integration tests
├── docs/images/              # UI preview screenshots
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```

---

## Author

**K Abhinash Prabhu**  
GitHub: [@Abhinash08](https://github.com/Abhinash08)
