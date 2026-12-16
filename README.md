# 26901355
# Machine Learning Experiments

A collection of three Machine Learning experiments covering Dimensionality Reduction, Classification, and Clustering using Python and Scikit-learn.

## 📌 Project Overview

 Level     Dataset                Algorithm                   ML Task 
 Easy    Mall_Customers.csv         PCA                       Dimensionality Reduction 
 Medium   data.csv                K-Nearest Neighbors (KNN)   Binary Classification 
 Hard     glass.csv               K-Means                      Clustering 


 📂 Repository Structure

Machine-Learning-Experiments/
│
├── datasets/
│   ├── Mall_Customers.csv
│   ├── data.csv
│   └── glass.csv
│
├── notebooks/
│   ├── Easy.ipynb
│   ├── Medium.ipynb
│   └── Hard.ipynb
│
├── results/
│   ├── pca_projection.png
│   ├── explained_variance.png
│   ├── knn_confusion_matrix.png
│   ├── knn_roc_curve.png
│   └── kmeans_clusters.png
│
├── README.md
└── requirements.txt




 🟢 Experiment 1: Easy — Principal Component Analysis (PCA)

Dataset: Mall_Customers.csv

Notebook: Easy.ipynb

 Objective
Apply PCA to reduce three standardized numerical features into two principal components.

 Features Used
- Age
- Annual Income (k$)
- Spending Score (1-100)

### Methodology
1. Load and explore the dataset.
2. Select three numerical features.
3. Standardize features using StandardScaler.
4. Apply PCA with two components.
5. Plot the two-dimensional projection.
6. Analyze explained variance and component loadings.

 Evaluation
- Explained Variance Ratio
- Cumulative Explained Variance
- Component Loadings
- Variance Retained

 Results

| Metric | Result |
|---|---|
| Original Features | 3 |
| Principal Components | 2 |
| PC1 Explained Variance | To be updated |
| PC2 Explained Variance | To be updated |
| Total Variance Retained | To be updated |

🟡 Experiment 2: Medium — K-Nearest Neighbors (KNN)

Dataset: data.csv

Notebook: Medium.ipynb

 Objective
Develop a KNN classification model to predict whether a breast tumor is Malignant or Benign.

 Dataset Information
- Total Samples: 569
- Numerical Features: 30
- Classes: Malignant and Benign

 Methodology
1. Load and explore the dataset.
2. Separate features and target variable.
3. Encode the target:
   - 0 = Benign
   - 1 = Malignant
4. Split into training, validation, and test sets.
5. Standardize numerical features.
6. Train KNN with different K values.
7. Select the best K using validation F1-score.
8. Evaluate on the test dataset.

 Hyperparameter Tuning

python
K = [3, 5, 7, 9, 11, 13]


### Evaluation Metrics
- Confusion Matrix
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Positive Class: Malignant (1)

 Results

| Metric | Test Result |
|---|---|
| Best K | To be updated |
| Accuracy | To be updated |
| Precision | To be updated |
| Recall | To be updated |
| F1-Score | To be updated |
| ROC-AUC | To be updated |



 🔴 Experiment 3: Hard — K-Means Clustering

Dataset: glass.csv

Notebook: Hard.ipynb

 Objective
Apply K-Means clustering to group glass samples based on their chemical properties and compare standardized features with PCA-transformed features.

### Dataset Features
- RI
- Na
- Mg
- Al
- Si
- K
- Ca
- Ba
- Fe

Target Column: Type (used only for external evaluation).

 Methodology
1. Load and explore the dataset.
2. Separate chemical features and Type.
3. Standardize the chemical features.
4. Apply PCA retaining 90% variance.
5. Train K-Means on standardized and PCA-transformed data.
6. Experiment with K = 2, 3, 4, 5, 6.
7. Select the best K using Silhouette Score.
8. Compare clustering performance.

 Evaluation Metrics
- Inertia (WCSS)
- Silhouette Score
- Cluster Counts
- Cluster Profiles in Original Units
- Adjusted Rand Index (ARI)

 Results

| Metric | Standardized Data | PCA (90% Variance) |
|---|---|---|
| Best K | To be updated | To be updated |
| Inertia | To be updated | To be updated |
| Silhouette Score | To be updated | To be updated |
| Adjusted Rand Index | To be updated | To be updated |



 🛠️ Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Google Colab

 ⚙️ Installation and Setup

Clone the repository:
bash
git clone https://github.com/your-username/Machine-Learning-Experiments.git
cd Machine-Learning-Experiments

Install dependencies:

bash
pip install -r requirements.txt


Run Jupyter Notebook:

bash
jupyter notebook

📚 Key Learning Outcomes

- Data preprocessing and feature standardization.
- Dimensionality reduction using PCA.
- Classification using K-Nearest Neighbors.
- Hyperparameter tuning and model selection.
- Classification evaluation using confusion matrices and ROC-AUC.
- Unsupervised learning using K-Means.
- Cluster evaluation using Silhouette Score and Adjusted Rand Index.
- Data visualization and model interpretation.
