# 🔬 Breast Cancer Wisconsin — Statistical Analysis

> A complete, from-scratch statistical analysis pipeline on the Breast Cancer Wisconsin Diagnostic dataset — no ML libraries, just Python done right.

---

## 📌 Overview

This project performs an end-to-end statistical analysis of the [Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)) dataset using **pure Python and pandas**. Every computation — mean, median, mode, min, max — is implemented three ways (manual loop, `functools.reduce`, and pandas) and cross-validated to ensure correctness.

The project is structured as a clean **Jupyter Notebook** with nine modular sections, each clearly documented and independently executable.

---

## 📂 Project Structure

```
breast-cancer-analysis/
│
├── breast_cancer_analysis.ipynb     # Main notebook (9 sections)
├── breast_cancer_analysis_report.txt  # Auto-generated analysis report
├── data.csv                         # Breast Cancer Wisconsin dataset
└── README.md
```

---

## 📊 Dataset

| Attribute | Detail |
|---|---|
| Source | UCI Machine Learning Repository |
| Samples | 569 |
| Malignant (M) | 212 (37.3%) |
| Benign (B) | 357 (62.7%) |
| Features | 30 real-valued numeric features |
| Missing values | None |

Features describe cell nucleus properties — radius, texture, perimeter, area, smoothness, compactness, concavity, symmetry, and fractal dimension — each as mean, standard error, and worst value.

---

## 🧱 Notebook Sections

| # | Section | What it does |
|---|---|---|
| 1 | **File Handling** | Loads CSV with layered `try-except` — `FileNotFoundError`, `PermissionError`, `EmptyDataError` |
| 2 | **Data Exploration** | `head`, `tail`, `info` + for-loop with relational operators (`>`, `or`) |
| 3 | **Missing Values** | NaN detection via `val != val` identity; manual column-mean imputation |
| 4 | **Feature Engineering** | Creates `Worst_Area_Mean`, `Radius_Texture_Index`, `MalignancyRiskScore` |
| 5 | **Bitwise Checks** | Flags samples using `&` and `\|` on boolean Series; verified with for-loop |
| 6 | **Reduce Aggregation** | Custom mean & median via `functools.reduce`; cross-validated against pandas |
| 7 | **Recursive Fractal** | Recursive `log(P)/log(A)` approximation with accumulator pattern |
| 8 | **Statistics** | Mean, median, mode, min, max — manual + recursive + pandas, grouped by diagnosis |
| 9 | **Report Generation** | Writes structured `.txt` report to disk inside `try-except` |

---

## ✨ Key Results

### Malignant vs Benign — the core finding

| Feature | Benign Mean | Malignant Mean | Difference |
|---|---|---|---|
| `radius_mean` | 12.15 | 17.46 | **+43.8%** |
| `area_mean` | 462.79 | 978.38 | **+111.4%** |
| `compactness_mean` | 0.080 | 0.145 | **+81.3%** |
| `concavity_mean` | 0.046 | 0.161 | **+248.8%** |

### Other findings

- **173 samples** have `radius_mean > 15` OR `area_mean > 700`
- **177 samples** exceed the dataset mean on *both* `radius_mean` and `area_worst`
- `MalignancyRiskScore` distribution: MINIMAL 45% · LOW 22.5% · VERY HIGH 13.5% · HIGH 10.5% · MODERATE 8.4%
- All three computation methods (loop / reduce / pandas) agree to **6 decimal places**

---

## ⚙️ Installation & Usage

```bash
# Clone the repository
git clone https://github.com/your-username/breast-cancer-analysis.git
cd breast-cancer-analysis

# Install dependencies
pip install pandas jupyter

# Launch the notebook
jupyter notebook breast_cancer_analysis.ipynb
```

Run all cells top-to-bottom. The report file is auto-generated on the final cell.

---

## 🐍 Core Python Concepts Demonstrated

```python
# NaN-safe manual mean — no library calls
for val in df[column]:
    if not (val != val):   # NaN != NaN is True in Python
        total += val

# functools.reduce for mean
total, count = reduce(lambda acc, x: (acc[0]+x, acc[1]+1), values, (0.0, 0))

# Bitwise operators on boolean Series (not logical and/or)
both_above = df[(df['radius_mean'] > r_mean) & (df['area_worst'] > aw_mean)]

# Recursive accumulator pattern
def approximate_fractal_dimension(perimeters, areas, index, accumulator):
    if index == len(perimeters):
        return accumulator / len(perimeters)
    fd = math.log(perimeters[index]) / math.log(areas[index])
    return approximate_fractal_dimension(perimeters, areas, index+1, accumulator+fd)
```

---

## 📄 Output Report

Running the notebook generates `breast_cancer_analysis_report.txt` with eight sections:

1. Dataset columns (all 35 including engineered features)
2. Missing value summary
3. Engineered feature statistics
4. Key feature statistics — manual vs pandas
5. Statistics grouped by diagnosis (M / B)
6. Reduce cross-validation results
7. MalignancyRiskScore distribution
8. Radius-above-mean flagging summary

---

## 🛠️ Requirements

- Python 3.10+
- pandas
- jupyter

No scikit-learn. No ML. Just statistics and Python.

---

## 📚 Course

**CSE 205 – Hands On With Python**  
SRM University, AP · November 2025  
Faculty: Dr. Dipankar Kundu

---

## 👤 Author

**Pavan C Raidu** — AP24110010916

---

*Dataset source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)) — Wolberg, Street & Mangasarian, 1995.*
