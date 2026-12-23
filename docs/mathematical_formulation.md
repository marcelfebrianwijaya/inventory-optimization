# Mathematical Formulation

## 1. Problem Description

This project considers a multi-product, multi-period inventory optimization problem under demand and supplier lead-time uncertainty.

A single warehouse manages multiple products (SKUs) supplied by different suppliers over a finite planning horizon. The objective is to minimize the expected total inventory-related cost while maintaining a minimum expected demand fulfillment rate.

The model considers the following cost components:

- **Procurement cost:** Variable cost of purchasing products.
- **Ordering cost:** Fixed cost incurred whenever an order is placed.
- **Holding cost:** Cost of storing inventory over time.
- **Lost-sales penalty:** Penalty associated with unmet customer demand.

The optimization model is formulated as a two-stage stochastic mixed-integer linear programming (MILP) model.

First-stage decisions determine the order quantities before uncertainty is revealed. Second-stage variables represent scenario-dependent inventory levels and demand fulfillment.

## 2. Model Assumptions

The model is based on the following assumptions:

1. A single warehouse manages multiple products.
2. Each product is assigned to one primary supplier.
3. Demand and supplier lead times are uncertain.
4. Order quantities are determined before the uncertainty is revealed and remain identical across all scenarios.
5. Inventory levels and demand fulfillment may differ across scenarios.
6. Unmet demand is treated as lost sales rather than backorders.
7. Orders cannot be cancelled once placed.
8. No outstanding orders exist at the beginning of the planning horizon.
9. Only orders guaranteed to arrive within the planning horizon are considered.
10. Warehouse capacity is constrained by end-of-period inventory.

## 3. Sets and Indices

| Symbol | Description |
|---|---|
| \(i \in I\) | Set of products (SKUs) |
| \(j \in J\) | Set of suppliers |
| \(t \in T\) | Set of planning periods |
| \(s \in S\) | Set of uncertainty scenarios |
| \(I_j\) | Set of products assigned to supplier \(j\) |

The planning horizon consists of \(H\) periods, where \(T = \{1,2,\ldots,H\}\).

## 4. Parameters

### 4.1 Cost Parameters

| Parameter | Description |
|---|---|
| \(c_i\) | Unit procurement cost of product \(i\) |
| \(K_i\) | Fixed ordering cost for product \(i\) |
| \(h_i\) | Unit inventory holding cost per period |
| \(p_i\) | Unit penalty for unmet demand |

### 4.2 Inventory and Capacity Parameters

| Parameter | Description |
|---|---|
| \(I_{i0}\) | Initial inventory of product \(i\) |
| \(MOQ_i\) | Minimum order quantity of product \(i\) |
| \(M_i\) | Valid upper bound on the order quantity of product \(i\) |
| \(v_i\) | Warehouse storage volume per unit of product \(i\) |
| \(b_i\) | Supplier capacity consumption per unit of product \(i\) |
| \(C_j\) | Procurement capacity of supplier \(j\) per period |
| \(W\) | Total warehouse storage capacity |

### 4.3 Stochastic Parameters

| Parameter | Description |
|---|---|
| \(d_{its}\) | Demand for product \(i\) in period \(t\) under scenario \(s\) |
| \(L_{i\tau s}\) | Lead time of an order for product \(i\), placed in period \(\tau\), under scenario \(s\) |
| \(a_{i\tau ts}\) | Binary parameter equal to 1 if an order placed in period \(\tau\) arrives in period \(t\) under scenario \(s\), and 0 otherwise |
| \(\pi_s\) | Probability of scenario \(s\) |
| \(\alpha\) | Minimum expected aggregate demand fulfillment rate |

Scenario probabilities satisfy:

\[
\sum_{s\in S}\pi_s=1
\]

The arrival indicator is defined as:

\[
a_{i\tau ts}=
\begin{cases}
1, & t=\tau+L_{i\tau s}\\
0, & \text{otherwise}
\end{cases}
\]

Let \(\overline{L}_i\) denote the maximum possible lead time of product \(i\). To ensure that every order arrives within the planning horizon, the eligible ordering periods are:

\[
T_i^{ord}=
\{t\in T:t+\overline{L}_i\leq H\}
\]

## 5. Decision Variables

### 5.1 First-Stage Decision Variables

| Variable | Description |
|---|---|
| \(q_{it}\) | Order quantity of product \(i\) in period \(t\) |
| \(y_{it}\) | Binary variable equal to 1 if an order is placed for product \(i\) in period \(t\) |

### 5.2 Second-Stage Variables

| Variable | Description |
|---|---|
| \(I_{its}\) | Ending inventory of product \(i\) in period \(t\) under scenario \(s\) |
| \(x_{its}\) | Quantity of demand fulfilled for product \(i\) in period \(t\) under scenario \(s\) |
| \(u_{its}\) | Unmet demand (lost sales) for product \(i\) in period \(t\) under scenario \(s\) |
| \(z_{its}\) | Binary variable used to enforce the demand fulfillment logic |

## 6. Mathematical Formulation

### 6.1 Objective Function

The objective is to minimize the total expected cost, consisting of procurement costs, fixed ordering costs, inventory holding costs, and lost-sales penalties.

\[
\begin{aligned}
\min Z ={}&
\sum_{i\in I}\sum_{t\in T_i^{ord}}
(c_iq_{it}+K_iy_{it})\\
&+\sum_{s\in S}\pi_s
\sum_{i\in I}\sum_{t\in T}
(h_iI_{its}+p_iu_{its})
\end{aligned}
\]

### 6.2 Inventory Availability

The inventory available before satisfying demand is defined as:

\[
B_{its}=I_{i,t-1,s}+A_{its}
\]

where \(A_{its}\) represents the total quantity of product \(i\) arriving in period \(t\) under scenario \(s\):

\[
A_{its}=
\sum_{\substack{\tau\in T_i^{ord}\\\tau\leq t}}
a_{i\tau ts}q_{i\tau}
\]

### 6.3 Inventory Balance

Ending inventory is determined by subtracting fulfilled demand from available inventory:

\[
I_{its}=B_{its}-x_{its}
\]

Initial inventory is defined as:

\[
I_{i0s}=I_{i0}
\qquad \forall i\in I,\ s\in S
\]

### 6.4 Demand Fulfillment

Demand must be either fulfilled or recorded as lost sales:

\[
x_{its}+u_{its}=d_{its}
\]

To ensure that demand is fulfilled whenever inventory is available, the following constraints enforce:

\[
x_{its}=\min(d_{its},B_{its})
\]

A linearized formulation is:

\[
x_{its}\leq d_{its}
\]

\[
x_{its}\leq B_{its}
\]

\[
x_{its}\geq d_{its}-M_i z_{its}
\]

\[
x_{its}\geq B_{its}-M_i(1-z_{its})
\]

The binary variable \(z_{its}\) selects the applicable branch:

\[
d_{its}-B_{its}\leq M_i z_{its}
\]

\[
B_{its}-d_{its}\leq M_i(1-z_{its})
\]

Here, \(M_i\) must be sufficiently large to cover the valid range of inventory and demand. A tighter valid bound should be used whenever possible.

### 6.5 Ordering Constraints

The order quantity is linked to the binary ordering decision:

\[
q_{it}\leq M_i y_{it}
\]

\[
q_{it}\geq MOQ_i y_{it}
\]

These constraints ensure that an order is placed only when the binary variable is activated and that every order satisfies the minimum order quantity.

### 6.6 Supplier Capacity Constraints

The total procurement capacity used by products assigned to supplier \(j\) cannot exceed its available capacity in each period:

\[
\sum_{i\in I_j}b_iq_{it}\leq C_j
\qquad \forall j\in J,\ t\in T
\]

### 6.7 Warehouse Capacity Constraints

The total storage volume of ending inventory cannot exceed warehouse capacity:

\[
\sum_{i\in I}v_iI_{its}\leq W
\qquad \forall t\in T,\ s\in S
\]

### 6.8 Expected Demand Fulfillment Rate

The model must satisfy a minimum expected aggregate demand fulfillment rate:

\[
\sum_{s\in S}\pi_s
\sum_{i\in I}\sum_{t\in T}x_{its}
\geq
\alpha
\sum_{s\in S}\pi_s
\sum_{i\in I}\sum_{t\in T}d_{its}
\]

This constraint ensures that the expected proportion of fulfilled demand is at least \(\alpha\).

### 6.9 Variable Domains

\[
q_{it}\in\mathbb{Z}_{\geq0}
\]

\[
y_{it}\in\{0,1\}
\]

\[
I_{its},x_{its},u_{its}\in\mathbb{Z}_{\geq0}
\]

\[
z_{its}\in\{0,1\}
\]

For periods outside the eligible ordering horizon:

\[
q_{it}=y_{it}=0
\qquad \forall t\notin T_i^{ord}
\]

## 7. Scenario Generation

Uncertainty is represented through a finite set of scenarios, each describing a complete trajectory of demand and supplier lead times across the planning horizon.

Demand scenarios can be generated using a Poisson distribution:

\[
d_{its}\sim\operatorname{Poisson}(\lambda_{it})
\]

where \(\lambda_{it}\) represents the expected demand of product \(i\) in period \(t\), potentially incorporating product-specific demand patterns and seasonality.

Supplier lead times can be generated using discrete probability distributions based on possible delivery durations.

Each scenario represents one possible realization of demand and lead-time uncertainty over the entire planning horizon. Scenario probabilities are assigned such that:

\[
\sum_{s\in S}\pi_s=1
\]

The generated scenarios and their probabilities are treated as fixed inputs when solving the stochastic optimization model.

## 8. Model Classification

The proposed formulation is a two-stage stochastic mixed-integer linear programming model.

The first-stage decisions consist of order quantities and ordering indicators, which are determined before uncertainty is revealed.

The second-stage variables represent scenario-dependent inventory levels, fulfilled demand, and lost sales.

Importantly, the ordering decisions are identical across all scenarios. This represents a static ordering plan rather than an adaptive replenishment policy.

## 9. Model Limitations

The current formulation has several simplifying assumptions:

- A single warehouse is considered.
- Each product is assigned to one primary supplier.
- Backorders are not allowed.
- Order cancellations and expedited deliveries are not considered.
- Initial outstanding purchase orders are excluded.
- Adaptive ordering decisions based on observed demand are not considered.
- Only orders guaranteed to arrive within the planning horizon are included.
- Warehouse capacity is evaluated at the end of each period.

These assumptions define the scope of the initial optimization model and may be extended in future versions.
