# GKDF-HSI Project

This project implements the **Graph-Knowledge Distillation Few-Shot Hyperspectral Classification (GKDF-HSI)** framework.

## Project Structure

- `src/` : Source code for models and training pipeline
- `dataset/` : Contains synthetic dataset (1000 samples) and dataset description
- `notebooks/` : Jupyter notebooks for experiments
- `requirements.txt` : Python dependencies

## How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Explore dataset:

```python
import pandas as pd
df = pd.read_csv("dataset/hyperspectral_dataset.csv")
print(df.head())
```

3. Implement and run models inside `src/`.

## Dataset

Synthetic dataset with 1000 samples, 30 spectral bands, and 5 classes.
