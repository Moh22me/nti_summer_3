# NTI Summer Training, Session 3

Practice work from session 3 of the NTI summer training: two Google Colab notebooks on NumPy and Pandas, plus a small script used to rehearse Git branching and merging.

## Contents

| File | What it covers |
| --- | --- |
| `Numpy.ipynb` | 43 cells: lists vs arrays, indexing and slicing, 1D/2D/3D arrays and `ndim`, `full` / `zeros` / `ones` / `empty` / `arange` / `linspace`, `nan` and `inf`, `isnan` / `isinf`, ufuncs (`sqrt`, `log10`, `exp`, `sin`, `cos`, `tan`), broadcasting and arithmetic, `append` |
| `Pandas.ipynb` | 46 cells: `Series`, `DataFrame`, loading a CSV, sorting and describing, editing columns, filtering rows |
| `app.py` | Git practice file: a two-line function changed on a branch and merged back, used to rehearse branch, merge and conflict handling |
| `req.txt` | Pinned versions: `numpy==1.26.4`, `pandas==2.2.1` |

## Running the notebooks

Each notebook has an **Open in Colab** badge in its first cell, which runs it without a local setup.

Locally:

```bash
pip install -r req.txt
jupyter lab
```

## Notes

- `Pandas.ipynb` loads its CSV from `/content/`, which is Colab's working directory. Outside Colab, change that path to wherever the file sits.
- `.venv/` is ignored by git. Create your own environment before installing the requirements.

## العربية

مذاكرة الجلسة الثالثة من تدريب NTI: نوتان على NumPy وPandas يغطيان المصفوفات والفهرسة والعمليات الحسابية في NumPy، وSeries وDataFrame وقراءة الملفات والفرز والتصفية في Pandas، مع ملف صغير لتدريب إنشاء الفروع ودمجها في Git.

```bash
pip install -r req.txt
jupyter lab
```
