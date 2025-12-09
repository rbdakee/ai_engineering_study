# 🤖 Problem-Based Learning AI Engineer Roadmap
This repository documents my structured, problem-based learning journey to become a proficient AI Engineer. The philosophy is to learn theoretical concepts and best practices by solving concrete machine learning and MLOps projects.

The roadmap is divided into three comprehensive stages, culminating in the deployment of AI models into production environments.

## 🗺️ Learning Roadmap Overview
The journey consists of 9 key projects organized across three main stages:

### 🥇 Stage 1: ML Fundamentals and Data Manipulation

| Project | Goal | Core Focus |
| :--- | :--- | :--- |
| **P1: Customer Churn** | Binary classification model predicting customer attrition. | Data preprocessing, Business metrics (**Precision/Recall**). |
| **P2: House Prices** | Regression model for accurate house price prediction. | **Linear Models**, Mathematical foundations (Linear Algebra). |
| **P3: Wine Quality** | Enhanced classification/regression using powerful ensemble methods. | **Ensemble Learning** (Boosting), Hyperparameter Tuning. |

---

### 🧠 Stage 2: Deep Learning

| Project | Goal | Core Focus |
| :--- | :--- | :--- |
| **P4: MNIST Digits** | Building the first simple **Artificial Neural Network (ANN)**. | DL Framework basics, **Gradient Descent**. |
| **P5: CIFAR-10 Images** | Applying **Convolutional Neural Networks (CNNs)** for image classification. | Computer Vision principles, **Data Augmentation**. |
| **P6: Time Series** | Forecasting sequential data (e.g., stock prices) using recurrent networks. | **RNN/LSTM/GRU**, Handling large sequences (**Generators/Yield**). |

---

### ⚙️ Stage 3: AI Engineering and Production (MLOps)

| Project | Goal | Core Focus |
| :--- | :--- | :--- |
| **P7: Model API** | Packaging a trained model into a network-accessible service. | **FastAPI** (API creation), **Docker** (Containerization). |
| **P8: MLOps Pipeline** | Setting up experiment tracking, model versioning, and registry. | **MLflow** (Tracking, Registry), **MLOps Concepts**. |
| **P9: Cloud Deployment** | Deploying the containerized API with the model in cloud infrastructure. | **AWS** (S3, EC2, SageMaker). |

---

## 🛠️ Detailed Stack and Project Breakdown

### 🥇 Stage 1: ML Fundamentals and Data Manipulation

This stage focuses on traditional ML models, data preparation, and evaluating performance using key metrics.

| Project | Description & Goal | Key Stack & Concepts |
| :--- | :--- | :--- |
| **P1: Customer Churn** | Build a binary classification model to predict which customers are likely to leave the company.<br>**Goal:** Master data cleaning, feature engineering, and understanding business-critical metrics like Precision, Recall, and ROC-AUC. | **Pandas** (Data Cleaning), **Scikit-learn** (Preprocessing, Logistic Regression), Precision/Recall/ROC-AUC metrics |
| **P2: House Prices** | Develop a regression model to accurately forecast house prices.<br>**Goal:** Deep dive into linear models, understanding their mathematical basis, and evaluating using appropriate metrics. | **Scikit-learn** (LinearRegression), MAE/RMSE metrics, **Linear Algebra** (Matrix multiplication, vector operations) |
| **P3: Wine Quality** | Improve the prediction of wine quality (classification or regression).<br>**Goal:** Leverage and tune powerful ensemble methods to achieve high accuracy, mastering hyperparameter tuning. | **Ensembles** (Random Forest, XGBoost), Hyperparameter Tuning (Grid Search, Randomized Search, etc.) |

---

### 🧠 Stage 2: Deep Learning

Transitioning to neural networks, this stage covers fundamental DL architectures and their application to different data types (images, sequences).

| Project | Description & Goal | Key Stack & Concepts |
| :--- | :--- | :--- |
| **P4: MNIST Digits** | Implement and train your first simple Artificial Neural Network (ANN).<br>**Goal:** Get familiar with a major DL framework, define layers, and grasp the core concept of Gradient Descent. | **PyTorch**/**TensorFlow**/**Keras** (Defining basic layers, activation functions), Gradient Descent (Optimizer concepts) |
| **P5: CIFAR-10 Images** | Apply Convolutional Neural Networks (CNNs) to classify 10 classes of real-world color images.<br>**Goal:** Understand the mechanism of convolutional layers and use data augmentation to improve model robustness. | **CNN** (Convolutional Networks, Pooling Layers), **Data Augmentation** (Transformations to training images) |
| **P6: Time Series** | Predict a sequential phenomenon (e.g., stock market data).<br>**Goal:** Implement Recurrent Neural Networks (RNNs) like LSTM or GRU to handle sequential dependencies, and learn efficient data loading with generators for large datasets. | **RNN/LSTM/GRU** (Sequence processing), **Generators (yield)** (Memory-efficient data handling) |

---

### ⚙️ Stage 3: AI Engineering and Production (MLOps)

The final stage focuses on moving models from the notebook to a reliable, scalable production environment.

| Project | Description & Goal | Key Stack & Concepts |
| :--- | :--- | :--- |
| **P7: Model API** | Package a trained model (from P1-P6) into a robust RESTful API accessible over the network.<br>**Goal:** Master API development for model serving and containerize the entire service for portability. | **FastAPI** (Building high-performance APIs), **Docker** (Container image to bundle code and dependencies) |
| **P8: MLOps Pipeline** | Set up a workflow for tracking experiments, versioning models, and registering the best model.<br>**Goal:** Implement a basic MLOps pipeline to manage the model lifecycle. | **MLflow** (Experiment Tracking, Model Registry), **MLOps Concepts** (Model Versioning, Reproducibility, CI/CD) |
| **P9: Cloud Deployment** | Deploy the containerized API (from P7) onto a production-grade cloud infrastructure.<br>**Goal:** Achieve 24/7 availability by deploying the service to a cloud provider. | **AWS** (S3, EC2, SageMaker) or **Azure/GCP** (Cloud computing, storage, managed ML) |

---
