# Indonesia Financial Time Series Analysis and Prediction (IHSG)

This project performs time series and regression analysis on Indonesian financial market data to model and predict the **Jakarta Composite Index (IHSG)** using daily multi-asset macroeconomic and financial indicators.

---

## 📂 Repository Structure

* `Indonesia_Financial_Time_Series_Analysis_and...ipynb` — Main Jupyter Notebook containing data cleaning, exploratory analysis, regression modeling, and actual-vs-predicted visualization.
* `Daily Multi-Asset Macroeconomic and Financi...csv` — Multi-asset daily macroeconomic and financial market dataset used for modeling.
* `README.md` — Project documentation.

---

## 📊 About the Dataset

The dataset contains daily financial and macroeconomic indicators across multiple asset classes:

* **Processed Sample Size:** `4,276` daily observations across `9` features (after dropping missing values).
* **Target Variable:** **IHSG** (Indeks Harga Saham Gabungan / Jakarta Composite Index), ranging roughly from `~2,500` to `>9,000` across the observed timeline.
* **Predictor Features:** Multi-asset macroeconomic and financial indicators (such as exchange rates, commodities, global indices, and interest/bond metrics).

---

## ⚙️ Workflow Pipeline

1. **Data Cleaning & Preprocessing**
   * Handling missing values across daily multi-asset records (`4,276` clean rows retained across `9` columns).
   * Structuring time series features and preparing predictors for IHSG estimation.
2. **Regression Modeling**
   * Training a **Linear Regression** model to estimate IHSG levels based on multi-asset macroeconomic variables.
3. **Model Evaluation & Visualization**
   * Evaluating goodness-of-fit using the Coefficient of Determination ($R^2$).
   * Visualizing **Actual vs. Predicted IHSG** values against the ideal diagonal fit line.

---

## 📈 Model Performance Summary

| Model | Dataset Shape (Clean) | Evaluation Metric | Score |
| :--- | :---: | :---: | :---: |
| **Linear Regression** | `(4276, 9)` | **$R^2$ Score** | **0.8984** |

### Key Observations

* **Strong Linear Explanatory Power ($R^2 = 0.8984$):**
  The Linear Regression model explains **89.84%** of the variance in IHSG movements using the selected multi-asset macroeconomic and financial features.
* **Actual vs. Predicted Alignment:**
  Predicted IHSG values closely track actual index levels along the diagonal reference line across mid-range index values (`4,000`–`7,500`), with slight dispersion at extreme lows (`<3,500`) and highs (`>8,500`).

---

## ⚠️ Disclaimer

This project is created for educational, research, and portfolio purposes only. It does not constitute financial or investment advice.

---

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone https://github.com/ahmadsahalscholar-hub/Indonesia-Financial-Time-Series-Analysis-and-Pr...
   ```
   *(Replace with the full repository URL if truncated)*
2. Install the required Python libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. Open and run all cells in the Jupyter Notebook using Jupyter Notebook or Google Colab.
