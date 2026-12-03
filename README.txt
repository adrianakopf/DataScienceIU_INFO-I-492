MEDICARE PART D SPENDING ANALYSIS AND PREDICTION
INFO-I492 Capstone Project

1. PROJECT OVERVIEW

This project analyzes Medicare Part D prescription drug spending data from 2020 through 2024 and explores the use of machine learning to predict total drug spending in 2024. The analysis examines historical spending, utilization, beneficiary counts, and related measures to identify trends and evaluate prediction accuracy.

2. FILES IN THE CODE FOLDER

MedicarePartD.ipynb
    Jupyter Notebook containing the Python code for data preparation, exploratory data analysis, feature development, predictive modeling, evaluation, and visualizations.

data.csv
    Dataset used by the notebook for the Medicare Part D spending analysis.

README.txt
    Project overview and instructions for running the notebook.

3. SOFTWARE REQUIREMENTS

- Python 3 (Python 3.12 recommended)
- JupyterLab or Jupyter Notebook
- Python libraries used by the notebook, such as pandas, numpy, matplotlib, and scikit-learn

Install JupyterLab and the common required libraries by running:

    python -m pip install jupyterlab pandas numpy matplotlib scikit-learn

If the notebook imports any additional libraries, install those as needed.

4. HOW TO RUN THE CODE

Step 1: Download the Code folder or save MedicarePartD.ipynb and data.csv in the same local folder.

Step 2: Install Python and the required packages listed above.

Step 3: Open a terminal or command prompt and navigate to the folder containing the files.

Step 4: Start JupyterLab by entering:

    jupyter lab

Step 5: In JupyterLab, open MedicarePartD.ipynb.

Step 6: Confirm that the notebook's dataset-loading code points to data.csv in the correct location. If it references a different file path, update that path before running.

Step 7: Select Run > Run All Cells (or run the cells in order from top to bottom).

Step 8: Review the generated tables, charts, model predictions, and evaluation metrics.

5. ANALYSIS AND MODELING WORKFLOW

The notebook is intended to support the following project activities:

- Load and prepare Medicare Part D spending data.
- Explore spending and utilization patterns across years.
- Develop historical spending and related predictor variables.
- Predict total Medicare Part D spending per drug for 2024.
- Compare predictive results with a baseline based on previous-year spending.
- Evaluate model performance using mean absolute error (MAE), root mean squared error (RMSE), and R-squared (R2).
- Present results through tables and visualizations.

The project has examined Linear Regression and Random Forest Regression as modeling approaches. Refer to the notebook for the models actually implemented and the final results.

6. NOTES

- Run notebook cells in sequence because later cells may depend on variables created earlier.
- Results may vary if the dataset, code, package versions, or model settings are changed.
- The notebook is the authoritative source for the final implemented workflow, parameter settings, and reported model performance.
- Keep data.csv accessible to the notebook when running the analysis.
