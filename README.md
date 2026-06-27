# Heart Disease Prediction System

A modern, responsive Clinical Decision Support System (CDSS) built with Flask (Python backend) and Bootstrap 5 (HTML/CSS/JS frontend). The application integrates a pre-trained K-Nearest Neighbors (KNN) model to classify heart disease risk and display prediction confidence.

## Features

- **Clean Medical Dashboard**: Beautifully organized input forms, side-by-side sticky result pane, custom animations, and a responsive layout.
- **Dynamic Preprocessing**: Dynamically maps input fields to the exact dummy-encoded columns (`columns.pkl`) and applies scaling (`scaler.pkl`) identically to the training pipeline.
- **Zero Imputation**: Replaces clinical 0 values in blood pressure and cholesterol with the calculated training means (132.54 and 244.64) if entered.
- **Rich Results**: Displays prediction class (❤️ High Risk vs 💚 Low Risk), model confidence percentage, probability progress bar, and clinical warning disclaimers.

## Installation

### 1. Prerequisites
Ensure you have Python 3.10+ installed on your system.

### 2. Install Dependencies
Open your terminal in the project workspace and run:
```bash
pip install -r requirements.txt
```

This installs:
- `Flask` (Web application framework)
- `numpy` and `pandas` (Data processing)
- `scikit-learn` (StandardScaler and KNN Classifier loading)
- `joblib` (Pickle loading utilities)

## Running the Application

To launch the local web server:
```bash
python app.py
```

After executing, open your web browser and navigate to:
[http://127.0.0.1:5000](http://127.0.0.1:5000)

## Clinical Input Definitions

1. **Age**: Patient's age in years.
2. **Sex**: Male (M) or Female (F).
3. **Resting Blood Pressure**: Resting blood pressure in mm Hg (Systolic). Enter `0` to impute with the training mean (132.54).
4. **Serum Cholesterol**: Serum cholesterol in mg/dl. Enter `0` to impute with the training mean (244.64).
5. **Max Heart Rate**: Maximum heart rate achieved during exercise.
6. **Fasting Blood Sugar**: Fasting blood sugar level (<= 120 mg/dl or > 120 mg/dl).
7. **Exercise Induced Angina**: Whether chest pain is induced during exercise (Yes/No).
8. **Chest Pain Type**: Anginal chest pain classification (Typical Angina, Atypical Angina, Non-Anginal, Asymptomatic).
9. **Resting ECG**: Resting electrocardiogram results (Normal, ST-T wave abnormality, Left Ventricular Hypertrophy).
10. **Oldpeak**: ST depression induced by exercise relative to rest.
11. **ST Slope**: The slope of the peak exercise ST segment (Upsloping, Flat, Downsloping).
