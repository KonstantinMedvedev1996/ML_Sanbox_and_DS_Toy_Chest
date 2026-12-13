# Toolbox

A curated starter reference of tools, frameworks, libraries, and algorithms used in analytics, data science, machine learning, and deep learning.  
This is a living document — feel free to add links, notes, and new entries as the repository grows.

---

## Table of Contents

- [Languages & Environments](#languages--environments)
- [Data Manipulation & Analytics](#data-manipulation--analytics)
- [Data Visualization & BI](#data-visualization--bi)
- [Machine Learning Frameworks](#machine-learning-frameworks)
- [Deep Learning & AI Frameworks](#deep-learning--ai-frameworks)
- [MLOps, Tracking & Deployment](#mlops-tracking--deployment)
- [Core Algorithms](#core-algorithms)
  - [Regression](#regression)
  - [Classification](#classification)
  - [Unsupervised Learning](#unsupervised-learning)
  - [Time Series & Forecasting](#time-series--forecasting)
  - [Deep Learning Architectures](#deep-learning-architectures)
  - [Reinforcement Learning](#reinforcement-learning)
- [Evaluation Metrics](#evaluation-metrics)
- [Notes & Custom Links](#notes--custom-links)

---

## Languages & Environments

| Tool / Language | Category | Typical Use |
| :--- | :--- | :--- |
| **Python** | Language | Primary language for DS, ML, DL, and scripting |
| **SQL** | Language | Querying, aggregating, and joining relational data |
| **R** | Language | Statistical modeling and exploratory analysis |
| **Julia** | Language | High-performance numerical and scientific computing |
| **Jupyter / JupyterLab** | Notebook | Interactive prototyping and exploration |
| **uv** | Package Manager | Fast Python environment and dependency management |
| **Conda / Mamba** | Environment Manager | Managing isolated Python/data science environments |
| **Git & GitHub** | Version Control | Source control, collaboration, and experiment history |

---

## Data Manipulation & Analytics

| Tool / Library | Category | Typical Use |
| :--- | :--- | :--- |
| **NumPy** | Numerical Computing | N-dimensional arrays and vectorized math |
| **pandas** | DataFrames | Tabular data cleaning, wrangling, and analysis |
| **Polars** | DataFrames | Fast, lazy, multi-threaded DataFrame processing |
| **DuckDB** | Analytical DB | In-process SQL analytics on CSV/Parquet files |
| **SciPy** | Scientific Computing | Optimization, statistics, linear algebra, signal processing |
| **PySpark / Apache Spark** | Distributed Compute | Large-scale ETL and analytics |
| **dbt** | Data Transformation | Modular, versioned SQL transformations |

---

## Data Visualization & BI

| Tool / Library | Category | Typical Use |
| :--- | :--- | :--- |
| **Matplotlib** | Plotting | Low-level static charts and full customization |
| **Seaborn** | Statistical Plotting | Quick statistical visualizations (distributions, heatmaps) |
| **Plotly** | Interactive Plotting | Zoomable, web-friendly charts and dashboards |
| **Altair** | Declarative Plotting | Concise grammar-of-graphics visualizations |
| **Streamlit** | Web Apps | Rapid prototyping of interactive data & ML apps |
| **Power BI / Tableau** | BI Platforms | Business dashboards and executive reporting |

---

## Machine Learning Frameworks

| Tool / Library | Category | Typical Use |
| :--- | :--- | :--- |
| **scikit-learn** | General ML | Preprocessing, pipelines, classical ML, evaluation |
| **XGBoost** | Gradient Boosting | High-performance tabular regression and classification |
| **LightGBM** | Gradient Boosting | Fast histogram-based boosting for large tabular datasets |
| **CatBoost** | Gradient Boosting | Boosting with strong native categorical feature handling |
| **Statsmodels** | Statistics | Econometrics, hypothesis testing, classical time series |
| **Optuna** | Hyperparameter Tuning | Automated hyperparameter search and optimization |

---

## Deep Learning & AI Frameworks

| Tool / Library | Category | Typical Use |
| :--- | :--- | :--- |
| **PyTorch** | Deep Learning | Research-friendly neural network training and experimentation |
| **TensorFlow / Keras** | Deep Learning | High-level model building and production deployment |
| **JAX** | Numerical / DL | Autodiff and XLA-compiled high-performance ML research |
| **Hugging Face Transformers** | NLP / Multimodal | Pretrained language, vision, and multimodal models |
| **ONNX** | Model Format | Cross-framework model interoperability and inference |

---

## MLOps, Tracking & Deployment

| Tool / Library | Category | Typical Use |
| :--- | :--- | :--- |
| **MLflow** | Experiment Tracking | Logging parameters, metrics, artifacts, and model registry |
| **Weights & Biases (W&B)** | Experiment Tracking | Visual run tracking, sweeps, and collaboration |
| **DVC** | Data Versioning | Tracking datasets and pipelines alongside Git |
| **FastAPI** | Serving | Building REST APIs for model inference |
| **Docker** | Containerization | Reproducible runtime environments and deployment |
| **GitHub Actions** | CI/CD | Automated testing, linting, and workflows |

---

## Core Algorithms

### Regression
- Linear Regression (OLS)
- Ridge / Lasso / Elastic Net
- Polynomial Regression
- Decision Tree & Random Forest Regressor
- Gradient Boosting Regressor (XGBoost, LightGBM, CatBoost)
- Support Vector Regression (SVR)
- k-Nearest Neighbors (k-NN) Regressor

### Classification
- Logistic Regression
- Decision Trees & Random Forest
- Gradient Boosting Classifier (XGBoost, LightGBM, CatBoost)
- Support Vector Machines (SVM)
- Naive Bayes
- k-Nearest Neighbors (k-NN) Classifier
- Linear Discriminant Analysis (LDA)

### Unsupervised Learning
- **Clustering:** k-Means, Hierarchical Clustering, DBSCAN, HDBSCAN, Gaussian Mixture Models (GMM)
- **Dimensionality Reduction:** PCA, SVD, t-SNE, UMAP
- **Anomaly Detection:** Isolation Forest, One-Class SVM, Local Outlier Factor (LOF)
- **Association Rules:** Apriori, FP-Growth

### Time Series & Forecasting
- Moving Averages / Exponential Smoothing (ETS, Holt-Winters)
- ARIMA / SARIMA / SARIMAX
- Prophet
- Temporal Fusion Transformer (TFT) / LSTM / GRU

### Deep Learning Architectures
- Multilayer Perceptron (MLP)
- Convolutional Neural Networks (CNN)
- Recurrent Neural Networks (RNN, LSTM, GRU)
- Autoencoders & Variational Autoencoders (VAE)
- Generative Adversarial Networks (GAN)
- Transformers & Attention Mechanisms
- Diffusion Models
- Graph Neural Networks (GNN)

### Reinforcement Learning
- Multi-Armed Bandits
- Q-Learning & Deep Q-Networks (DQN)
- Policy Gradient & Actor-Critic (PPO, A2C, SAC)

---

## Evaluation Metrics

| Task | Common Metrics |
| :--- | :--- |
| **Regression** | MAE, MSE, RMSE, MAPE, R² |
| **Classification** | Accuracy, Precision, Recall, F1-Score, ROC-AUC, PR-AUC, Log Loss |
| **Clustering** | Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Index |
| **Ranking / RecSys** | Precision@K, Recall@K, NDCG, MAP, MRR |

---

## Notes & Custom Links

