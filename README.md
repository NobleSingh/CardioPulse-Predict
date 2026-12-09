# Heart Failure Prediction

A supervised machine learning project developed by Noble Singh to predict mortality risk from heart failure using clinical patient records. Cardiovascular diseases remain the leading cause of death globally, and predictive modeling on clinical biomarkers helps support early medical intervention.

## Dataset

* **Source:** Kaggle Heart Failure Prediction Dataset (`heart_failure_clinical_records_dataset.csv.xls`)
* **Features:** `age`, `anaemia`, `creatinine_phosphokinase`, `diabetes`, `ejection_fraction`, `high_blood_pressure`, `platelets`, `serum_creatinine`, `serum_sodium`, `sex`, `smoking`, `time`
* **Target:** `DEATH_EVENT` (binary classification)

## Technology Stack

* **Language:** Python
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-learn (Logistic Regression)

## Results

The Logistic Regression classifier achieves 84% accuracy on the test split, evaluated using a confusion matrix and classification report.

## Installation and Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/NobleSingh/CardioPulse-Predict.git
   cd CardioPulse-Predict
   ```
2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Open `heart_failure.ipynb` in Jupyter Notebook and run all cells.

## Author

**Noble Singh**
Computer Engineering Graduate, Guru Nanak Dev University, Amritsar
* GitHub: [NobleSingh](https://github.com/NobleSingh)
* LinkedIn: [Noble Singh](https://www.linkedin.com/in/noble-singh-6248aa295)
* Email: noblesingh2003@gmail.com

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
