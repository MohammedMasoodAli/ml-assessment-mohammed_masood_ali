# Part B: Business Case Analysis

---

## B1. Problem Formulation

### (a) Machine Learning Problem Definition

The objective is to predict the number of items sold for each store under different promotional strategies.

* **Target Variable:** `items_sold`
* **Input Features:** store attributes (store size, location type), promotion type, competition density, time-based features (month, day of week), and event indicators (weekend, festival)
* **Type of Problem:** Supervised Regression

This is a regression problem because the target variable is continuous (number of items sold), and we aim to estimate its value based on input features.

---

### (b) Why “items sold” is better than revenue

Using items sold as the target variable is more reliable than revenue because revenue can be affected by price variations, discounts, and promotional pricing strategies.

Items sold directly reflects customer demand and promotion effectiveness, making it a more stable and unbiased metric.

This illustrates a broader principle in machine learning:
**The target variable should directly represent the objective and should not be influenced by external or confounding factors.**

---

### (c) Alternative Modeling Strategy

Using a single global model for all 50 stores may not capture differences in customer behavior across locations.

A better approach would be:

* Segment stores based on location or performance
* Train separate models for each segment OR
* Use a hierarchical (multi-level) model

This allows the model to capture store-specific patterns and improves prediction accuracy.

---

## B2. Data and EDA Strategy

### (a) Data Joining Strategy

The data comes from four tables: transactions, store attributes, promotion details, and calendar data.

* Join on `store_id` for store attributes
* Join on `promotion_type` for promotion details
* Join on `transaction_date` for calendar features

The final dataset should have:

* **One row per store per day (or per transaction period)**

Before modeling:

* Aggregate transactions to store-level metrics (e.g., total items sold per day)
* Merge all contextual features

---

### (b) EDA Approach

1. **Sales Distribution Plot**

   * Understand distribution of `items_sold`
   * Identify skewness and outliers

2. **Promotion vs Sales Analysis**

   * Compare average sales across different promotion types
   * Helps identify high-performing promotions

3. **Time Series Trend**

   * Analyze sales over time (monthly trends)
   * Detect seasonality and trends

4. **Correlation Analysis**

   * Identify relationships between features and target
   * Helps in feature selection

These analyses guide feature engineering and model choice.

---

### (c) Handling Imbalance

If 80% of transactions occur without promotion, the dataset is imbalanced.

This may cause the model to:

* Bias towards “no promotion” cases
* Underestimate the impact of promotions

To address this:

* Use resampling techniques (oversampling/undersampling)
* Add class weights or importance
* Ensure proper evaluation metrics

---

## B3. Model Evaluation and Deployment

### (a) Train-Test Strategy and Metrics

A time-based split should be used:

* Train on past data
* Test on future data

A random split is inappropriate because it mixes past and future, leading to data leakage.

Evaluation metrics:

* **RMSE:** Measures prediction error magnitude
* **MAE:** Measures average absolute error

These metrics help assess how accurate predictions are in real-world scenarios.

---

### (b) Model Explainability

Feature importance can be used to understand why different promotions are recommended.

For example:

* In December, festival-related features may dominate
* In March, regular shopping behavior may dominate

This explains why the same store receives different promotion recommendations across months.

---

### (c) Deployment Strategy

1. **Model Saving**

   * Save trained model using joblib or pickle

2. **Monthly Data Pipeline**

   * Collect new data
   * Apply same preprocessing steps

3. **Prediction**

   * Generate predictions for each store at the start of the month

4. **Monitoring**

   * Track RMSE/MAE over time
   * Detect performance degradation

5. **Retraining**

   * Retrain model periodically (e.g., monthly or quarterly)

This ensures the model remains accurate and relevant over time.
