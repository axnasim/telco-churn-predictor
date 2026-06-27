# Telco Churn Predictor

A machine learning application that predicts customer churn for telecommunications companies. Built with Python and Streamlit, it enables business teams to identify at-risk customers and take proactive retention actions.

## Overview

Customer churn — when subscribers cancel their service — is one of the costliest problems in the telecom industry. This project trains a classification model on customer demographic, account, and usage data to predict which customers are likely to churn, with an interactive dashboard to explore predictions and feature importance.

## Features

- End-to-end ML pipeline: data preprocessing, feature engineering, model training, and evaluation
- Interactive Streamlit dashboard for exploring predictions and model insights
- Feature importance visualization to understand key churn drivers
- Batch and single-customer prediction modes

## Tech Stack

- **Language:** Python 3.10+
- **ML:** scikit-learn, pandas, numpy
- **Dashboard:** Streamlit
- **Visualization:** matplotlib, seaborn

## Project Structure

```
telco-churn-predictor/
├── data/                  # Raw and processed datasets
├── notebooks/             # Exploratory data analysis
├── src/
│   ├── preprocess.py      # Data cleaning and feature engineering
│   ├── train.py           # Model training and evaluation
│   └── predict.py         # Inference utilities
├── app.py                 # Streamlit dashboard
├── requirements.txt       # Python dependencies
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or higher
- pip or a virtual environment manager (venv, conda)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/axnasim/telco-churn-predictor.git
   cd telco-churn-predictor
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Running the App

```bash
streamlit run app.py
```

Open [http://localhost:8501](http://localhost:8501) in your browser.

### Training the Model

```bash
python src/train.py --data data/telco_churn.csv
```

## Dataset

The project uses the [IBM Telco Customer Churn dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn), which includes:

- **Demographics:** gender, senior citizen status, partner, dependents
- **Account info:** tenure, contract type, payment method, monthly and total charges
- **Services:** phone, internet, streaming, security, and support subscriptions
- **Target:** `Churn` (Yes/No)

Place the dataset at `data/telco_churn.csv` before training.

## Model Performance

| Metric    | Score  |
|-----------|--------|
| Accuracy  | —      |
| Precision | —      |
| Recall    | —      |
| F1 Score  | —      |
| ROC-AUC   | —      |

*Populate after training.*

## License

MIT — see [LICENSE](LICENSE) for details.
