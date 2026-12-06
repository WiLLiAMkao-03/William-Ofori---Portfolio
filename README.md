# William Ofori — Data Analytics Portfolio

Projects from my **M.S. in Business Analytics and Project Management (MSBAPM)** at the University of Connecticut. The work covers the full analytics workflow: cleaning messy data, building and comparing predictive models, training neural networks, and solving optimization problems.

**Tools:** Python (pandas, NumPy, scikit-learn, Keras, statsmodels, Pyomo), matplotlib, seaborn, Google Colab, SQL, R

---

## Projects

### 01 · Data Preparation
| Project | Dataset | What I did |
|---|---|---|
| [Telco Churn — Data Cleaning & EDA](01-data-preparation/telco-churn-data-cleaning-eda.ipynb) | IBM Telco Customer Churn (7,043 customers) | Explored data types, visualized churn drivers, found missing values, and detected outliers with IQR and Mahalanobis distance |
| [Spotify Streams — Data Prep](01-data-preparation/spotify-streams-data-prep.ipynb) | Spotify Top Songs 2023 (953 songs) | Fixed data types, handled missing values and outliers, practiced binning, standardizing, transforming, category reduction, and dummy variables |

### 02 · Machine Learning
| Project | Dataset | What I did |
|---|---|---|
| [Decision & Regression Trees](02-machine-learning/telco-spotify-decision-trees.ipynb) | Telco Churn + Spotify 2023 | Calculated Gini impurity and information gain by hand, then built and tuned decision trees (churn) and regression trees (streams) to cut overfitting |
| [Random Forest, Gradient Boosting & KNN](02-machine-learning/telco-spotify-random-forest-boosting-knn.ipynb) | Spotify 2023 + Telco Churn | Tuned a random forest and a boosted tree to predict streams (boosting generalized better) and chose the best K for a KNN churn classifier (K = 30) |
| [Discriminant Analysis vs. Naive Bayes](02-machine-learning/telco-churn-lda-vs-naive-bayes.ipynb) | Telco Churn | Compared two churn classifiers; discriminant analysis won with ~80% accuracy and 0.84–0.85 AUC |
| [Neural Network + Linear Regression Ensemble](02-machine-learning/spotify-streams-neural-net-ensemble.ipynb) | Spotify 2023 | Predicted streams with a neural network and linear regression, then combined them; the ensemble beat the NN on test data (R² 0.73 vs. 0.71) |

### 03 · Deep Learning
| Project | Dataset | What I did |
|---|---|---|
| [Poverty Classifier — Neural Network](03-deep-learning/calenviroscreen-poverty-nn-classifier.ipynb) | CalEnviroScreen 4.0 (California census tracts) | Built a Keras neural network to flag high-poverty tracts from environmental and health indicators; 86.9% test accuracy vs. a 54% baseline |

### 04 · Optimization
| Project | Dataset | What I did |
|---|---|---|
| [Soup Nutrition — Linear Programming](04-optimization/soup-nutrition-linear-programming.ipynb) | Soup nutrition facts (10 soups) | Used Pyomo + GLPK to pick soups that minimize saturated fat while meeting calorie, protein, carb, and fiber targets, then ran a sensitivity analysis |
