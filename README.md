# FactoryPulse AI

**Industrial intelligence | Predictive maintenance | Business intelligence**

FactoryPulse AI is an end-to-end analytics prototype that combines industrial data analysis, a PostgreSQL data warehouse, machine learning and interactive reporting to identify operating conditions associated with machine failures and support maintenance decisions.

![FactoryPulse AI — Power BI dashboard](docs/dashboard-overview.png)

## Project at a glance

| Indicator | Result |
| :--- | ---: |
| Machine observations | 10,000 |
| Observations with a failure | 339 |
| Overall failure rate | 3.39% |
| Data warehouse | 1 fact table + 5 dimensions |
| ML test set | 2,000 observations |
| Failures detected on test set | 56 / 68 (82.35% recall) |

## Business objective

Unexpected equipment failures can disrupt production and increase maintenance costs. FactoryPulse AI explores how operating measurements can help maintenance teams identify higher-risk conditions, prioritize inspections and make evidence-based decisions.

## Architecture

```mermaid
flowchart TD
    A[AI4I 2020 CSV] --> B[PostgreSQL staging table]
    B --> C[Dimensional data warehouse]
    C --> D[Power BI dashboard]
    A --> E[Python and Pandas]
    E --> F[Scikit-learn preprocessing and training]
    F --> G[Saved model and evaluation report]
    G --> H[Streamlit prediction interface]
    A --> H
```

## Technology stack

| Technology | Purpose |
| :--- | :--- |
| Python & Pandas | Data analysis, feature selection and preparation |
| PostgreSQL & SQL | Data storage, transformations and dimensional modeling |
| Scikit-learn | Classification pipeline, training and evaluation |
| Joblib | Model serialization and loading |
| Streamlit | Interactive analysis and individual predictions |
| Power BI & DAX | KPIs, analytical visuals and risk matrix |
| Git & GitHub | Version control and project documentation |

## Data warehouse

The `dw` schema follows a star schema at the grain of one machine observation.

**Fact table:** `fact_machine_observation`

| Dimension | Analytical role |
| :--- | :--- |
| `dim_product` | Product identity and type (L, M, H) |
| `dim_tool_wear_band` | Tool wear intervals |
| `dim_speed_band` | Rotational speed intervals |
| `dim_torque_band` | Torque intervals |
| `dim_temperature_gap_band` | Process-to-air temperature difference intervals |

## Machine learning

The binary classifier uses logistic regression with balanced class weights to address the imbalance between normal and failure observations. The pipeline applies one-hot encoding to product type and standard scaling to numerical measurements.

Inputs: product type, air temperature, process temperature, rotational speed, torque and tool wear. The target is `Machine failure`. Data is split into 80% training and 20% testing using stratification and a fixed random seed of 42.

### Evaluation

Results from the saved `reports/confusion_matrix.csv`:

| Actual condition | No alert | Alert |
| :--- | ---: | ---: |
| No failure | 1,593 | 339 |
| Failure | 12 | 56 |

| Metric | Value |
| :--- | ---: |
| Recall (failure class) | 82.35% |
| Precision (failure class) | 14.18% |
| Accuracy | 82.45% |

The model detects most failure cases in the test set but produces many false alerts. Accuracy alone is misleading for this imbalanced dataset. Future improvements could evaluate precision-recall curves, tune the decision threshold and compare alternative models against a baseline.

## Power BI dashboard

The dashboard provides three headline KPIs, a product type filter and four analytical views: failure rates by tool wear, temperature gap and product type, plus a rotational speed × torque risk matrix.

### Selected findings

- Tool wear of 200 minutes or more is associated with a 15.36% observed failure rate.
- Temperature differences below 9 K are associated with a 10.24% observed failure rate.
- Low rotational speed combined with torque of at least 50 Nm shows a 16.30% observed failure rate.

These are descriptive associations in the dataset, not proof of causation.

## Run locally

From the repository root, install the Python dependencies and launch the application:

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

The application displays failure-rate analysis, the saved evaluation matrix and a form for testing an individual prediction.

To regenerate the trained model and its evaluation report:

```powershell
python scripts/train_model.py
```

For the database and Power BI workflow:

1. Run `sql/01_create_database.sql` in PostgreSQL and connect to `factorypulse`.
2. Run `sql/02_machine_observations.sql`, then import `data/raw/ai4i2020.csv` into `public.machine_observations` (CSV header enabled; columns in source order).
3. Run SQL scripts `03` through `08` in numerical order.
4. Open `powerbi/FactoryPulse.pbix` in Power BI Desktop. Update the PostgreSQL connection settings and credentials for your local environment before refreshing the data.

## Repository structure

```text
factorypulse-ai/
├── app.py                 # Streamlit application
├── data/raw/              # Source dataset and attribution
├── docs/                  # Dashboard screenshot
├── models/                # Saved classifier
├── powerbi/               # Power BI report
├── reports/               # Model evaluation results
├── scripts/               # Analysis, preparation and training
├── sql/                   # PostgreSQL and warehouse scripts
├── requirements.txt       # Python dependencies
└── README.md
```

## Dataset and limitations

Source: [AI4I 2020 Predictive Maintenance Dataset — UCI Machine Learning Repository](https://doi.org/10.24432/C5HS5C), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The dataset is synthetic. This project is an educational prototype, not a validated production maintenance system or a forecast of when a machine will fail. Real-world deployment would require representative industrial data, operational validation and ongoing model monitoring.

---

**Portfolio version — Rayen Sleimi** | Business Intelligence & Data Analytics
