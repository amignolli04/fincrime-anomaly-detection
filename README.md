# Financial Anomaly & Fraud Detection Pipeline (GDPR & AI Governance)

A Python-based Financial Crime (FinCrime) and Model Risk Management (MRM) project simulating a privacy-compliant transaction monitoring workflow for European retail and SME banking.

## Executive Summary
Financial institutions face a dual challenge: detecting low-frequency, high-impact fraud (~1.5% base rate) without generating excessive false positives or violating data protection regulations. This pipeline demonstrates an end-to-end Risk Advisory approach combining **GDPR Privacy-by-Design**, **Dual-Layer Machine Learning**, **Explainability**, and **Human-in-the-Loop (HITL) Governance**.

## Architecture & Controls

### 1. GDPR Privacy-by-Design (Art. 5 & Art. 25)
* **Data Minimization:** Direct PII (`customer_name`, `iban`, `customer_id`) is stripped prior to model ingestion.
* **Pseudonymization:** Customer identifiers are replaced with salted **SHA-256 cryptographic tokens** to preserve entity-level velocity tracking without exposing raw PII.

### 2. Dual-Layer Detection Engine
* **Unsupervised Layer (`Isolation Forest`):** Flags novel, unlabeled transaction anomalies (velocity spikes, late-night cross-border wires, new devices) without relying on historical fraud labels.
* **Supervised Benchmark (`Random Forest`):** Trained with balanced class weights to optimize fraud capture on imbalanced data.
* **Evaluation:** Assessed via **Precision-Recall AUC (PR-AUC)**, Recall, Precision, and False Positive Rate (FPR) rather than raw accuracy.

![Model Performance](model_performance.png)

### 3. Model Risk Management (MRM) & EU AI Act Governance
* **Explainability:** Feature importance ranking surfaces the primary drivers behind fraud alerts to mitigate black-box model risk.
* **Algorithmic Fairness Audit:** Evaluates False Positive Rates across customer tiers (`Retail`, `Affluent`, `SME`) and payment channels to verify no segment faces disproportionate friction.
* **Human-in-the-Loop (HITL) Triage:** Routes transactions into 3 operational tiers:
  * **Tier 1:** Immediate Block & Suspicious Activity Report (SAR) Review (`rf_prob >= 0.80`)
  * **Tier 2:** Analyst Manual Review (`rf_prob >= 0.40` or `Isolation Forest` anomaly flag)
  * **Tier 3:** Auto-Approve

![Feature Importance](feature_importance.png)

## Tech Stack
`Python 3.11` | `Miniconda` | `pandas` | `numpy` | `scikit-learn` | `matplotlib` | `seaborn` | `hashlib`
