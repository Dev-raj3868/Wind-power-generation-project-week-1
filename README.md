# Wind Power Generation Forecasting — Week 1

The first stage of a wind-power generation forecasting project. The repository contains multiple CSV data files and a text brief describing the forecasting task.

## Project contents

Wind-power dataset files in CSV format; project/task notes; initial data exploration and preparation material. Data definitions, units and time coverage should be verified from the source files before modelling.

## Technology and data

CSV datasets; data analysis/forecasting project materials.

## Running the analysis

1. Clone the repository and inspect the notebook or task notes.
2. Create and activate a Python virtual environment.
3. Install Jupyter and the packages imported by the notebook (the repository does not currently provide a verified dependency lock/requirements file).
4. Open the `.ipynb` file in Jupyter or VS Code. For the week-two `.txt` export, inspect the contents first; it may require conversion before opening as a notebook.

```bash
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows: .venv\\Scripts\\activate
python -m pip install jupyter pandas numpy scikit-learn matplotlib
jupyter notebook
```

## Reproducibility notes

- Keep original datasets unchanged and document any cleaning or feature-engineering steps.
- Record package versions, random seeds, train/test splits and evaluation metrics when adding model results.
- Do not claim forecasting accuracy unless it is measured and reproducible from the notebook.

## License

All rights are reserved. See [LICENSE](./LICENSE) for viewing and evaluation restrictions.

## Author

**Dev Raj** · [GitHub](https://github.com/Dev-raj3868)
