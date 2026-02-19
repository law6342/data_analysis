# An analysis of Anscombe data

## Goal

Analyze data set and visualize it, and see what we want to do next with it.

## Implementation
-Need to analyze data in Anscombe_Quartet.tsc.
-First, look at the data and generate descriptive statistics.
-Second, create a Jupyter Light notebook in which you will generate plots.
-Propose the types of plots you would like to generate.
-Save this proposal to the end of this file and let me look at it.
-I will need to approve this plan and tell you to go ahead before we actually do anything. Please append the plan to the end of this file.

---

## Descriptive Statistics

All four datasets share nearly identical summary statistics — this is the famous property of Anscombe's Quartet.

| Dataset | x mean | x std | x min | x max | y mean | y std | y min | y max | Pearson r |
|---------|--------|-------|-------|-------|--------|-------|-------|-------|-----------|
| I       | 9.0000 | 3.3166 | 4 | 14 | 7.5009 | 2.0316 | 4.26 | 10.84 | 0.8164 |
| II      | 9.0000 | 3.3166 | 4 | 14 | 7.5009 | 2.0317 | 3.10 | 9.26  | 0.8162 |
| III     | 9.0000 | 3.3166 | 4 | 14 | 7.5000 | 2.0304 | 5.39 | 12.74 | 0.8163 |
| IV      | 9.0000 | 3.3166 | 8 | 19 | 7.5009 | 2.0306 | 5.25 | 12.50 | 0.8165 |

Despite having virtually identical means, standard deviations, and correlations, the four datasets have fundamentally different structures (as becomes visible in plots).

---

## Proposed Plots

### Plot 1: 2x2 Scatter Plot Grid with Regression Lines
The canonical Anscombe visualization. Each subplot shows x vs y for one dataset, with the fitted OLS regression line overlaid. This makes the core point of the quartet immediately visible: same line, completely different data patterns.
- Dataset I: roughly linear with moderate scatter
- Dataset II: clearly curved (quadratic) relationship
- Dataset III: perfectly linear with one outlier distorting the slope
- Dataset IV: vertical cluster at x=8 with a single high-leverage point at x=19

### Plot 2: Residual Plots (2x2 grid)
Residuals from the OLS regression line plotted against fitted values for each dataset. This is a standard regression diagnostic and reveals model misfit:
- Dataset I: residuals roughly random (good fit)
- Dataset II: residuals show a clear curve (non-linearity)
- Dataset III: one extreme outlier residual
- Dataset IV: all residuals near zero except one high-leverage point

### Plot 3: Side-by-Side Box Plots of x and y
Box plots comparing the distribution of x and y values across all four datasets on the same axes. Visually demonstrates that the summary statistics really are nearly identical, motivating why scatter plots are essential.

---

**Awaiting approval to create the Jupyter notebook and generate these plots.**

## Iteration 1
- Go ahead and execute plan
- Save it all in a Jupyter notebook that I can start in this VS code instance
- Explain how to start Jupityer notebook so I can validate results