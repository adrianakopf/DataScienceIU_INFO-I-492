ANALYZING MEDICARE PART D DRUG SPENDING AND UTILIZATION TRENDS AND PREDICTING FUTURE DRUG SPENDING USING MACHINE LEARNING

1.  PROJECT OVERVIEW

This project analyzes Medicare Part D drug spending and utilization from 2020 through 2024. It uses historical spending and utilization data to predict 2024 drug spending and compares six prediction methods.

2.  PROJECT FILES

-   MedicarePartD.ipynb: Jupyter Notebook containing the programming code, data preparation, analysis, predictive models, model evaluation, and graph generation.
-   data.csv: Dataset used by the notebook.
-   README.txt: Project overview and instructions for running the code.

3.  DATA SOURCE

Centers for Medicare & Medicaid Services (CMS): Medicare Part D Spending by Drug, 2020–2024.

https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug

4.  SOFTWARE REQUIREMENTS

-   Python 3 (Python 3.12 recommended)
-   JupyterLab or Jupyter Notebook
-   pandas, numpy, matplotlib, and scikit-learn

Install the required packages using the following command:

    python -m pip install jupyterlab pandas numpy matplotlib scikit-learn

5.  HOW TO RUN THE CODE

6.  Place MedicarePartD.ipynb and data.csv in the same folder.

7.  Install Python and the required packages.

8.  Open a terminal or command prompt and navigate to the folder containing the notebook.

9.  Start JupyterLab using the following command:

        jupyter lab

10. Open MedicarePartD.ipynb.

11. Check the dataset and graph output paths. Update them if necessary.

12. Restart the kernel and run all cells in order from top to bottom.

13. Review the generated results, tables, and graphs.

14. CODE OVERVIEW

The notebook performs the following tasks:

-   Loads, cleans, and prepares the dataset.
-   Analyzes drug spending and utilization trends.
-   Prepares training and testing datasets.
-   Develops and compares six prediction methods: previous-year spending baseline, original and adjusted Linear Regression, Random Forest Regression, and original and tuned Ridge Regression.
-   Evaluates model performance and prediction errors.
-   Analyzes feature importance and possible overfitting.
-   Generates tables and graphs used in the final thesis.

Run all notebook cells in sequence because later cells depend on earlier results.
