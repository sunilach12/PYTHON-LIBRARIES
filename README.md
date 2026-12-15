# 🐍 Python Libraries

My learning journey through Python's data libraries. Every topic is practiced in Jupyter notebooks with hands-on exercises, notes, and screenshots.

![Python](https://img.shields.io/badge/Python-3.x-blue)
![NumPy](https://img.shields.io/badge/NumPy-learning-013243)
![Pandas](https://img.shields.io/badge/Pandas-in%20progress-150458)
![Status](https://img.shields.io/badge/status-learning-brightgreen)

## 📌 Overview

This repository holds my notes, practice notebooks, and exercise solutions as I learn the core Python libraries for data analysis. It is organised by library, so each folder can be studied on its own.

## 🛠️ Libraries

| Library | Purpose | Status |
|---------|---------|--------|
| **NumPy** | Numerical computing and arrays | ✅ Completed |
| **Pandas** | Data analysis and manipulation | 🔄 In progress |
| **Matplotlib** | Data visualization and plotting | ⏳ Planned |

## 📂 Repository Structure

```
PYTHON LIBRARIES/
├── NUMPY/
│   ├── first.ipynb ... eighth.ipynb     # NumPy lessons, in order
│   └── *.png                            # Screenshots and diagrams
├── PANDAS/
│   └── Chapter 1/                       # Series
│       ├── Series Note.ipynb            # Concept notes
│       ├── Exercise 1,2.ipynb
│       ├── Exercise 3.ipynb
│       ├── Exercise 4.ipynb
│       ├── Exercise 5.ipynb
│       └── exercise6.ipynb
├── data/                                # Datasets (not in the repo, see below)
├── README.md
└── .gitignore
```

## 📘 What I've Covered

### NumPy
- Creating arrays and matrices
- Ones, zeros, and random arrays
- Indexing and slicing
- Arithmetic operations and broadcasting
- Aggregation on arrays and matrices

### Pandas
- **Chapter 1: Series**
  - Creating a Series and using a custom index
  - Reading CSV files with `read_csv` (`header=None`, `.squeeze()`)
  - Day-to-day changes with `diff()`
  - Boolean filtering with `abs()` and comparison operators
  - Counting values with `sum()` and `value_counts()`

## 💡 Example

Count how many times the temperature changes by more than 2 degrees from the previous day:

```python
import numpy as np
import pandas as pd

rng = np.random.default_rng(42)
days = ["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"] * 4   # 4 weeks
S = pd.Series(rng.normal(loc=20, scale=3, size=28), index=days)

change = S.diff()              # today minus yesterday
big = change.abs() > 2         # True where the swing is larger than 2

print("Days with change > 2 degrees:", big.sum())
print(big.value_counts())
```

## 🚀 Getting Started

### Prerequisites

Make sure Python is installed:

```bash
python --version
```

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
   cd YOUR-REPO
   ```

2. Create and activate a virtual environment (recommended):

   ```bash
   python -m venv myenv
   myenv\Scripts\activate        # Windows
   source myenv/bin/activate     # macOS / Linux
   ```

3. Install the libraries:

   ```bash
   pip install numpy pandas jupyter
   ```

4. Launch Jupyter and open any notebook:

   ```bash
   jupyter notebook
   ```

   Or open the folder in VS Code and run the notebooks there.

## 📊 Data

Datasets are **not included** because of their size. The Pandas exercises use the data from *Pandas Workout*:

1. Download <https://files.lerner.co.il/pandas-workout-data.zip>
2. Extract it into a folder named `data/` in the repository root.

Then load files like this:

```python
s = pd.read_csv("data/taxi-passenger-count.csv", header=None).squeeze("columns")
```

On Windows, write full paths as raw strings so backslashes are not treated as escape codes:

```python
s = pd.read_csv(r"F:\SUNIL\PYTHON LIBRARIES\data\taxi-passenger-count.csv", header=None)
```

## 🗺️ Roadmap

- [x] NumPy fundamentals
- [x] Pandas Chapter 1: Series
- [ ] Pandas: DataFrames
- [ ] Pandas: Cleaning and grouping data
- [ ] Matplotlib basics
- [ ] A small project combining all three

## 📚 Resources

- [NumPy documentation](https://numpy.org/doc/)
- [Pandas documentation](https://pandas.pydata.org/docs/)
- [*Pandas Workout* by Reuven Lerner](https://PandasWorkout.com/) (source of the Pandas exercises)

## 🙋 About

I'm learning Python and its data libraries step by step. Feedback and suggestions are welcome: open an issue or send a pull request.

⭐ If this repository helps you, consider giving it a star!