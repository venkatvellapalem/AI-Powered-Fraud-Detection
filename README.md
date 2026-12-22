<div align="center">

# AI-Powered Fraud Detection

A machine learning notebook that classifies potentially fraudulent SWIFT transactions.

[![License: MIT](https://img.shields.io/badge/license-MIT-2463EB?style=flat-square)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/venkatvellapalem/AI-Powered-Fraud-Detection?style=flat-square&color=2463EB)](https://github.com/venkatvellapalem/AI-Powered-Fraud-Detection/commits/main)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-C75B12?style=flat-square&logo=jupyter&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-C4640A?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-136F9E?style=flat-square) ![CatBoost](https://img.shields.io/badge/CatBoost-7A5C00?style=flat-square)

<a href="main.ipynb"><img src="https://img.shields.io/badge/Notebook-2463EB?style=for-the-badge" alt="Notebook" height="28"></a>
<a href="#reported-results"><img src="https://img.shields.io/badge/Results-14243D?style=for-the-badge" alt="Results" height="28"></a>
<a href="#local-setup"><img src="https://img.shields.io/badge/Setup-14243D?style=for-the-badge" alt="Setup" height="28"></a>

</div>

## Workflow

- Load and clean transaction data from Excel files.
- Prepare numerical and categorical features.
- Explore class imbalance and model performance.
- Compare classifiers and tune KNN and Random Forest parameters.
- Evaluate accuracy, ROC-AUC, and fraud-class F1 score.
- Export a selected model with Joblib.

## Local setup

Use Python 3 and a virtual environment.

```bash
git clone https://github.com/venkatvellapalem/AI-Powered-Fraud-Detection.git
cd AI-Powered-Fraud-Detection
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell.

```bash
python -m pip install -r requirements.txt
python -m pip install notebook openpyxl imbalanced-learn
jupyter notebook main.ipynb
```

The additional packages support the notebook interface, Excel input, and SMOTE. Run notebook cells in order and review dataset paths before training.

## Project structure

| Path | Purpose |
| --- | --- |
| `main.ipynb` | Analysis, training, and evaluation |
| `requirements.txt` | Core Python dependencies |
| `data/BankA_SWIFT_Training_Dataset_Full.xlsx` | Training dataset |
| `data/BankA_SWIFT_Test_Dataset.xlsx` | Test dataset |

## Reported results

The original project write-up reports the following approximate results for tuned KNN:

| Metric | Reported value |
| --- | --- |
| Accuracy | 81% |
| ROC-AUC | 0.75 |
| Fraud-class F1 score | 0.67 |

These are recorded project results, not a new benchmark run. Scores depend on preprocessing, data splits, and evaluation settings. The notebook is an educational experiment and has not established suitability for production financial decisions.

## Authors

[Venkat Vellapalem](https://github.com/venkatvellapalem) and [Are Imanth](https://github.com/AreImanth).

## License

[MIT](LICENSE).
