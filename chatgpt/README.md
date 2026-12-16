# Diabetes workbook study

Use Python 3.12 and install the packages listed in requirements.txt. Keep the original Excel workbook in the data folder beside this folder. Open a terminal here and run this command. It uses Jupyter nbconvert to run the notebook and save its outputs.

```sh
PYTHONDONTWRITEBYTECODE=1 PYTHONWARNINGS=ignore python3 <<'PYTHON'
from pathlib import Path
import nbformat
from nbconvert.preprocessors import ExecutePreprocessor

file = Path("pima_work.ipynb")
book = nbformat.read(file, as_version=4)
ExecutePreprocessor(timeout=900, kernel_name="python3").preprocess(
    book, {"metadata": {"path": "."}}
)
nbformat.write(book, file)
PYTHON
```

The notebook keeps all the rows. Matching records stay together whenever the data is divided. The two test sets may share records. A separate part of each training set is kept for checking the curves and choosing which mistakes to show. Only the remaining training rows are used to try model settings.

The notebook records gaps before filling them from similar rows. The results are saved in results_summary.json and the pictures are saved in charts.

Specificity is the share of negative cases correctly identified. ROC AUC measures how well the scores rank positive cases above negative cases. The confusion charts show known outcomes down the side and model predictions along the bottom.
