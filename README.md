# Breast-Cancer-Model-Evaluation

## Classification Models used:
### 1. Logistic Regression

**How it works:** Predicts binary outcomes using a sigmoid function on a linear combination of features.

**Suitability:** Good for this numerical, binary classification dataset; serves as a clear, interpretable baseline.

### 2. Decision Tree Classifier

**How it works:** Builds a tree of decision rules to classify data, splitting based on feature importance.

**Suitability:** Captures non-linear patterns and is easy to interpret, offering insights into decision factors for breast cancer features.

### 3. Random Forest Classifier

**How it works:** An ensemble of many decision trees, averaging their predictions to improve accuracy and reduce overfitting.

**Suitability:** Provides robustness and higher accuracy than single trees, ideal for datasets with complex relationships like medical data.

### 4. Support Vector Machine (SVM)

**How it works:** Finds an optimal hyperplane to separate classes with the largest possible margin, even in high dimensions.

**Suitability:** Known for strong generalization, SVMs can find clear boundaries between cancerous and non-cancerous cells in this dataset.

### 5. k-Nearest Neighbors (k-NN)

**How it works:** Classifies a data point based on the majority class of its 'k' closest data points in the feature space.

**Suitability:** Simple to implement; effective if similar tumor characteristics cluster together, requiring careful selection of 'k' and the distance metric.

## Steps performed on Dataset:
1. Data Preprocessing - handling miissing values and duplicates
2. Feature Scaling - using StandardScaler
3. Cross Validation
4. Hyperparameter Tuning
5. Model Evaluation - based on performance scores
6. Finding Best/Worst model for Breast Cancer Dataset

## Best Model

Model            KNN

Accuracy    0.982456

F1 Score    0.986301

ROC AUC     0.983466

## Worst Model

Model       Decision Tree

Accuracy         0.912281

F1 Score         0.928571

ROC AUC          0.909226
