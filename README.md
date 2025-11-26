readme: |
  # Diabetes Prediction Using Logistic Regression

  This repository contains my contribution to a group Machine Learning project focused on predicting diabetes using medical diagnostic data. I implemented the Logistic Regression model, including preprocessing, class imbalance handling, evaluation, and documentation.

  ---

  ## Objective
  Develop a machine learning classifier to predict whether a patient has diabetes based on key medical features.

  ---

  ## My Contribution
  - Data preprocessing and feature engineering
  - Train-test split with reproducibility
  - Logistic Regression model implementation
  - Class imbalance handling using model tuning
  - Performance evaluation using:
    - Accuracy
    - Precision, Recall, F1-Score
    - Confusion Matrix
    - ROC-AUC
  - Documentation and result interpretation

  ---

  ## Dataset
  - Original: PIMA Diabetes Dataset
  - Preprocessed dataset is included as:
    - `preprocessed_dataset.csv`
    - `diabetes.csv` (raw dataset also included for reference)

  Target variable:
    Diabetes_binary (1 = Diabetic, 0 = Non-Diabetic)

  ---

  ## Final Model Results
  (Logistic Regression with Class Balance & Tuning)

  | Metric     | Score   |
  |------------|---------|
  | Accuracy   | 0.8345  |
  | Precision  | 0.8352  |
  | Recall     | 0.8436  |
  | F1-Score   | 0.8397  |
  | ROC-AUC    | 0.8343  |

  Confusion Matrix:
    [[5553 1179],
     [1107 5973]]

  These results indicate a strong ability to predict diabetic patients, especially due to high recall performance.

  ---

  ## Tools & Technologies
  - Python (Jupyter Notebook)
  - pandas, NumPy
  - scikit-learn (Logistic Regression + Metrics)
  - Matplotlib / Seaborn

  ---

  ## Project Structure
  .
  ├── Logistic_Regression.ipynb
  ├── diabetes.csv
  ├── preprocessed_dataset.csv
  └── README.md

  (A `/results` directory may be added later for plots and visuals)

  ---

  ## How to Run
  1. Clone repository:
     git clone https://github.com/Nadeesha-D-Shalom/Diabetes-Prediction-Logistic-Regression.git

  2. Install dependencies:
     pip install -r requirements.txt

  3. Run the notebook:
     jupyter notebook Logistic_Regression.ipynb

  ---

  ## Future Enhancements
  - Add hyperparameter optimization (GridSearchCV / RandomizedSearchCV)
  - Compare against other ML models (Random Forest, XGBoost, LightGBM)
  - Deploy the model as a web application (Flask / Streamlit)
  - Add visualizations such as ROC curves and confusion matrix images

  ---

  ## Author
  **Nadeesha D. Shalom**  
  Machine Learning & Software Engineering Undergraduate  
  SLIIT – Sri Lanka Institute of Information Technology

  ---

  If you found this repository helpful, feel free to star it.
