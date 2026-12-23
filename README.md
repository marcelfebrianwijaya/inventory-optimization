# Inventory Optimization under Uncertainty

A mixed-integer linear programming (MILP) model for multi-product inventory optimization under demand and supplier lead-time uncertainty.

The project aims to minimize expected total inventory costs while maintaining a minimum expected demand fulfillment rate.

## Project Overview

This project considers a single-warehouse inventory system managing multiple products supplied by different suppliers over a finite planning horizon.

The optimization model incorporates:
- Procurement costs
- Fixed ordering costs
- Inventory holding costs
- Lost-sales penalties
- Supplier capacity constraints
- Warehouse capacity constraints
- Uncertain demand and supplier lead times

Unmet demand is treated as lost sales rather than backorders.

## Problem Configuration

| Parameter | Value |
|---|---:|
| Products | 10 |
| Suppliers | 3 |
| Planning periods | 20 |
| Scenarios | 2 |
| Normal scenario probability | 70% |
| Adverse scenario probability | 30% |
| Minimum expected fill rate | 85% |
| Random seed | 42 |

## Methodology

The problem is formulated as a **two-stage stochastic MILP**.

**First-stage decisions**
- Order quantities
- Binary ordering decisions

These decisions are made before the uncertainty is realized.

**Second-stage decisions**
- Inventory levels
- Fulfilled demand
- Unmet demand

These decisions depend on the realized scenario.

The objective function minimizes expected total costs:

\[
\min \; \text{Procurement}+\text{Ordering}
+\mathbb{E}[\text{Holding}+\text{Lost Sales}]
\]

The model also enforces an aggregate expected demand fulfillment constraint of at least 85%.

For the complete mathematical formulation, see [`docs/mathematical_formulation.pdf`](docs/mathematical_formulation.pdf).

## Optimization Results

The model was solved using PySCIPOpt with SCIP.

| Metric | Result |
|---|---:|
| Solver status | Time limit |
| Objective value | 228,990.65 |
| Best bound | 228,045.47 |
| Relative gap | 0.41% |
| Runtime | 300 seconds |
| Expected demand | 3,035.80 |
| Expected fulfilled demand | 2,610.30 |
| Expected fill rate | 85.98% |

The obtained feasible solution satisfies the minimum expected fill rate requirement of 85%.

The solver reached the time limit with a relative gap of 0.41%. Therefore, optimality has not been proven.

### Optimization Performance

![Optimization Results](reports/figures/optimization_results.png)

### Expected Fill Rate by Product

![Product Fill Rate](reports/figures/product_fill_rate.png)

The fill rate constraint is imposed at the aggregate expected-demand level. Consequently, individual products may have fill rates below 85%.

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
│
├── notebooks/
│   └── Inventory_Optimization.ipynb
│
├── docs/
│   └── mathematical_formulation.pdf
│
├── reports/
│   └── figures/
│       ├── optimization_results.png
│       └── product_fill_rate.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/inventory-optimization.git
cd inventory-optimization
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

PySCIPOpt requires a compatible SCIP installation. Follow the official [PySCIPOpt installation guide](https://pyscipopt.readthedocs.io/).

### 3. Run the notebook

Open:

```text
notebooks/Inventory_Optimization.ipynb
```

Run the notebook cells sequentially to generate the data, formulate the optimization model, solve the problem, and analyze the results.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- PySCIPOpt
- SCIP Optimization Solver
- Mixed-Integer Linear Programming
- Stochastic Optimization

## Reproducibility

The project uses a fixed random seed (`42`) for data generation.

The datasets required by the optimization model are included in `data/raw/`. The notebook contains the data generation, model formulation, optimization, and result analysis procedures.

Solver results may vary depending on the SCIP version, computational environment, and solver configuration.

## Author

**Marcel Febrian Wijaya**

Industrial Engineering Student | Interested in Operations Research, Applied AI, and Supply Chain Optimization.

## License

This project is licensed under the MIT License.

## AI Assistance

AI tools were used to support debugging, documentation, and discussions during model development. The mathematical formulation, implementation, computational experiments, and interpretation of results were reviewed and validated by the author.
