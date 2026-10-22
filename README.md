# DATA 201 Project 1: Breast Cancer Classification

**Student:** Bemnet Chernet

## Project Overview
This project uses the Wisconsin Diagnostic Breast Cancer (WDBC) dataset to predict whether a breast mass is benign or malignant. Malignant is treated as the positive class.

## Dataset
The dataset contains 569 observations and 30 numeric predictors based on measurements from digitized images of fine-needle aspirates of breast masses. There are 357 benign cases and 212 malignant cases, and the dataset has no missing attribute values.

## Models Compared
I compared the four classification methods required for the project:
- Logistic Regression
- Linear Discriminant Analysis (LDA)
- Quadratic Discriminant Analysis (QDA)
- K-Nearest Neighbors (KNN)

For KNN, K was selected with 5-fold stratified cross-validation on the training data. The models were evaluated using accuracy, precision, recall/sensitivity, specificity, F1 score, confusion matrices, and ROC-AUC.

## Main Finding
Logistic Regression was selected as the final model. On the test set, it achieved about 96.5% accuracy, 92.9% recall/sensitivity, 98.6% specificity, and a ROC-AUC of about 0.996. It had 3 false negatives, fewer than the other three models in this test split. Recall is especially important in this problem because a false negative means predicting a malignant mass as benign.

## Repository Files
- `Bemnet_Chernet_DATA201_Project1.ipynb` — completed Google Colab notebook with code, outputs, visualizations, and written analysis
- `breast_cancer.csv` — dataset used for the project
- `README.md` — project summary

## Running the Notebook in Google Colab
Upload `Bemnet_Chernet_DATA201_Project1.ipynb` and `breast_cancer.csv` to the same Colab session. Then run the notebook cells from top to bottom.
