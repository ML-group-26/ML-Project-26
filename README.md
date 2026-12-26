# Hotel Booking Demand Prediction — ML Group 26

This repository contains the coursework project for **Machine Learning** , focusing on predicting hotel booking cancellations (`IsCanceled` — Classification) and Average Daily Rate (`ADR` — Regression) using the `H1.csv` and `H2.csv` datasets.

## Team Members
| Role | Name | University ID | Assigned Models & Files |
| :--- | :--- | :--- | :--- |
| **Person 1** | Naba Raad Raadi Mashaqbeh (`NAB'A RA'AD RADI AL MASHAQBH`) | `186491` | **KNN & SVM/SVR** (`part_knn_svm.ipynb`) — Scaling, 10k subset, Leakage check, Phase 1 Revision Log |
| **Person 2** | Hala Mahmoud Falah Bataineh | `180783` | **Linear & Regularized** (`part_linear.ipynb`) — Feature sets, Collinearity, Combined Leaderboard |
| **Person 3** | Rawa'a Feras Abedalaziz Almomani (`RAWA'A FERAS ABEDALAZIZ ALMOMANI`) | `192728` | **Trees & Ensembles** (`part_trees_ensembles.ipynb`) — Encoding, Scaled vs. Unscaled, Extra Trees Independent Learning (`F34`) |

## Key Results Summary
- **Classification (`IsCanceled` — Macro-F1):** Best model is `Random Forest (balanced)` achieving **0.8416**, followed by `Extra Trees (balanced)` at **0.8361**.
- **Regression (`ADR` — MAE in EUR):** Best model is `Random Forest` with **10.2096 EUR**, followed by `Bagging` at **10.4841 EUR**.

## Repository Structure
- `part_knn_svm.ipynb` — Person 1 notebook (KNN, SVC, LinearSVC, SVR, LinearSVR).
- `part_linear.ipynb` — Person 2 notebook (LogisticRegression, Ridge, Lasso, ElasticNet, OLS, Dummies).
- `part_trees_ensembles.ipynb` — Person 3 notebook (DecisionTree, RandomForest, Bagging, AdaBoost, GradientBoosting).
- `leaderboard.ipynb` — Combined comparison notebook uniting results from all three team members.
- `figures/` — Consolidated folder containing all charts and plots (`fig_leaderboard`, `fig_train_vs_validation`, etc.).
- `person2_results/` & `person3_results/` — Summary CSVs and fold-level outputs.
- `team26_report.pdf` — Final project report with team roles, methodology, and findings.
