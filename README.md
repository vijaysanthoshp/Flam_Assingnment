# Parametric Curve Parameter Fitting

## Problem

Given the parametric curve

```
x(t) = t*cos(θ) - e^(M|t|)*sin(0.3t)*sin(θ) + X
y(t) = 42 + t*sin(θ) + e^(M|t|)*sin(0.3t)*cos(θ)
```

with `θ ∈ (0°, 50°)`, `M ∈ (-0.05, 0.05)`, `X ∈ (0, 100)`, and `t ∈ (6, 60)`, find the true values
of `θ`, `M`, `X` given 1500 unordered `(x, y)` sample points (`xy_data.csv`).

## Result

```
θ = 30°  (0.523599 rad)
M = 0.03
X = 55
```

Final nonlinear least-squares residual cost: ≈ 9.1e-9 (effectively zero across all 1500 points).

## Desmos / LaTeX submission string

```
\left(t*\cos(0.5236)-e^{0.03\left|t\right|}\cdot\sin(0.3t)\sin(0.5236)+55,42+t*\sin(0.5236)+e^{0.03\left|t\right|}\cdot\sin(0.3t)\cos(0.5236)\right)
```

Domain: `6 ≤ t ≤ 60`

**Live graph (verified against `xy_data.csv`):** https://www.desmos.com/calculator/ojka08xkmy

The plotted curve matches the shape of the provided data exactly — starting near `(60, 46)`,
plateauing around `(80, 57–58)`, peaking near `(95, 70)`, and settling near `(110, 68)`.

## Approach (full detail in `solution.ipynb`)

1. Recognized the equations describe a base curve `(t, e^(M|t|)sin(0.3t))` rotated by `θ` and
   translated by `(X, 42)`.
2. Confirmed the 1500 rows in `xy_data.csv` are shuffled (not ordered by `t`), via consecutive-row
   distance analysis.
3. Recovered an approximate ordering by sorting on `x` (curve is monotonic in `x`) and assuming
   uniform sampling in `t` over `(6, 60)`.
4. Estimated `θ` from the slopes of linear regressions of `x` and `y` against the assumed `t`
   (the oscillating term mostly averages out of a straight-line fit).
5. Verified the estimate by inverting the rotation/translation on the raw data and checking that
   the result collapsed onto a single smooth curve.
6. Fit `M` on that curve; diagnosed a residual pattern (growing error at large `t`) as leftover
   error in `θ`, using a small-angle perturbation argument.
7. Refined `θ`, `M`, `X` jointly via nonlinear least squares (`scipy.optimize.least_squares`)
   directly against the raw `(x, y)` data, using the rough estimates as the initial guess.
8. Verified the final fit visually in both the untransformed `(u, v)` space and the original
   `(x, y)` space — exact match.

## Files

- `solution.ipynb` — full step-by-step notebook with markdown explanations and code.
- `xy_data.csv` — the provided dataset.
- `requirements.txt` — Python dependencies (numpy, pandas, matplotlib, scipy).

## Setup

```bash
pip install -r requirements.txt
jupyter notebook solution.ipynb
```

## Mapping to Assessment Criteria

| Criterion (from assignment) | Where it's covered |
|---|---|
| L1 distance between expected and predicted curve | Final `θ, M, X` reproduce the data with a fitted residual cost of ≈9.1e-9; verified visually via overlay in `solution.ipynb` (Steps 12–13) and independently in the Desmos graph linked above |
| Explanation of complete process and steps followed | `solution.ipynb` — markdown cell before every code cell explaining the reasoning; summarized in the "Approach" section above |
| Submitted code / GitHub repo | This repository — `solution.ipynb` + `xy_data.csv` + this README |
| Required result: value of unknown variables, in LaTeX or via Desmos, in the README | `θ = 30°, M = 0.03, X = 55`, LaTeX string, and live Desmos link — all above |
