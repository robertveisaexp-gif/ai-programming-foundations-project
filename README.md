# Titanic passenger survival

This notebook explores the recorded ages of Titanic passengers and compares survival rates by sex and passenger class. It checks how excluding missing ages changes the overall survival rate and produces three figures.

Dataset: [Titanic passenger data from Seaborn](https://github.com/mwaskom/seaborn-data/blob/master/titanic.csv). Keep `titanic.csv` beside `data_workflow.ipynb`.

## Run the notebook

Tested with Python 3.12 on Windows. Open a terminal in the project folder and use a fresh virtual environment.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m notebook data_workflow.ipynb
```

In Jupyter, choose **Run > Run All Cells**. Check that the notebook displays 891 rows, 15 columns and three figures.

If an `AssertionError` appears, check the CSV and rerun from the first cell before using the figures. The checks compare the passenger records before and after cleaning and verify the totals by sex and class.

## Record dependencies

After changing the environment, update the package list with `pip freeze > requirements.txt`.
