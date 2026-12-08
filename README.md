# Monte Carlo Integration

Three integrals estimated by Monte Carlo sampling and compared with SciPy's numerical integration (`quad`).

## Notebooks
| Notebook | Integral | Method |
|---|---|---|
| [`part1/q1.ipynb`](part1/q1.ipynb) | ∫₀² √(sin²x + 1) dx | Hit-or-miss ("darts") in a 2 × 2 rectangle |
| [`part2/q2.ipynb`](part2/q2.ipynb) | ∫₂³ x³ dx | Hit-or-miss in a 1 × 27 rectangle |
| [`part3/q3.ipynb`](part3/q3.ipynb) | ∫₂³ cos(x²) dx | Average of sampled function values |

Each notebook:
1. Plots the function.
2. Defines the Monte Carlo estimator.
3. Runs it 1,000 times with 10,000 samples each and reports the mean and standard deviation.
4. Computes the reference value with `quad`.
5. Reports the percentage error.

## Saved results
| Part | Monte Carlo mean | Std. dev. | `quad` | Error |
|---|---|---|---|---|
| 1 | 2.50761 | 0.01879 | 2.50798 | 0.015% |
| 2 | not saved (run the notebook) | | | |
| 3 | 0.55999 | 0.00301 | 0.24140 | 132% |

**Known issue in part 3:** the estimator subtracts the negative samples from the positive ones, which computes ∫|cos(x²)| dx instead of the signed integral. That is why its error is large. Averaging all sampled values directly would give the signed integral.

## Run
```bash
pip install numpy matplotlib scipy jupyter
jupyter notebook
```
