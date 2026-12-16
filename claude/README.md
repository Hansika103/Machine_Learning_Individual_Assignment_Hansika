# Diabetes workbook study

Install the packages in requirements.txt using Python 3.12. Put the Excel workbook in the data folder beside this one. Run the following in a terminal opened here. Jupyter nbconvert runs the notebook and saves the results.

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

Every row from the spreadsheet stays in the study, with duplicate profiles grouped together whenever records are split into training, tuning check, and final test sets. A separate subset of the training pool is held back to draw convergence curves and pick which error summary to inspect, leaving the remaining training groups for searching model settings.

The notebook counts the original missing words before turning them into gaps. It marks the gaps before filling them from similar rows. Open results_summary.json for the numbers and the charts folder for the pictures.

Specificity tells you how often healthy negative patients are classified accurately, whereas ROC AUC tracks how cleanly predicted scores separate diabetic cases from non diabetic cases across thresholds. In each confusion chart, true labels run vertically down the left axis and predicted classes sit horizontally across the bottom.
