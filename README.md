# AI-Powered Fraud Detection

A notebook-based machine learning project for classifying potentially fraudulent SWIFT transactions using spreadsheet datasets, feature engineering, and supervised learning.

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
