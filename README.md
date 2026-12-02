# ✈️ Flight Delay Prediction Using Machine Learning
Dashboard Link : https://sprightly-cendol-12f057.netlify.app/

Google colab Link : https://colab.research.google.com/drive/1W_VmdBFwIUUmPnizP1J-LCZx8VgUv3DM?usp=sharing
## 📌 Project Overview

Flight delays are a major challenge in the aviation industry. They can affect passengers, airlines, airport operations and overall travel planning.

This project focuses on applying Machine Learning techniques to historical flight data to predict flight delays and estimate arrival delay duration.

Two approaches are implemented:

1. **Flight Delay Classification:** Predicts whether a flight will be delayed or not.
2. **Flight Delay Regression:** Predicts the expected arrival delay in minutes.

The project uses Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

---

## 🎯 Project Objectives

- Analyze historical flight data to identify delay patterns.
- Clean and preprocess the dataset.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns across airlines, airports and departure times.
- Develop classification models to predict flight delays.
- Develop regression models to estimate arrival delay minutes.
- Compare multiple machine learning algorithms.
- Evaluate model performance using appropriate metrics.

---

## 🗂️ Dataset Description

The project uses a flight delay dataset containing historical flight information.

The original dataset contained approximately 8,000 records. A cleaned sample of 2,000 records was prepared for the project.

### Dataset Features

| Feature | Description |
|---|---|
| Flight_Date | Date of the flight |
| Airline | Airline operating the flight |
| Flight_Number | Unique flight identifier |
| Origin_Airport | Departure airport code |
| Destination_Airport | Arrival airport code |
| Scheduled_Departure_Hour | Scheduled departure hour |
| Distance_Miles | Flight distance in miles |
| Arrival_Delay_Minutes | Actual arrival delay in minutes |
| Flight_Delayed | Classification target (Yes/No) |

### Target Variables

**Classification Target:**

`Flight_Delayed`

- Yes: Arrival delay of 15 minutes or more.
- No: Arrival delay of less than 15 minutes.

**Regression Target:**

`Arrival_Delay_Minutes`

Predicts the expected arrival delay in minutes.

---

## 🧹 Data Cleaning and Preprocessing

The following data preparation steps were performed:

1. Checked missing and null values.
2. Removed cancelled flights.
3. Removed records with missing arrival delay values.
4. Prepared a cleaned sample of 2,000 records.
5. Converted flight dates into datetime format.
6. Extracted additional date features:
   - Month
   - Day
   - Day of Week
7. Encoded categorical variables using One-Hot Encoding.
8. Scaled numerical features using StandardScaler.
9. Divided the dataset into 80% training data and 20% testing data using chronological ordering.

**Note:** Arrival_Delay_Minutes was excluded from the classification input features to prevent target leakage.

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand flight delay patterns.

The visualizations included:

- Flight delay distribution.
- Arrival delay distribution.
- Flight delays by airline.
- Flight delays by scheduled departure hour.
- Distance versus arrival delay.
- Monthly flight delay analysis.

These visualizations helped identify patterns and understand the distribution of flight delays.

---

## 🤖 Machine Learning Models

Two machine learning approaches were implemented.

### 1. Classification Models

The classification models predict whether a flight will be delayed.

Algorithms used:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier

### Classification Evaluation Metrics

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall prediction correctness |
| Precision | Measures correctness of predicted delays |
| Recall | Measures how many actual delays were identified |
| F1-Score | Balances precision and recall |
| ROC-AUC | Measures the model's ability to distinguish classes |

### 2. Regression Models

The regression models predict the expected arrival delay in minutes.

Algorithms used:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- Gradient Boosting Regressor

### Regression Evaluation Metrics

| Metric | Purpose |
|---|---|
| MAE | Mean Absolute Error |
| MSE | Mean Squared Error |
| RMSE | Root Mean Squared Error |
| R² Score | Measures the proportion of variance explained by the model |

---

## 📈 Model Evaluation and Visualization

The trained models were evaluated using held-out test data.

The project includes:

- Classification model comparison.
- Regression model comparison.
- Accuracy comparison graph.
- F1-score comparison graph.
- RMSE comparison graph.
- R² score comparison graph.
- Confusion matrix.
- Actual versus predicted arrival delay visualization.

The best-performing model should be identified using the evaluation results generated in the notebook.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning algorithms and evaluation |
| XGBoost | Classification algorithm |
| GitHub | Project hosting and version control |

---

## 📁 Project Structure

```text
Flight-Delay-Prediction/
│
├── README.md
│
├── dataset/
│   └── flight_delay_clean_2000.csv
│
├── notebook/
│   └── Flight_Delay_Prediction.ipynb
│
├── results/
│   ├── classification_results.csv
│   ├── regression_results.csv
│   └── visualizations/
│
└── report/
    └── Flight_Delay_Prediction_Report.pdf
```

---

## ⚖️ Ethical Considerations

- **Data Bias:** The dataset represents selected airlines and airports, so predictions may not generalize to all aviation operations.
- **Privacy:** Flight datasets should not contain personally identifiable passenger information.
- **Fairness:** Model performance should be compared across different airlines and airports.
- **Responsible Predictions:** Predictions are estimates and should not be treated as guaranteed flight outcomes.

---

## ⚠️ Project Limitations

- The dataset contains a limited number of flight records.
- Weather information such as rainfall, wind speed, visibility and temperature is not included.
- The dataset represents selected US airports and airlines.
- Unexpected events may affect flight delays and cannot be captured using the current features.
- Model performance may differ on new or unseen flight data.

---

## 🚀 Future Enhancements

- Integrate weather-related information.
- Use larger and more recent flight datasets.
- Include real-time flight information.
- Explore additional machine learning algorithms.
- Improve model performance through systematic hyperparameter tuning.
- Test model generalization across different airports and airlines.

---

## 🏁 Conclusion

This project demonstrates how Machine Learning can be applied to aviation data to analyze and predict flight delays.

By implementing both classification and regression approaches, the project predicts whether a flight may be delayed and estimates the expected arrival delay in minutes.

The comparison of multiple algorithms using different evaluation metrics provides insights into their performance and suitability for flight delay prediction.

---

## 👨‍💻 Project Information

**Project Title:** Flight Delay Prediction Using Machine Learning

**Course:** CSD 302 – Machine Learning

**Development Platform:** Google Colab

**Programming Language:** Python

**Project Type:** Machine Learning – Classification and Regression

**Repository:** Flight Delay Prediction Using Machine Learning
