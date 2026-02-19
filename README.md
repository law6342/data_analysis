# Anscombe's Quartet — Data Analysis

An exploratory analysis of [Anscombe's Quartet](https://en.wikipedia.org/wiki/Anscombe%27s_quartet), a classic dataset constructed by statistician Francis Anscombe in 1973 to demonstrate the importance of visualizing data before drawing conclusions from summary statistics.

---

## What is Anscombe's Quartet?

The quartet consists of four datasets (I, II, III, IV), each containing 11 (x, y) pairs. Despite having nearly identical descriptive statistics, the four datasets have completely different structures:

| Dataset | Structure |
|---------|-----------|
| I   | Linear relationship with typical random scatter — OLS regression is a good fit |
| II  | Curved (quadratic) relationship — OLS misses the non-linearity entirely |
| III | Linear relationship with one high-y outlier that pulls the regression slope |
| IV  | 10 points clustered at x=8; one high-leverage point at x=19 drives the entire correlation |

All four share virtually identical summary statistics:

| Statistic | Value (all datasets) |
|-----------|----------------------|
| x mean | 9.0000 |
| x std  | 3.3166 |
| y mean | ~7.50 |
| y std  | ~2.03 |
| Pearson r | ~0.816 |
| OLS line | y = 0.50x + 3.00 |

**Key takeaway:** Summary statistics alone can be deeply misleading. Always plot your data.

---

## Repository Contents

| File | Description |
|------|-------------|
| `anscombe_quartet.tsv` | Source data — tab-separated, columns: `dataset`, `x`, `y` |
| `anscombe_analysis.ipynb` | Jupyter notebook with full analysis and all plots |
| `plot1_scatter_regression.png` | 2×2 scatter plots with OLS regression lines |
| `plot2_residuals.png` | 2×2 residual plots (observed minus fitted) |
| `plot3_boxplots.png` | Side-by-side box plots of x and y distributions |
| `PLAN.md` | Original analysis plan and iteration notes |

---

## Plots

### Plot 1 — Scatter Plots with Regression Lines
![Scatter plots](plot1_scatter_regression.png)

Each panel shows one dataset with its data points and the identical OLS regression line (`y = 0.50x + 3.00`). The line fits all four datasets by the numbers — yet visually the four patterns could not be more different.

### Plot 2 — Residual Plots
![Residual plots](plot2_residuals.png)

Residuals (observed y minus predicted y) plotted against fitted values. A well-fitting linear model produces random scatter around zero. These plots expose each dataset's specific problem:
- **I**: Roughly random — linear model is appropriate
- **II**: Clear U-shape — the relationship is non-linear
- **III**: One extreme outlier residual distorting the fit
- **IV**: All residuals collapse to a single fitted value except the one high-leverage point

### Plot 3 — Box Plots
![Box plots](plot3_boxplots.png)

Distributions of x and y across all four datasets. The near-identical boxes and medians confirm that no amount of summary statistics would alert you to the structural differences visible in the scatter plots.

---

## Running the Notebook

### Prerequisites

Python 3 with the following packages:

```bash
pip install pandas matplotlib numpy scipy
```

### Open in VS Code

1. Open the repository folder in VS Code
2. Click `anscombe_analysis.ipynb` in the Explorer panel
3. Select the **Python 3** kernel when prompted
4. Click **Run All** in the notebook toolbar (or `Ctrl+Shift+P` → "Notebook: Run All Cells")

### Run from the terminal

```bash
jupyter lab
# then open anscombe_analysis.ipynb in the browser
```

or to re-execute and save outputs non-interactively:

```bash
jupyter nbconvert --to notebook --execute anscombe_analysis.ipynb --output anscombe_analysis.ipynb
```

---

## References

- Anscombe, F. J. (1973). *Graphs in Statistical Analysis*. The American Statistician, 27(1), 17–21.
- [Wikipedia — Anscombe's Quartet](https://en.wikipedia.org/wiki/Anscombe%27s_quartet)
