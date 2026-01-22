Sampling Assignment – Credit Card Fraud Detection

Objective

The objective of this assignment is to study the impact of different sampling techniques on machine learning models when dealing with a highly imbalanced dataset.

Dataset

The dataset used is **Creditcard_data.csv**, which contains credit card transaction data with a highly imbalanced target variable `Class`, where:

  `0` represents a normal transaction
  `1` represents a fraudulent transaction

Dataset source:
[https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv](https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv)

Tasks Performed

1. Loaded the imbalanced credit card dataset
2. Converted the dataset into a balanced dataset using sampling techniques
3. Created five different balanced samples
4. Applied five different sampling techniques on five different machine learning models
5. Compared the accuracy of each model–sampling combination

Sampling Techniques Used

 Sampling1: Random Over Sampling
 Sampling2: SMOTE
 Sampling3: Random Under Sampling
 Sampling4: SMOTEENN
 Sampling5: SMOTETomek

Machine Learning Models Used

  M1: Logistic Regression
  M2: Decision Tree Classifier
  M3: Random Forest Classifier
  M4: Support Vector Machine (SVM)
  M5: K-Nearest Neighbors (KNN)

Evaluation Metric
Accuracy

Results

The results are presented in a tabular format showing the accuracy (%) of each machine learning model with each sampling technique.

From the observations:

1.SMOTE-based techniques generally perform better for most models
2.Random Forest combined with SMOTE/SMOTEENN gives the highest accuracy
3.Random Under Sampling performs relatively poorly due to loss of information

Conclusion

This experiment demonstrates that sampling techniques play a crucial role in handling imbalanced datasets. The choice of sampling technique significantly affects model performance, and no single technique is universally optimal for all models.


