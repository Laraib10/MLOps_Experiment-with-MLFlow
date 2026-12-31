# MLOps_Experiment-with-MLFlow
This repo has a complete demonstration of performing experiment tracking using MLFlow

## Run the experiment locally

From the repository root, start the MLflow tracking server in one PowerShell
window:

```powershell
python -m pip install seaborn
mlflow server --host 127.0.0.1 --port 5000
```

In another PowerShell window, run the experiment:

```powershell
python src/file1.py
```

Open http://127.0.0.1:5000 to view the experiment and its run artifacts.
