# 🏡 California Housing Price Prediction with Deep Learning

This project uses a deep neural network (DNN) built with TensorFlow and Keras to predict median house values in California based on the [California Housing Dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset). 

## 📌 Project Overview

- **Goal:** Predict median house values using numerical and categorical housing features.
- **Model:** Deep Neural Network (Regression)
- **Tech Stack:** Python, Pandas, TensorFlow, Keras, scikit-learn

---

## 🧠 Model Architecture

- Multi-layer Dense Neural Network
- Regularization: `L2` (Ridge penalty)
- Dropout layers to reduce overfitting
- Batch Normalization for training stability
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)
- Evaluation Metrics: R² Score, MAE, MSE

---

## ⚙️ Data Preprocessing

- Label Encoding for categorical feature `ocean_proximity`
- Feature scaling using `MinMaxScaler`
- Train-test split (80/20 ratio)
- Converted data to NumPy arrays for model input

---

## 📊 Performance Metrics

- **R² Score:** 
- **Mean Absolute Error (MAE):** 
- **Mean Squared Error (MSE):** 

---
