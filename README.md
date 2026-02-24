# Data Generation using Modelling & Simulation for Machine Learning  
## Multi-Criteria Model Selection using TOPSIS

## Abstract

This project focuses on generating synthetic data using a physics-based simulation of a **Damped Inverted Pendulum** and applying multiple machine learning models to predict system stability. Instead of selecting the best model using a single performance metric, a Multi-Criteria Decision Making (MCDM) technique — **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** — is used to rank the models scientifically.

The project integrates:

- Physics-based simulation  
- Synthetic data generation  
- Machine learning regression models  
- Multi-criteria decision analysis  

---

## 1. Problem Statement

Collecting real-world experimental data for dynamic systems is often expensive, time-consuming, or impractical. Simulation-based modelling allows generation of large-scale synthetic datasets under controlled and reproducible conditions.

However, selecting the best machine learning model based on a single metric (such as R²) may lead to biased or incomplete conclusions.

This project aims to:

1. Generate **1000 simulation samples** using a physical system model.  
2. Train multiple ML regression models.  
3. Evaluate them using multiple performance metrics.  
4. Apply **TOPSIS** to rank and select the best model.  

---

## 2. Simulation Tool

**Tool used:** SciPy’s ODE solver (`solve_ivp`)  
**System simulated:** Damped Inverted Pendulum

### Why Inverted Pendulum?

- Classic non-linear dynamic system  
- Widely used in control and robotics research  
- Sensitive to initial conditions and parameters  
- Suitable for stability analysis  
- Generates continuous numerical outputs ideal for regression  

Simulation stops when the pendulum falls beyond a failure angle or a maximum time is reached.

---

## 3. Methodology

### Step 1 — Simulation Data Generation

System parameters:

| Parameter      | Description                         |
|----------------|-------------------------------------|
| `m`            | Mass of pendulum (kg)               |
| `L`            | Length of pendulum (m)              |
| `b`            | Damping coefficient                 |
| `theta0`       | Initial angle (rad)                 |
| `theta_dot0`   | Initial angular velocity (rad/s)    |
| `torque_mag`   | External torque magnitude (N·m)     |

### Parameter Ranges

- `m`: 0.5 – 2.0  
- `L`: 0.2 – 1.5  
- `b`: 0.01 – 1.0  
- `theta0`: -0.2 – 0.2 rad  
- `theta_dot0`: -1 – 1 rad/s  
- `torque_mag`: 0 – 5 N·m  

For each simulation:
1. Random parameters sampled in bounds.  
2. ODE solved using `solve_ivp`.  
3. Stop when |angle| ≥ 90° (failure) or `sim_time` reached.  
4. Record `survive_time`.  

**Number of simulations:** 1000

### Dataset structure

| m | L | b | theta0 | theta_dot0 | torque_mag | survive_time |
|---|---|---|--------|------------|------------|--------------|

**Target:** `survive_time`

---

## 4. Machine Learning Models

Trained models:

1. Linear Regression  
2. Ridge Regression  
3. Lasso Regression  
4. Decision Tree  
5. Random Forest  
6. Gradient Boosting  
7. XGBoost  
8. K-Nearest Neighbors (KNN)  

**Train/Test split:** 80% train / 20% test

---

## 5. Evaluation Metrics

Each model evaluated on:

| Metric         | Type   | Description                    |
|----------------|--------|--------------------------------|
| MSE            | Cost   | Mean Squared Error             |
| MAE            | Cost   | Mean Absolute Error            |
| RMSE           | Cost   | Root Mean Squared Error        |
| R²             | Benefit| Coefficient of Determination   |
| Training Time  | Cost   | Computational efficiency       |

Multiple metrics avoid bias from any single metric and capture both accuracy and computational cost.

---

## 6. TOPSIS for Model Ranking

TOPSIS ranks models by proximity to the ideal best and distance from the ideal worst across all criteria.

### TOPSIS procedure

1. Normalize the decision matrix  
2. Apply weights to normalized values  
3. Identify ideal best and ideal worst vectors  
4. Compute Euclidean distances to ideal best/worst  
5. Compute closeness coefficient (higher is better)  
6. Rank models by closeness coefficient

### Criteria weights

| Metric         | Weight | Impact   |
|----------------|--------|----------|
| MSE            | 0.20   | Minimize |
| MAE            | 0.15   | Minimize |
| RMSE           | 0.20   | Minimize |
| R²             | 0.35   | Maximize |
| Training Time  | 0.10   | Minimize |

R² is prioritized because predictive accuracy is the primary objective.

---

## 7. Results (example)

> Note: below is an example-format result table — actual numbers will depend on a particular run.

### Model evaluation (example)

| Model             | MSE      | MAE     | RMSE    | R²      | Train Time (s) |
|-------------------|----------|---------|---------|---------|----------------|
| Linear Regression | 100.78   | 7.50    | 10.04   | -0.03   | 0.0259         |
| Ridge             | 100.77   | 7.50    | 10.04   | -0.03   | 0.0062         |
| Lasso             | 98.19    | 7.43    | 9.91    | -0.01   | 0.0019         |
| Decision Tree     | 120.16   | 6.21    | 10.96   | -0.24   | 0.0084         |
| Random Forest     | 70.95    | 5.21    | 8.42    | 0.2679  | 0.4901         |
| Gradient Boosting | 76.68    | 5.71    | 8.76    | 0.2087  | 0.2327         |
| XGBoost           | 85.34    | 5.92    | 9.24    | 0.1194  | 0.1834         |
| KNN               | 91.18    | 6.73    | 9.55    | 0.0591  | 0.0032         |

### TOPSIS ranking (example)

| Rank | Model            | TOPSIS Score |
|------|------------------|--------------|
| 1    | Gradient Boosting| 0.853068     |
| 2    | Random Forest    | 0.826663     |
| 3    | XGBoost          | 0.703798     |
| 4    | KNN              | 0.602480     |
| 5    | Lasso            | 0.470304     |
| 6    | Ridge            | 0.422884     |
| 7    | Linear Regression| 0.420562     |
| 8    | Decision Tree    | 0.172641     |

**Best model (example):** Gradient Boosting (highest TOPSIS score)

---

## 8. Discussion

- Ensemble tree models capture non-linear dynamics and typically outperform linear models on this dataset.  
- Linear models can show low or negative R² due to the system's non-linearity.  
- TOPSIS balances accuracy metrics and computational cost, preventing selection of an accurate but inefficient model.  
- Training time influences ranking, so models with similar accuracy but lower training cost rank higher.

---

## 9. Conclusion

This project demonstrates:

- Synthetic data generation via physics-based simulation  
- Training multiple ML models for regression on a dynamic system  
- Multi-criteria evaluation using TOPSIS for balanced model selection  

The TOPSIS-selected model offers a trade-off between predictive performance and computational efficiency.

---
