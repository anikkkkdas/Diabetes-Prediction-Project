# Diabetes Prediction Project

This project builds and evaluates machine learning models to predict the likelihood of diabetes in patients based on various health indicators. The dataset used is the Pima Indians Diabetes Dataset. The notebook guides through data loading, preprocessing, model training, and evaluation using popular classifiers like Support Vector Machines (SVM) and Random Forest.

## Dataset

- The dataset contains 768 entries and 9 columns:  
  - Pregnancies: Number of times pregnant  
  - Glucose: Plasma glucose concentration a 2 hours in an oral glucose tolerance test  
  - BloodPressure: Diastolic blood pressure
  - SkinThickness: Triceps skin fold thickness
  - Insulin: 2-Hour serum insulin
  - BMI: Body mass index (weight in kg/(height in m)^2)  
  - DiabetesPedigreeFunction: Diabetes pedigree function  
  - Age: Age (years)  
  - Outcome: Class variable (0 = non-diabetic, 1 = diabetic)

## Workflow

1. **Data Collection**  
   Loading the diabetes dataset using pandas.

2. **Data Preprocessing**  
   Scaling features using `StandardScaler`. (Note: Handling of zero values representing missing data can be improved.)

3. **Train-Test Split**  
   Splitting data into training and test sets using stratification on the target variable for balanced class distribution.

4. **Modeling**  
   Training machine learning models such as:  
   - Support Vector Machine (SVM) with linear kernel  
   - Random Forest Classifier  
   - Gaussian Naive Bayes (optional inclusion)

5. **Model Evaluation**  
   Measuring accuracy of the models on the test set.

## How to Run

1. Clone this repository or download the notebook and dataset files.
2. Install necessary Python libraries (numpy, pandas, scikit-learn).
3. Run the notebook `12_Diabeties-Prediction.ipynb` step-by-step in Jupyter Notebook or JupyterLab.

