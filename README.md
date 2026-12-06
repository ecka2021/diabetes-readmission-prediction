# Predicting 30-Day Hospital Readmission in Diabetic Patients Using Machine Learning

## Project Overview

This project investigates whether machine learning can predict hospital readmission within 30 days among patients with diabetes. It also examines which patient characteristics, previous hospital visits, and treatment-related factors contribute most to readmission risk.

The project was completed as part of CS 746 – Perspectives of Data Science at Wichita State University.

## Dataset

The dataset used is the Diabetes 130-US Hospitals for Years 1999–2008 dataset from the UCI Machine Learning Repository.

- Original encounters: 101,766
- Encounters after cleaning: 99,340
- Unique patients: 69,987
- 30-day readmission rate: 11.39%

Dataset source: https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008

## Methodology

The project follows the complete data science workflow, including exploratory data analysis, data cleaning, feature engineering, preprocessing, model training, hyperparameter optimization, and evaluation.

Patient-level separation was used to prevent the same patient from appearing in both training and test datasets. Five-fold stratified group cross-validation was used for model evaluation and hyperparameter selection.

The following classifiers were implemented:

- Dummy Classifier
- Logistic Regression
- Decision Tree
- Random Forest

## Project Structure

```text
Readmission-Project/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_overview.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_baseline_model.ipynb
│   ├── 04_model_comparison.ipynb
│   ├── 05_model_optimization.ipynb
│   └── 06_model_evaluation.ipynb
├── models/
├── results/
├── requirements.txt
├── .gitignore
└── README.md
```

## Experimental Results

Final performance on the held-out test dataset:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Average Precision |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8876 | 0.6438 | 0.0209 | 0.0406 | 0.6684 | 0.2230 |
| Optimized Decision Tree | 0.8868 | 0.5714 | 0.0089 | 0.0176 | 0.6545 | 0.2060 |
| Optimized Random Forest | 0.8865 | 0.0000 | 0.0000 | 0.0000 | 0.6710 | 0.2228 |

## Key Findings

- Random Forest achieved the highest validation and test ROC-AUC.
- Logistic Regression performed comparably and achieved slightly higher test average precision.
- Hyperparameter optimization improved the ranking performance of both tree-based models.
- Previous inpatient visits emerged as the strongest numerical predictor in both Logistic Regression and Random Forest.
- Discharge destination, previous emergency visits, medication count, and length of hospital stay were also important predictors.
- All models struggled to identify readmissions at the default classification threshold.

## Installation and Reproducibility

Create a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Download the original dataset and its accompanying ID mapping file from the UCI Machine Learning Repository. Place the required CSV files in `data/raw/`.

Run the six notebooks in numerical order, starting with `01_data_overview.ipynb`.

The notebooks generate the processed datasets, fitted models, evaluation metrics, and visualizations.

## Limitations and Future Work

The dataset is imbalanced, and all models demonstrated low recall at the default classification threshold. The historical nature of the dataset may also limit its applicability to current healthcare settings.

Exploratory analysis was conducted before train-test separation, which may have indirectly influenced feature selection.

Future work could investigate classification threshold optimization, class weighting, probability calibration, and external validation.

The models are intended for academic research and are not suitable for clinical deployment without further development and validation.

## AI Tool Disclosure

I used OpenAI's ChatGPT to assist with workflow planning, Python code development, debugging, understanding machine learning concepts, interpreting experimental results, and drafting and organizing this report.

I executed the code in Jupyter Notebook, reviewed the experimental outputs, made data preparation and implementation decisions, and provided the official dataset category mappings. All experimental results presented in this report were obtained from the actual execution of the project notebooks.
## Author

Eusila Chebitok Kitur

Wichita State University

CS 746 – Perspectives of Data Science
