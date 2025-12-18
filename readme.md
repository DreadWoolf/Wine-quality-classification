# Assignment 1 — Wine Quality Classification

This repository contains the solution for Assignment 1, which focuses on
classifying wine quality using machine learning models.

---

## Files Included

- `assignment1_wine.ipynb` – Main Jupyter Notebook containing data analysis, models, and evaluation
- `requirements.txt` – Required Python packages
- `README.md` – Instructions for running the project

---

## Dataset

The dataset used in this assignment is the **Wine Quality Dataset** from the
UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/186/wine+quality

It contains physicochemical measurements of red and white wine samples,
along with quality ratings.

---

## How to Run

### 1. Dataset setup

Download the dataset from the link above and place the `wine+quality` folder
(containing `winequality-red.csv` and/or `winequality-white.csv`) in the same
directory as the notebook.

Alternatively, update the `folder_path` variable in the notebook to point to
the dataset location.

---

### 2. Create a Python environment (optional but recommended)

Example using Conda:

```bash
conda create -n wine_env python=3.11.9 -y
conda activate wine_env
```
## Install dependencies
```bash
pip install -r requirements.txt
```
## Run the notebook
```bash
jupyter notebook assignment1_wine.ipynb
```