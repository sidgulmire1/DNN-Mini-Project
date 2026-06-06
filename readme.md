# DNN-Based Intrusion Detection System

## Project Overview

This project implements a Deep Neural Network (DNN) for network intrusion detection using the CIC-IDS-2017 dataset. The objective is to classify network traffic as either normal or malicious based on network flow features.

## Dataset

Dataset: CIC-IDS-2017

The dataset contains network traffic records representing both benign and malicious activities. Various attack categories are included to simulate realistic cybersecurity scenarios.

## Data Preprocessing

* Removed missing and invalid values
* Encoded categorical features
* Normalized numerical features
* Split dataset into training and testing sets

## Model Architecture

The model is built using a Deep Neural Network (DNN) with:

* Input Layer
* Multiple Hidden Layers
* ReLU Activation Function
* Dropout for regularization
* Output Layer with Softmax/Sigmoid activation

## Technologies Used

* Python
* NumPy
* Pandas
* TensorFlow / Keras
* Scikit-learn
* Matplotlib

## Model Training

The model was trained on preprocessed CIC-IDS-2017 data and evaluated using standard classification metrics.

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

## Results

The trained model successfully identifies malicious network traffic and demonstrates the application of deep learning techniques in cybersecurity.

## Future Improvements

* Hyperparameter tuning
* Model optimization
* Testing with additional intrusion detection datasets
* Deployment as a real-time intrusion detection system

## Author

Siddharth Gulmire
