# Stochastic Inventory Optimization

A Python-based stochastic inventory optimization project using Mixed-Integer Linear Programming (MILP) to minimize expected inventory costs under uncertain demand and supplier lead times.

## Project Overview

This project develops a multi-product, multi-period stochastic inventory optimization model to determine optimal replenishment decisions under demand and lead-time uncertainty.

The model considers two operating scenarios (Normal and Adverse) and minimizes expected total costs while maintaining a minimum expected fill rate.

## Problem Configuration

| Parameter | Value |
|---|---:|
| Products | 10 |
| Suppliers | 3 |
| Planning Horizon | 20 periods |
| Demand Scenarios | 2 |
| Normal Scenario Probability | 70% |
| Adverse Scenario Probability | 30% |
| Minimum Expected Fill Rate | 85% |

## Methodology

The optimization model is formulated as a two-stage stochastic MILP.

Key components include:
- Scenario-independent ordering decisions.
- Scenario-dependent inventory and demand fulfillment decisions.
- Supplier capacity constraints.
- Warehouse capacity constraints.
- Minimum order quantity requirements.
- Expected fill rate constraint.
- Purchasing, ordering, holding, and shortage costs.

The model uses PySCIPOpt with SCIP as the optimization solver.

## Optimization Results

| Metric | Result |
|---|---:|
| Objective Value | 228,990.65 |
| Best Bound | 228,045.47 |
| Optimality Gap | 0.41% |
| Runtime | 300 seconds |
| Expected Fill Rate | 85.98% |
| Minimum Required Fill Rate | 85% |

The solver found a feasible solution within the time limit, achieving an optimality gap of 0.41%. Optimality was not proven.

## Visualizations

### Optimization Results

### Product-Level Fill Rate

## Project Structure

```text
inventory-optimization/
├── data/
│   └── raw/
│       ├── products.csv
│       ├── suppliers.csv
│       ├── demand.csv
│       ├── lead_times.csv
│       ├── scenarios.csv
│       └── instance_parameters.csv
├── notebooks/
│   └── Inventory_Optimization.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

PySCIPOpt also requires a working SCIP installation.

## Reproducibility

- Random seed: 42
- Synthetic datasets are included in `data/raw/`.
- The complete implementation and analysis are provided in the Jupyter notebook.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- PySCIPOpt
- SCIP

## Author

Marcel Febrian Wijaya

## AI Assistance

AI tools were used as supporting tools during project development, particularly for:
- Assisting with code debugging and troubleshooting.
- Supporting the development and refinement of project documentation.
- Discussing mathematical formulation and optimization modeling concepts.
- Improving code readability and implementation efficiency.

All modeling decisions, code execution, optimization experiments, and result evaluations were reviewed and validated by the author.
