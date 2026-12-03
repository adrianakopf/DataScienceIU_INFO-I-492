    ANALYZING MEDICARE PART D DRUG SPENDING AND UTILIZATION TRENDS AND PREDICTING FUTURE DRUG SPENDING USING MACHINE LEARNING

    Adriana Kopf
    Indiana University | Data Science
    INFO-I 492, Senior Thesis
    Advisor: Dr. Sridhar Ramachandran
    December 3, 2026

    1. PROJECT OVERVIEW

    This project examines Medicare Part D drug spending and utilization trends from 2020 through 2024 and evaluates whether historical spending and utilization information can be used to predict drug-level gross spending in 2024. Six prediction methods are compared to determine whether regression and machine learning approaches improve prediction accuracy beyond a simple previous-year spending baseline.

    2. PROJECT FILES

    - MedicarePartD.ipynb: Jupyter Notebook containing data preparation, exploratory data analysis, feature engineering, model development, validation, performance evaluation, prediction error analysis, and graph generation.
    - data.csv: Dataset used by the notebook.
    - README.txt: Project overview, results, and instructions for running the notebook.

    3. DATA SOURCE AND PREPARATION

    Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug, 2020–2024.

    https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug

    The primary analysis uses records labeled Overall to avoid double counting manufacturer-specific records. Drugs are identified using their brand and generic names. Missing required predictors or target values are excluded from the modeling dataset rather than imputed or replaced with zero. Spending represents gross spending, not net spending after manufacturer rebates and certain other price reductions.

    4. SOFTWARE REQUIREMENTS

    - Python 3 (Python 3.12 recommended)
    - JupyterLab or Jupyter Notebook
    - pandas, numpy, matplotlib, scikit-learn

    Install the common required packages:

        python -m pip install jupyterlab pandas numpy matplotlib scikit-learn

    Install any additional packages imported by the notebook as needed.

    5. HOW TO RUN THE CODE

    Step 1: Download the project files and place MedicarePartD.ipynb and data.csv in the same local folder.

    Step 2: Install Python and the required packages.

    Step 3: Open a terminal or command prompt and navigate to the project folder.

    Step 4: Start JupyterLab:

        jupyter lab

    Step 5: Open MedicarePartD.ipynb.

    Step 6: Confirm that the dataset-loading code points to the correct location of data.csv. Update the path if necessary. Check any graph output paths before running the notebook.

    Step 7: Restart the kernel and run all cells in order from top to bottom.

    Step 8: Review the generated tables, charts, predictions, evaluation metrics, and saved graphs where configured by the notebook.

    6. ANALYSIS AND MODELING WORKFLOW

    - Load, clean, and prepare the CMS dataset.
    - Examine spending and utilization trends from 2020 through 2024.
    - Identify drugs with the largest absolute spending and utilization increases between 2020 and 2023.
    - Examine Pearson correlations between spending and utilization using 2023 data.
    - Create historical predictors and a one-year-ahead spending target.
    - Train, validate, and compare six prediction methods.
    - Evaluate prediction errors, feature importance, and possible overfitting.
    - Generate tables and visualizations for the final thesis.

    7. PREDICTORS AND DATASET STRUCTURE

    The four predictors are:

    - Previous_Spending: Previous-year total gross drug spending.
    - Previous_Beneficiaries: Previous-year number of beneficiaries.
    - Previous_Claims: Previous-year prescription claims.
    - Previous_Dosage_Units: Previous-year dosage units.

    Target: Actual_Spending, representing total gross drug spending in the following year.

        Predictor year   Target year   Dataset    Records
        2020             2021          Training     2,820
        2021             2022          Training     2,974
        2022             2023          Training     3,121
        2023             2024          Testing      3,288
        Total                                      12,203

    Training observations: 8,915
    Testing observations: 3,288
    Excluded observations: 2,297 (approximately 15.8% of 14,500 candidate observations).

    Counts represent drug-year observations rather than unique drugs. Actual 2024 spending is used for evaluation, not as a predictor.

    8. PREDICTION METHODS AND VALIDATION

    - Previous-Year Spending Baseline: Uses previous-year spending as the prediction.
    - Original Linear Regression: Uses all four historical predictors.
    - Adjusted Linear Regression: Replaces negative original Linear Regression predictions with zero without retraining.
    - Random Forest Regression: Uses 100 trees, random_state=42, and n_jobs=-1.
    - Original Ridge Regression: Uses alpha=1.
    - Tuned Ridge Regression: Uses alpha=100, selected through five-fold KFold cross-validation with shuffling, random_state=42, and negative MAE scoring.

    Linear Regression and Ridge Regression use StandardScaler within a pipeline. Random Forest uses unstandardized predictors. No logarithmic transformation is applied to the final predictors or target.

    Ridge tuning evaluates alpha values of 0.01, 0.1, 1, 10, 100, and 1000. An additional five-fold GroupKFold check groups records by brand and generic drug names and also selects alpha=100. Neither Ridge validation procedure maintains chronological ordering within the training years.

    A separate Random Forest experiment uses target years 2021–2022 for training and 2023 for validation. The selected simplified model uses a maximum tree depth of 5 and a minimum of 5 samples per leaf. It is retrained on the full training dataset and evaluated on 2024 data. This experiment is separate from the main six-method comparison.

    9. FINAL MODEL PERFORMANCE

    All six methods are evaluated using the same 3,288 test observations from 2024. Mean absolute error (MAE) is the primary selection metric. Root mean squared error (RMSE), R-squared (R2), and median absolute error provide additional performance information.

        Method                         MAE ($M)  RMSE ($M)     R2
        Previous-Year Spending Baseline    22.96     151.05  0.9329
        Adjusted Linear Regression         23.97     140.28  0.9422
        Tuned Ridge Regression             24.75     139.26  0.9430
        Original Ridge Regression          25.41     140.29  0.9422
        Original Linear Regression         25.41     140.30  0.9422
        Random Forest Regression           26.49     179.86  0.9049

    MAE and RMSE are rounded to millions of U.S. dollars. R2 is rounded to four decimal places.

    The previous-year spending baseline is the selected final prediction method because it achieves the lowest MAE. It also achieves the lowest median absolute error ($685,246.82). Tuned Ridge Regression achieves the lowest RMSE and highest R2. None of the regression or machine learning models outperform the baseline under MAE.

    10. KEY FINDINGS

    - Gross drug spending increased approximately 49% between 2020 and 2024, from $194 billion to $289 billion.
    - Aggregated drug-level beneficiary counts increased approximately 23.8%, prescription claims 17.9%, and dosage units 18.4%. Beneficiary counts are not unique program beneficiaries.
    - Eliquis, Ozempic, and Jardiance had the largest absolute spending increases between 2020 and 2023.
    - Rosuvastatin Calcium, Atorvastatin Calcium, and Gavilyte-G had the largest increases in beneficiaries, prescription claims, and dosage units, respectively, between 2020 and 2023.
    - Spending had weak positive Pearson correlations with claims (0.2273), beneficiaries (0.1823), and dosage units (0.1760) in 2023.
    - Random Forest feature importance: previous-year spending (85.99%), dosage units (5.43%), beneficiaries (4.44%), and claims (4.14%). These scores describe the fitted model and do not establish causation or independent predictive contributions.
    - Original Linear Regression produced 1,632 negative predictions (49.64%). Replacing them with zero reduced MAE by approximately 5.69%.
    - The largest Random Forest absolute prediction error involved Eliquis ($4.82 billion). Actual spending exceeded the maximum training target value, illustrating the model's inability to extrapolate beyond its training target range.
    - Simplifying Random Forest reduced the training-to-testing MAE gap but increased testing MAE from $26.49 million to $29.66 million.

    The findings do not support the alternative hypothesis under the primary evaluation metric, MAE. Improvements in RMSE and R2 provide mixed evidence across evaluation metrics. No formal statistical hypothesis test was conducted.

    11. LIMITATIONS AND FUTURE RESEARCH

    - The dataset reports gross rather than net spending and does not directly capture all relevant pricing, coverage, policy, or market changes.
    - Excluding incomplete records may limit representativeness, especially for drugs without sufficient historical information.
    - The analysis is conducted at the drug level rather than the individual beneficiary level.
    - Ridge cross-validation does not preserve chronological ordering within training years.
    - The 2024 test dataset is also used to select the final prediction method. Performance on an independent future dataset remains unknown.
    - The individual predictive contribution of utilization variables was not evaluated separately.
    - Findings are specific to the program, drugs, and years studied and do not establish causal relationships.

    Future research could use rolling-year validation, incorporate additional pricing and policy variables, evaluate separate models for high-cost drugs, examine nonnegative prediction methods, and compare models with different combinations of historical utilization predictors.

    12. SUPPLEMENTARY PROJECT MATERIALS

    Project repository:
    https://github.com/adrianakopf/DataScienceIU_INFO-I-492

    Jupyter Notebook:
    https://github.com/adrianakopf/DataScienceIU_INFO-I-492/blob/main/MedicarePartD.ipynb

    Shared research folder: FA26-INFO-I492

    The notebook contains the implemented workflow, parameter settings, and analytical outputs. The final thesis provides the detailed methodology, interpretation, limitations, and references.

    13. REPRODUCIBILITY NOTES

    - Run notebook cells in sequence because later cells depend on variables created earlier.
    - Keep data.csv accessible to the notebook.
    - Results may change if the dataset, code, package versions, or model settings are modified.
    - Refer to the notebook for full-precision results and graph output locations.
