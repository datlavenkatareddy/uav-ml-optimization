# UAV Material Optimization using Machine Learning

## Overview
This project explores how machine learning can approximate strength-to-weight tradeoffs in UAV materials.

Instead of brute-force simulations, a Random Forest model is used to predict performance based on:
- Material density
- Thickness
- Fiber strength

## Key Insight
The results indicate diminishing returns in performance as thickness increases, highlighting an optimal region rather than simply maximizing material usage.

## Tech Stack
- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib

## Output
![Graph](graph.png)

## Future Scope
- Use real-world composite datasets
- Apply optimization algorithms (Genetic Algorithms / Bayesian Optimization)
- Integrate simulation data