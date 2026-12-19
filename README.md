# Commercial Flight Delay Prediction (`MLE_Flights_Delay`)

End-to-end **Machine Learning Engineering** pipeline on **AWS** predicting commercial flight departure delays of 15+ minutes (`DEP_DEL15`) across **6.49 million flights** from the 2019 U.S. airline operations dataset.

- **Interactive EDA Dashboard (Power BI):** [2019 Airline Delays & Cancellations](https://nachols1986.github.io/infovis/airport_delays.html)
- **Notebooks:** [`01_Preprocessing.ipynb`](01_Preprocessing.ipynb) · [`02_Training & Deploy.ipynb`](02_Training%20%26%20Deploy.ipynb)

---

## Business Problem & Dataset

Departure delays cascade across airline crew scheduling, gate utilization, operational cost, and passenger experience. The objective is to predict the binary target **`DEP_DEL15`** (departure delay >= 15 minutes) using pre-flight operational, fleet, and meteorological features.

- **Source:** [Kaggle — 2019 Airline Delays and Cancellations](https://www.kaggle.com/datasets/threnjen/2019-airline-delays-and-cancellations/data)
- **Scale:** 6,489,062 rows · 26 columns
- **Feature Groups:**
  - **Operations & schedule:** carrier, origin/destination airports, flight segment, distance group, month/time-of-day blocks.
  - **Weather:** precipitation (`PRCP`), snow (`SNOW`), snow depth (`SNWD`), max temperature (`TMAX`), wind speed (`AWND`).
  - **Crew & ground capacity:** flight attendants per passenger (`FLT_ATTENDANTS_PER_PASS`), ground staff per passenger (`GROUND_SERV_PER_PASS`).
  - **Geography:** airport coordinates (latitude/longitude).

## AWS Cloud Architecture

The pipeline was prototyped locally in Python (`pandas`, `XGBoost`, `TensorFlow`) and migrated to a managed AWS workflow for scalability:

```text
Kaggle CSV ──▶ Amazon S3 (raw) ──▶ AWS Glue / PySpark (ETL & feature engineering)
                                         │
                                         ▼
                               Parquet + Glue Catalog ──▶ Amazon Athena
                                                               │
                                                               ▼
                                          Amazon SageMaker (Training, Tuning & Endpoint)
```

| Layer | AWS Service | Implementation |
|---|---|---|
| **Storage** | Amazon S3 | Raw CSV landed in `data-bucket-itba-delays`; processed outputs written as Parquet. |
| **Access Control** | AWS IAM | Separated least-privilege roles: `GlueRole` (read/write S3 + Glue Catalog) and `SMRole` (read-only consumption from SageMaker). |
| **Distributed ETL** | AWS Glue (PySpark) | Migrated preprocessing from pandas to PySpark: seasonal features from latitude/month, schedule bucketing, scaling, categorical encoding, and null handling ([`01_Preprocessing.ipynb`](01_Preprocessing.ipynb)). |
| **Query & Serving** | Amazon Athena + SageMaker | Queried Glue-cataloged Parquet tables directly from Athena into SageMaker for training, hyperparameter tuning, and managed real-time endpoint deployment ([`02_Training & Deploy.ipynb`](02_Training%20%26%20Deploy.ipynb)). |

## Model Results

| Model | Evaluation Metric (AUC) | Notes |
|---|---|---|
| **XGBoost** | **0.9356** | Best overall performance; strong robustness to outliers and mixed tabular features. |
| **Neural Network** | **0.6779** | Deployed end-to-end as a managed SageMaker inference endpoint to validate real-time serving. |

### Evaluation & Deployment Evidence

**XGBoost ROC / Results (`AUC = 0.9356`)**

![XGBoost evaluation](Images/1.jpg)

**Neural Network Evaluation (`AUC = 0.6779`)**

![Neural Network evaluation](Images/2.jpg)

**Managed Endpoint Deployed on Amazon SageMaker**

![Deployed SageMaker Endpoint](Images/3.jpg)

---

## Credits

Developed as part of the **Cloud Data Engineering (MLE.01 — Machine Learning Engineering)** program at **ITBA (2024)** by José Ignacio López Sáez, D. Nicolás Morelli, Facundo G. Argibay, and Lucas Franco.
