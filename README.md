# William Ofori — Data Analytics Portfolio

Projects from my **M.S. in Business Analytics and Project Management (MSBAPM)** at the University of Connecticut. The work covers the full analytics workflow: cleaning messy data, building and comparing predictive models, training neural networks, forecasting time series, mining text, and solving optimization problems.

**Tools:** Python (pandas, NumPy, scikit-learn, Keras/TensorFlow, statsmodels, TextBlob, Pyomo), matplotlib, seaborn, Google Colab, SQL, R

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
| [Annual Earnings — Random Forest Regression](02-machine-learning/annual-earnings-random-forest-regression.ipynb) | Annual earnings data (5,012 people) | Imputed missing values without leakage, scaled features, tuned a random forest to reduce overfitting (test R² ≈ 0.72), and tested whether a simpler model with fewer features holds up |
| [Neural Network + Linear Regression Ensemble](02-machine-learning/spotify-streams-neural-net-ensemble.ipynb) | Spotify 2023 | Predicted streams with a neural network and linear regression, then combined them; the ensemble beat the NN on test data (R² 0.73 vs. 0.71) |

### 03 · Deep Learning
| Project | Dataset | What I did |
|---|---|---|
| [Poverty Classifier — Neural Network](03-deep-learning/calenviroscreen-poverty-nn-classifier.ipynb) | CalEnviroScreen 4.0 (California census tracts) | Built a Keras neural network to flag high-poverty tracts from environmental and health indicators; 86.9% test accuracy vs. a 54% baseline |

| [Neural Network Parameters + Energy Regression](03-deep-learning/nn-parameter-math-energy-regression.ipynb) | Hourly CT weather and electricity demand | Calculated every layer's weights and biases by hand, then built a Keras regression network to predict demand (train and test R² ≈ 0.76) |
| [Soccer vs. American Football — ConvNet](03-deep-learning/soccer-vs-football-convnet-classifier.ipynb) | Images I scraped with Bing (223 photos) | Built the image dataset myself (de-duplication, quality checks, filtering), trained a ConvNet with early stopping, and found a bias toward "soccer" in the confusion matrix (80.6% test accuracy) |

### 04 · Optimization
| Project | Dataset | What I did |
|---|---|---|
| [Soup Nutrition — Linear Programming](04-optimization/soup-nutrition-linear-programming.ipynb) | Soup nutrition facts (10 soups) | Used Pyomo + GLPK to pick soups that minimize saturated fat while meeting calorie, protein, carb, and fiber targets, then ran a sensitivity analysis |

### 05 · Time Series Forecasting
| Project | Dataset | What I did |
|---|---|---|
| [Stock Prices — ARIMA vs. Random Walk](05-time-series/stock-prices-arima-forecasting.ipynb) | Weekly prices for Google, Microsoft, NVIDIA (53 weeks) | Compared five ARIMA models against a random-walk benchmark on a 10-week holdout; the simple random walk was hard to beat, and only Google's ARIMA(1,1,1) edged it out |
| [Connecticut Energy Demand — GRU Forecasting](05-time-series/ct-energy-demand-gru-forecasting.ipynb) | Hourly CT electricity demand + Bradley Airport weather, 2011–2021 | Built a Conv1D + GRU network on 24-hour windows with walk-forward validation; beat the persistence baseline (MAE 176 vs. 242 MW) and improved 21% with more training data |

### 06 · Text Mining
| Project | Dataset | What I did |
|---|---|---|
| [Disneyland Reviews — Sentiment, Emotions & Topics](06-text-mining/disneyland-reviews-sentiment-rating-prediction.ipynb) | Disneyland reviews from Kaggle (3,000 sampled) | Built TextBlob sentiment, NRC emotion rates, and LDA topic features to predict star ratings; picked the model on validation, then beat the baseline once on test (MAE 0.74 vs. 0.87) |
