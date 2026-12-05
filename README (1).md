# Leak-Free Preprocessing Project

Dataset: UCI Adult/Census Income, a public mixed-type tabular benchmark. Initial run needs internet to download the source files.

## Windows 11 / VS Code
```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter ipykernel
python -m ipykernel install --user --name preprocessing-project --display-name "Python (Preprocessing Project)"
jupyter notebook
```
Open `01_leak_free_preprocessing_pipeline.ipynb`, choose the `Python (Preprocessing Project)` kernel, then **Run All**.

If PowerShell blocks activation:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

The notebook saves `artifacts/adult_income_preprocessing_pipeline.joblib` after a successful run. Preprocessing is fitted only inside the training pipeline; correlation analysis uses training features only.
