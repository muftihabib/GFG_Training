# Machine Learning Training Notebooks

A collection of hands-on Jupyter notebooks from my machine learning training (following the GeeksforGeeks ML curriculum). Each notebook implements an algorithm or a small end-to-end project, from data exploration through model training and evaluation.

## What I learned

- **Supervised learning**: regression, classification, tree-based models, Naive Bayes, SVM, and boosting (AdaBoost, Gradient Boosting, XGBoost, LightGBM, CatBoost)
- **Ensemble methods**: bagging, boosting, stacking
- **Unsupervised learning**: K-Means family clustering, Gaussian Mixture Models, EM, fuzzy and Bayesian non-parametric clustering
- **Model evaluation**: K-Fold cross-validation, AUC-ROC, hyperparameter tuning
- **Data preparation**: EDA, handling categorical data, feature selection, imbalanced data
- **Applied projects**: fraud detection, churn, rainfall and revenue prediction, text classification, recommendations

## Tech stack

Python, Jupyter, pandas, NumPy, scikit-learn, XGBoost, LightGBM, CatBoost, mlxtend, scikit-fuzzy, kmodes, statsmodels, SciPy, Matplotlib, Seaborn

## Repository structure

```
.
├── Supervised Learning/       # 36 notebooks + Data/
└── UnSupervised Learning/     # 9 notebooks + Data/
```

---

## Supervised Learning

### Regression

| Notebook | What it covers | Dataset |
|---|---|---|
| [MultipleLinearRegression](Supervised%20Learning/MultipleLinearRegression.ipynb) | Multiple linear regression | n/a |
| [Box Office Revenue Prediction](Supervised%20Learning/Box%20Office%20Revenue%20Prediction%20Using%20Linear%20Regression.ipynb) | Predicting movie revenue (linear regression, XGBoost) | boxoffice.csv |
| [DecisionTreeRegression](Supervised%20Learning/DecisionTreeRegression.ipynb) | Decision tree regressor | n/a |
| [Implementing Random Forest Regression](Supervised%20Learning/Implementing%20Random%20Forest%20Regression.ipynb) | Random forest regressor | Position_Salaries.csv |
| [Regression using LightGBM](Supervised%20Learning/Regression%20using%20LightGBM.ipynb) | Medical cost prediction with LightGBM | medical_cost.csv |
| [AustinRainfallPrediction](Supervised%20Learning/AustinRainfallPrediction.ipynb) | Rainfall prediction from weather data | Austin weather 2019-2023 |

### Classification

| Notebook | What it covers | Dataset |
|---|---|---|
| [DecisionTreeClassifier](Supervised%20Learning/DecisionTreeClassifier.ipynb) | Decision tree classifier | n/a |
| [RandomForestClasUsingSk-Learn](Supervised%20Learning/RandomForestClasUsingSk-Learn.ipynb) | Random forest classifier | n/a |
| [RandomForestBaggingAlgo](Supervised%20Learning/RandomForestBaggingAlgo.ipynb) | Random forest and bagging | titanic.csv |
| [Non linearSVM](Supervised%20Learning/Non%20linearSVM.ipynb) | Non-linear SVM with kernels | n/a |
| [Binary classification using LightGBM](Supervised%20Learning/Binary%20classification%20using%20LightGBM.ipynb) | Diabetes prediction with LightGBM | diabetes.csv |
| [Heart Disease pred using Logistic Regression](Supervised%20Learning/Heart%20Disease%20pred%20using%20Logistic%20Regression.ipynb) | 10-year heart disease risk | framingham.csv |
| [HeartDisease](Supervised%20Learning/HeartDisease.ipynb) | Heart disease analysis | Heart_disease.csv |
| [Credit Card Fraud Detection](Supervised%20Learning/Credit%20Card%20Fraud%20Detection%20-%20ML.ipynb) | Fraud detection on imbalanced data | creditcard.csv |

### Naive Bayes

| Notebook | What it covers | Dataset |
|---|---|---|
| [NaiveBayesClassifiers](Supervised%20Learning/NaiveBayesClassifiers.ipynb) | Naive Bayes overview | n/a |
| [GaussianNaiveBayes](Supervised%20Learning/GaussianNaiveBayes.ipynb) | Gaussian variant | n/a |
| [MultinomialNaiveBayes](Supervised%20Learning/MultinomialNaiveBayes.ipynb) | Multinomial variant | n/a |
| [BernoulliNaiveBayes](Supervised%20Learning/BernoulliNaiveBayes.ipynb) | Bernoulli variant, spam detection | spam_ham_dataset.csv |
| [TextClassificationUsingNaiveBayes](Supervised%20Learning/TextClassificationUsingNaiveBayes.ipynb) | Text classification | synthetic_text_data.csv |

### Boosting and ensemble learning

| Notebook | What it covers | Dataset |
|---|---|---|
| [EnsambleLearning](Supervised%20Learning/EnsambleLearning.ipynb) | Ensemble learning overview | n/a |
| [GradientBoostinginML](Supervised%20Learning/GradientBoostinginML.ipynb) | Gradient boosting basics | n/a |
| [Gradient Boosting Hyperparameter Tuning](Supervised%20Learning/Gradient%20Boosting%20Hyperparameter%20Tuning.ipynb) | Tuning gradient boosting | train.csv |
| [Gradient Boosting Hyperparameter Tuning in Python](Supervised%20Learning/Gradient%20Boosting%20Hyperparameter%20Tuning%20in%20Python.ipynb) | Tuning, second approach | train.csv |
| [Customer Default Prediction using AdaBoost](Supervised%20Learning/Customer%20Default%20Prediction%20using%20AdaBoost.ipynb) | Loan default with AdaBoost | LoanDataset.csv |
| [Implementation of XGBoost](Supervised%20Learning/Implementation%20of%20XGBoost%20(eXtreme%20Gradient%20boosting).ipynb) | Customer churn with XGBoost | Churn_Modelling.csv |
| [CatBoost in Machine Learning](Supervised%20Learning/CatBoost%20in%20Machine%20Learning.ipynb) | CatBoost introduction | n/a |
| [E-commerce recommendations using CatBoost](Supervised%20Learning/E-commerce%20product%20recommendations%20using%20catboost.ipynb) | Product recommendations | Online-Retail.xlsx |
| [Random Forest Hyperparameter Tuning](Supervised%20Learning/Random%20Forest%20Hyperparameter%20Tuning%20using%20Sklearn.ipynb) | Grid/random search for random forest | heart.csv |

### Model evaluation and feature engineering

| Notebook | What it covers | Dataset |
|---|---|---|
| [K-Fold Cross Validation](Supervised%20Learning/K-Fold%20Cross%20Validation.ipynb) | Cross-validation | n/a |
| [AUC--ROC](Supervised%20Learning/AUC--ROC.ipynb) | ROC curve and AUC | n/a |
| [Feature Selection](Supervised%20Learning/Feature%20Selection.ipynb) | Feature selection techniques | n/a |
| [Handeling Categorical Data](Supervised%20Learning/Handeling%20Categorical%20Data.ipynb) | Encoding categorical variables | demographics.csv |

### Data analysis (EDA)

| Notebook | What it covers | Dataset |
|---|---|---|
| [WineQT(EDA)](Supervised%20Learning/WineQT(EDA).ipynb) | Wine quality exploration | WineQT.csv |
| [ZomatoDataAnalysis](Supervised%20Learning/ZomatoDataAnalysis.ipynb) | Restaurant data analysis | Zomato-data-.csv |
| [IMDB-Dataset](Supervised%20Learning/IMDB-Dataset.ipynb) | IMDB reviews dataset | IMDB-Dataset.csv |
| [Stock_data](Supervised%20Learning/Stock_data.ipynb) | Stock time-series analysis | stock_data.csv |

---

## Unsupervised Learning

| Notebook | What it covers | Dataset |
|---|---|---|
| [K-Means Clustering](UnSupervised%20Learning/K-Means%20Clustering.ipynb) | K-Means | n/a |
| [K-means++ Algorithm](UnSupervised%20Learning/K-means%2B%2B%20Algorithm.ipynb) | Smarter centroid initialisation | n/a |
| [K-Mode Clustering](UnSupervised%20Learning/K-Mode%20Clustering.ipynb) | Clustering categorical data | n/a |
| [Fuzzy Clustering](UnSupervised%20Learning/Fuzzy%20Clustering%20-%20ML.ipynb) | Fuzzy C-means | n/a |
| [Gaussian Mixture Model](UnSupervised%20Learning/Gaussian%20Mixture%20Model.ipynb) | GMM from scratch | n/a |
| [Gaussian Mixture Models in Scikit Learn](UnSupervised%20Learning/Gaussian%20Mixture%20Models%20(GMM)%20in%20Scikit%20Learn.ipynb) | GMM with scikit-learn | n/a |
| [Expectation-Maximization Algorithm](UnSupervised%20Learning/Expectation-Maximization%20Algorithm%20-%20ML.ipynb) | EM algorithm | n/a |
| [Dirichlet Process Mixture Models](UnSupervised%20Learning/Dirichlet%20Process%20Mixture%20Models%20(DPM).ipynb) | Bayesian non-parametric clustering | Mall_Customers-.csv |
| [Stacking in Machine Learning](UnSupervised%20Learning/Stacking%20in%20Machine%20Learning.ipynb) | Stacked ensemble | heart.csv |

---

## Running the notebooks

```bash
git clone https://github.com/muftihabib/GFG_Training.git
cd GFG_Training
pip install pandas numpy scikit-learn xgboost lightgbm catboost mlxtend scikit-fuzzy kmodes statsmodels scipy matplotlib seaborn jupyter openpyxl
jupyter notebook
```

Large datasets are stored with [Git LFS](https://git-lfs.com/), so run `git lfs install` before cloning. Notebooks read data from the `Data/` folder inside their own directory.
