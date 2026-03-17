# Binary Classification Lab

## Objective
The aim of this project is to perform a binary classification task using a suitable machine learning algorithm. The workflow includes EDA, model building, decision boundary visualization, and performance evaluation.

## Dataset
- Feature1 (Numerical)  
- Feature2 (Numerical)  
- Target (Yes / No)

Initial size: 1020 rows  
After preprocessing: 999 rows  
- Removed 20 rows with missing target values  
- Removed 1 extreme outlier (Feature1 = 10000)

## Exploratory Data Analysis (EDA)
- Checked data types and summary statistics  
- Handled missing values by dropping rows  
- Removed outlier using IQR method  
- Class distribution:
  - No: 784  
  - Yes: 215  
  - Imbalance ratio ≈ 3.65 : 1  

### Visualizations
- Bar plot (class distribution)  
- Histograms with KDE  
- Boxplots by class  
- Scatter plot (Feature1 vs Feature2)  
- Correlation heatmap  

### Correlation with Target
- Feature1: -0.044  
- Feature2: -0.008  

Both features show very weak correlation with the target.

## Model
Algorithm: Logistic Regression  

### Preprocessing
- Stratified 80/20 train-test split  
- StandardScaler applied  
- Class imbalance handled using `class_weight='balanced'`  

## Cross Validation (5-Fold)
- Accuracy: 0.5215 ± 0.0325  
- ROC-AUC: 0.5279 ± 0.0267  

Performance is close to random, indicating weak feature relevance.

## Decision Boundary
- Plotted in feature space  
- Shows probability P(Yes)  
- Linear boundary at threshold = 0.5  
- Poor class separation observed  

## Test Results
- Accuracy: 55.50%  
- Precision (Yes): 0.2745  
- Recall (Yes): 0.6512  
- F1 Score (Yes): 0.3862  
- ROC-AUC: 0.5392  

### Confusion Matrix
- TN: 83  
- FP: 74  
- FN: 15  
- TP: 28  

## Conclusion
- Logistic Regression was successfully implemented  
- Proper preprocessing and evaluation were performed  
- Very weak feature-target relationship limits performance  
- Model shows poor class separability  

## Libraries Used
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- Scikit-learn  
