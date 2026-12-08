# Calorie Burn Prediction

A Machine Learning web application built using Python and Streamlit to estimate calories burned during physical activity.

## Technologies Used
- Python
- Streamlit
- Pandas
- NumPy
- Scikit-learn
- XGBoost

## Features
- Gender selection
- Age, height and weight inputs
- Exercise duration input
- Heart rate and body temperature inputs
- Machine Learning-based calorie prediction

## Run Locally

1. Install dependencies:

   pip install -r requirements.txt

2. Start the application:

   streamlit run app.py

## Project Files
- app.py - Streamlit application
- train_model.py - Model training
- test_predict.py - Prediction testing
- calorie_predictor.pkl - Trained model
- calories.csv - Calorie dataset
- exercise.csv - Exercise dataset

## Model
XGBoost Random Forest Regressor with preprocessing pipeline.

