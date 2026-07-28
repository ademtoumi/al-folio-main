---
layout: page
title: Log-Based Anomaly Detection in Distributed Systems
description: Engineering & Master's Graduation Thesis — ESI-SBA, 2025–2026
img:
importance: 1
category: AI & Data Science
related_publications: true
---

Engineered a complete real-time anomaly detection system for distributed infrastructure: log streams ingest through Apache Kafka, cloud-deployed ML and transformer-based models run parallel inference, results persist to PostgreSQL, and an interactive Streamlit dashboard surfaces live alerts. Submitted as a dual thesis for the State Engineer's Degree and M.Sc. in AI & Data Science at ESI-SBA.

## Key System Components

- **Real-Time Streaming Pipeline:** Apache Kafka → FastAPI inference services → PostgreSQL database → Streamlit real-time monitoring dashboard.
- **Multi-Model Benchmark:** Evaluated 11 machine learning, deep learning, and transformer architectures (including SVM, Random Forest, BiLSTM, Autoencoders, and LogBERT) across HDFS, BGL, and Spirit log datasets under strict temporal data splitting.
- **Explainable AI (XAI):** SHAP and LIME post-hoc interpretability module providing on-demand token-level attribution for every anomaly alert.
- **Data Engineering:** Drain log parsing, session windowing, and TF-IDF vectorization with zero-leakage guarantees.

## Selected Benchmark Results

| Dataset | Best Performing Architecture | Peak F1 Score |
|---------|-----------------------------|---------------|
| HDFS (Supervised) | Attention-BiLSTM | 0.9958 |
| HDFS (Unsupervised) | BiLSTM-AE Optimized | 0.9571 |
| BGL | SVM / Random Forest | ≈ 0.997–0.999 |
| Spirit | Attention-BiLSTM | 0.9833 |

## Repositories & Documents

- [Log Anomaly Detection on GitHub](https://github.com/ademtoumi/log-anomaly-detection)
- [Engineering Thesis (PDF)](https://github.com/ademtoumi/log-anomaly-detection/blob/main/Engineer_Thesis.pdf)
- [Master's Thesis (PDF)](https://github.com/ademtoumi/log-anomaly-detection/blob/main/Master_Thesis.pdf)

## Technologies

`Python` `PyTorch` `TensorFlow` `Scikit-learn` `FastAPI` `Apache Kafka` `PostgreSQL` `Streamlit` `SHAP` `LIME` `Docker`
