# Jupyter notebooks: NumPy & PyData stack

Short, runnable tutorials for NumPy, Pandas, Matplotlib, Seaborn, and scikit-learn—plus one notebook that ties them together. Use **conda** so versions stay compatible.

## Quick start

```bash
cd /path/to/jupyter-notebooks
conda env create -f environment.yml
conda activate pydata-tutorial
jupyter notebook
```

Launch any `.ipynb` from the notebook list below, or open **JupyterLab** if you install it separately (`conda install -c conda-forge jupyterlab`).

Environment name in [`environment.yml`](environment.yml): **`pydata-tutorial`**.

## How the libraries fit together

- **NumPy** provides homogeneous arrays; many libraries accept or return NumPy arrays under the hood.
- **pandas** builds **Series** and **DataFrame** tables on NumPy (and indexing ideas); ideal for labeled columns and grouping.
- **Matplotlib** is the foundational plotting library; plots are composed from **figures** and **axes**.
- **Seaborn** simplifies statistical plots and works well with **pandas** DataFrames (**`hue`** by column, tidy data).
- **scikit-learn** expects **numeric** tables (NumPy arrays, or pandas DataFrames passed where API allows); preprocessing and models share a **`fit` / `transform` / `predict`** pattern.**`Pipeline`** chains steps cleanly.

Suggested mental model: **pandas** for rectangular data → NumPy/sklearn arrays for modeling → Matplotlib/Seaborn to see structure and errors.

## Notebooks

| Notebook | Description |
|----------|-------------|
| [numpy-overview.ipynb](numpy-overview.ipynb) | ndarray, slicing, broadcasting, ufuncs, aggregations |
| [pandas-overview.ipynb](pandas-overview.ipynb) | Series/DataFrame, selection, groupby, merge, missing data |
| [matplotlib-overview.ipynb](matplotlib-overview.ipynb) | Figures and axes; line, scatter, histogram; subplots; saving figures |
| [seaborn-overview.ipynb](seaborn-overview.ipynb) | Relational & distribution plots on DataFrames; themes |
| [scikit-learn-overview.ipynb](scikit-learn-overview.ipynb) | Estimators, `Pipeline`, scaling, classification, cross-validation |
| [datascience-integration.ipynb](datascience-integration.ipynb) | One workflow: table → EDA with Seaborn → sklearn pipeline → confusion matrix |

## Suggested reading order

1. **NumPy**  
2. **Pandas**  
3. **Matplotlib**  
4. **Seaborn**  
5. **scikit-learn**  
6. **datascience-integration** (brings pieces together)

## Data in these notebooks

No CSV files are shipped in this repo by default—examples use in-memory CSV strings, Seaborn **`load_dataset`**, and **`sklearn.datasets`** so everything runs offline.

## Official documentation

- [NumPy User Guide](https://numpy.org/doc/stable/user/index.html)  
- [pandas documentation](https://pandas.pydata.org/docs/)  
- [matplotlib documentation](https://matplotlib.org/stable/index.html)  
- [Seaborn tutorial](https://seaborn.pydata.org/tutorial.html)  
- [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)  
