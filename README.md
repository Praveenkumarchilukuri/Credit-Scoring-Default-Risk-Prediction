# Credit Scoring & Default Risk Prediction

## Overview
This project focuses on predicting credit default risk using machine learning techniques. It encompasses an end-to-end data science lifecycle, from initial data exploration (EDA) to the development of a credit scorecard and an interactive dashboard. 

## Project Structure
- **`german_credit_data.csv`**: The primary dataset used for the project.
- **`EDA.ipynb`**: Exploratory Data Analysis notebook containing initial insights, visualizations, and data understanding.
- **`feature_engineering.ipynb`**: Notebook detailing the creation, transformation, and selection of features to improve model performance.
- **`model_building.ipynb`**: Notebook focused on training and evaluating machine learning models to predict default risk.
- **`scorecard.ipynb`**: Notebook dedicated to developing a traditional credit scorecard based on the modeling results.
- **`score_output.csv`**: The output data containing generated credit scores.
- **`Credit_Risk_Dashboard.pbix`**: A Power BI dashboard for interactive visualization of credit risk metrics and scorecard results.
- **`requirements.txt`**: List of Python dependencies required to run the project.

## Requirements
To run the notebooks in this project, ensure you have the required dependencies installed. You can install them using pip:

```bash
pip install -r requirements.txt
```

Key dependencies include:
- Data Processing: `pandas`, `numpy`, `scipy`
- Machine Learning: `scikit-learn`, `xgboost`, `lightgbm`, `statsmodels`
- Visualization: `matplotlib`, `seaborn`, `plotly`
- Model Deployment/Saving: `joblib`, `flask`, `requests`

## Usage
1. Set up a Python environment and install the dependencies from `requirements.txt`.
2. Run the notebooks sequentially to understand the pipeline:
   - Start with `EDA.ipynb` to explore the raw data.
   - Proceed to `feature_engineering.ipynb` to see how features are transformed.
   - Follow with `model_building.ipynb` to train the predictive models.
   - Conclude with `scorecard.ipynb` to generate the credit scores.
3. Open `Credit_Risk_Dashboard.pbix` with Power BI Desktop to interact with the visualizations and generated outputs.

## Business Value
This project demonstrates how data-driven approaches can be utilized to:
- Assess the likelihood of a borrower defaulting on a loan.
- Build transparent credit scoring mechanisms (scorecards).
- Provide actionable insights for risk management and decision-making.
