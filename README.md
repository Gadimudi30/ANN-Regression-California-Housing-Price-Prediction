# ANN Regression – California Housing Price Prediction

## 1. Project Overview

This project focuses on predicting house prices using an Artificial Neural Network (ANN) Regression model.

The California Housing dataset is used to train the model to understand the relationship between different housing features and house prices.

## 2. Objective

The main objective of this project is to build an ANN Regression model that can predict continuous numerical values (house prices) based on input features.

## 3. Dataset Description

**Dataset:** California Housing Dataset

- Total Records: 20,640
- Input Features: 8
- Target Variable: `MedHouseVal`

The dataset contains information about housing characteristics such as:

- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## 5. Project Workflow

1. Understanding the business problem
2. Loading the dataset
3. Exploratory Data Analysis (EDA)
4. Handling missing values and duplicate records
5. Separating input features (X) and target variable (y)
6. Splitting the dataset into training, validation and testing sets
7. Feature scaling using StandardScaler
8. Building the ANN Regression model
9. Compiling the model using Adam optimizer and Mean Squared Error loss
10. Training the model
11. Applying callbacks such as EarlyStopping and ModelCheckpoint
12. Evaluating model performance
13. Visualizing actual vs predicted values

## 6. ANN Model Architecture

The ANN model consists of:

- Input Layer
- First Hidden Layer – 64 neurons with Tanh activation
- Dropout Layer – 0.2
- Second Hidden Layer – 32 neurons with Tanh activation
- Dropout Layer – 0.1
- Output Layer – 1 neuron with Linear activation

## 7. Model Evaluation

The model performance is evaluated using the following metrics:

- **MAE:** Mean Absolute Error
- **MSE:** Mean Squared Error
- **RMSE:** Root Mean Squared Error
- **R² Score:** Measures how well the model explains variations in the target values.

## 8. Visualizations

The following visualizations are included:

- Target variable distribution
- Training and validation loss graph
- Actual vs Predicted values graph

## 9. Conclusion

In this project, an Artificial Neural Network was developed for California house price prediction. Data preprocessing, feature scaling, model training and evaluation were performed.

The model's performance was analyzed using regression evaluation metrics and visualizations.

This project helped in understanding how Artificial Neural Networks can be applied to real-world regression problems.

## 10. Project Files

- `ANN_Regression.ipynb` – Jupyter Notebook containing the complete implementation.
- `README.md` – Project documentation.
- `housing.csv` – Dataset file (if downloaded and used locally).

---

**Project Type:** Machine Learning – ANN Regression  
**Dataset:** California Housing Dataset  
**Framework:** TensorFlow / Keras
