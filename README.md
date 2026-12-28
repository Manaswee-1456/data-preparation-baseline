# Data Preparation and Baseline

## Introduction
This project is based on data preparation and machine learning. I have used the Iris Flower Dataset to build a simple baseline model.

## Task 01: Data preparation and baseline

## Objective
- To load a public dataset.
- To split the dataset into training and testing data.
- To train a simple machine learning model.
- To calculate the accuracy of the model.

## Dataset
I have used the Iris Flower Dataset, which contains 150 records and 4 features.

## Tools Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn

## Model Used
Dummy Classifier using Most Frequent Strategy.

## Result
The baseline model achieved an accuracy of approximately 33.33%.

## Conclusion
The dataset was successfully loaded and split into training and testing data. A baseline model was trained and its accuracy was calculated successfully.

---

## Task 02: Train and Compare Models

### Objective
To train and compare three different machine learning algorithms on the same dataset.

### Dataset
Iris Flower Dataset containing 150 records and 4 input features.

### Algorithms Used
1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Decision Tree Classifier

### Data Splitting
The dataset was divided into 80% training data and 20% testing data. The same split was used for all three models to ensure a fair comparison.

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

### Result
All three machine learning models were trained and evaluated. Their performance was compared using a comparison table to identify the best-performing model.

---

## Task 03: Features and Tuning

### Objective
To improve machine learning model performance through feature engineering and hyperparameter tuning.

### Dataset
Iris Flower Dataset.

### Feature Engineering
Two new features were created:
1. Petal Area = Petal Length × Petal Width
2. Sepal Area = Sepal Length × Sepal Width

### Model Used
Support Vector Machine (SVM).

### Cross-Validation
5-Fold Stratified Cross-Validation was used to evaluate model performance.

### Hyperparameter Tuning
GridSearchCV was used to find the best hyperparameter settings for the SVM model.

### Evaluation Metric
F1 Score (Macro Average).

### Result
The model was evaluated before and after hyperparameter tuning. The F1 scores were compared to measure the effect of feature engineering and tuning.

### Conclusion
Feature engineering and hyperparameter tuning helped evaluate the model's performance and identify suitable model settings.

---

## Task 4: Capstone – End-to-End Machine Learning Model

### Understanding
In this task, we built a complete machine learning pipeline using the Iris Flower Dataset. The pipeline takes the dataset as input, prepares the data, trains a Random Forest Classifier and predicts the flower species. We also performed error analysis to identify incorrect predictions and understand the model's limitations.

### Final Result
The end-to-end machine learning pipeline was successfully developed. It predicted Iris flower species and evaluated the model using accuracy, precision, recall, F1-score and a confusion matrix.

### Conclusion
This task helped us understand how to build a complete machine learning project from raw data to final prediction. We also learned how to analyse model errors and identify its assumptions and limitations.

---
