# Crypto Sentiment Analysis with Fear & Greed Index

This project analyzes cryptocurrency trading data in combination with
the Fear & Greed Index to classify market sentiment into categories such
as *Extreme Fear, Fear, Neutral, Greed, Extreme Greed*.

## 📊 Project Overview

-   Data sources:
    -   `fear_greed_index.csv` (Sentiment index values)
    -   `historical_data.csv` (Trading data with execution prices, token
        sizes, fees, etc.)
-   Merged both datasets to create enriched features.
-   Performed exploratory data analysis (EDA) with visualization of
    distributions, correlations, and outliers.
-   Built predictive models using **Random Forest** and **XGBoost** to
    classify sentiment.

## ⚙️ Key Features

-   Data preprocessing (duplicates removal, type conversions, outlier
    handling)
-   Exploratory Data Analysis (EDA):
    -   Boxplots, histograms, correlation heatmaps
    -   Sentiment category distribution
-   Feature engineering:
    -   Efficiency ratios, volatility measures, risk-reward,
        aggressiveness, smart money indicators
-   Machine learning models:
    -   Random Forest Classifier (baseline)
    -   XGBoost Classifier (advanced with hyperparameter tuning)
    -   Ensemble methods (VotingClassifier)
-   Handling class imbalance using **SMOTE**, **ADASYN**, and class
    weights.

## 📈 Results

-   Random Forest achieved \~91% CV accuracy (with leakage-prone
    features).
-   Honest models (without `value` or `timestamp` leakage) performed
    moderately but improved with advanced feature engineering.
-   Best tuned **XGBoost model** highlighted features such as:
    -   `total_usd`
    -   `total_pnl`
    -   `avg_fee`
    -   `fee_efficiency`
    -   `risk_reward`
    -   `smart_money`

## 🚀 Technologies Used

-   Python (Pandas, NumPy, Matplotlib, Seaborn)
-   Scikit-learn
-   XGBoost
-   Imbalanced-learn (SMOTE, ADASYN)
-   Google Colab

## 📂 File Structure

-   `fear_greed_index.csv` → Fear & Greed sentiment index data
-   `historical_data.csv` → Trading data with features
-   `currencycrypto.ipynb` → Main Jupyter Notebook for analysis
-   `currencycrypto.pdf` → Exported analysis report

## 📌 How to Run

1.  Clone the repository or download the files.

2.  Install dependencies:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn xgboost imbalanced-learn
    ```

3.  Open the notebook in Jupyter or Google Colab.

4.  Run the analysis step by step.

## 📜 License

This project is for educational and research purposes only.

------------------------------------------------------------------------

🔹 Author: Akash Verma
