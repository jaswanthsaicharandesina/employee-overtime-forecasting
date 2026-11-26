# Employee Overtime Cost Forecasting System

## About the Project

The **Employee Overtime Cost Forecasting System** is a machine learning-based project developed to predict employee overtime costs based on different workforce scheduling factors.

The main objective of this project is to help organizations estimate overtime expenses and support better workforce planning, scheduling, and budgeting decisions.

The system takes inputs such as department, shift, working hours, hourly wage, weekends, holidays, and other time-related information to estimate the expected overtime cost.

## Technologies Used

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Algorithm:** Random Forest Regressor
- **Model Explainability:** SHAP
- **Data Visualization:** Matplotlib
- **Web Application:** Streamlit
- **Model Saving:** Joblib

## Dataset Description

The project uses a workforce scheduling dataset containing employee working-hour details, hourly wages, departments, shifts, and other scheduling information.

The dataset includes the following features:

- Department
- Shift
- Actual Working Hours
- Hourly Wage
- Weekend
- Holiday
- Month
- Day of Week
- Overtime Cost (Target Variable)

*Note: The dataset used in this project is synthetically generated for educational and machine learning purposes.*

## Project Workflow

1. Load and understand the overtime dataset.
2. Perform data preprocessing and feature selection.
3. Encode categorical features.
4. Split the dataset into training and testing sets.
5. Train a Random Forest Regression model.
6. Evaluate the model using MAE, RMSE, and R² Score.
7. Use SHAP for model explainability.
8. Save the trained model using Joblib.
9. Develop an interactive Streamlit application.
10. Generate overtime cost predictions using user inputs.

## Application Features

The Streamlit application provides three main functionalities:

### 1. Single Schedule Predictor
Allows users to enter workforce scheduling details and predict the estimated overtime cost for an individual schedule.

### 2. Batch / Scenario Simulator
Compares different workforce scheduling scenarios and estimates the overall overtime expenses based on the number of employees.

### 3. Model Explainability (XAI)
Displays important features influencing the model's predictions, helping users understand the factors that contribute to overtime costs.

## Project Structure

```text
employee-overtime-forecasting/
│
├── app.py
├── train_model.py
├── overtime_forecast_dataset.csv
├── rf_model.pkl
├── shap_summary.png
├── requirements.txt
└── README.md
```

## Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/employee-overtime-forecasting.git
```

### Step 2: Navigate to the Project Folder

```bash
cd employee-overtime-forecasting
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Train the Machine Learning Model

```bash
python train_model.py
```

This generates the trained model file (`rf_model.pkl`) and the SHAP summary plot.

### Step 5: Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## Model Evaluation

The model performance is evaluated using the following metrics:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics help assess the difference between actual overtime costs and predicted overtime costs.

## Deployment

The application can be deployed using **Streamlit Community Cloud** by connecting the GitHub repository.

## Conclusion

This project demonstrates how machine learning can be applied to workforce scheduling and overtime cost estimation. By providing an interactive prediction interface and model explainability, the system aims to support better workforce cost planning and decision-making.

---

**Project Domain:** Machine Learning / HR Analytics

**Developed as part of:** HCL Career Shaper Program
