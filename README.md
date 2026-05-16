#  PT: Output Analysis — Supermarket Checkout Simulation

A simulation and statistical analysis project that models customer wait times at a supermarket checkout using an **M/M/c queueing model**. The goal is to help store managers make data-driven staffing decisions by answering: *How long does a customer wait in line on average?*

---

##  Problem Statement

A supermarket has `c` cashier lanes open. Customers arrive randomly, and each cashier takes a random amount of time to serve them. This notebook simulates an 8-hour shift across multiple "days" and applies output analysis techniques to estimate realistic average wait times with statistical confidence.

---

##  Model Overview

| Parameter | Value | Description |
|---|---|---|
| `LAMBDA` (λ) | 8.0 | Customer arrival rate (per minute) |
| `MU` (μ) | 3.0 | Service rate per cashier (per minute) |
| `CASHIERS` (c) | 3 | Number of open lanes |
| `SIM_TIME` | 480 min | Shift length (8 hours) |
| `REPLICATIONS` | 8 | Number of simulated days |
| `NUM_BATCHES` | 10 | Batches for batch means method |
| `WELCH_WINDOW` | 8 | Smoothing window for Welch's method |

**Traffic Intensity:** ρ = λ / (μ × c) — measures how busy cashiers are. If ρ ≥ 1, queues grow indefinitely.

---

##  Notebook Structure

### Step 1 — Load Libraries & Set Chart Style
Imports `numpy`, `matplotlib`, and `scipy`. Applies a dark theme for presentation-ready charts.

### Step 2 — Set Simulation Parameters
Defines the supermarket settings and computes traffic intensity (ρ) with warnings for high or unstable utilization.

### Step 3 — Run the Simulation
Implements the M/M/c queue logic. Each "day" is one replication using a different random seed. The simulation tracks every customer's arrival time and wait time.

### Step 4 — Time Series Analysis
Plots wait times per customer across all 8 days to visualize the transient (startup) phase vs. steady-state behavior.

### Step 5 — Welch's Method (Warm-Up Detection)
Identifies and removes the unrealistic warm-up period (empty store at opening) by:
1. Averaging wait times across replications at each customer index
2. Smoothing with a moving average
3. Detecting where the curve stabilizes (within 5% of the steady-state mean)

### Step 6 — Replication / Deletion Method
Computes a **95% Confidence Interval** for the average wait time using post-warmup means from all 8 replications. Uses a t-distribution to account for the small sample size.

### Step 7 — Batch Means Method
Estimates a CI from a single day's data by splitting it into 10 equal batches, computing the mean of each, and treating those as independent observations.

### Step 8 — Histogram & Box Plot
Visualizes the full distribution of wait times across all days — median, spread, and outliers — to understand worst-case scenarios alongside the average.

### Step 9 — Final Summary & Business Recommendation
Prints a consolidated summary of all results and generates a staffing recommendation based on the estimated wait times and utilization rate.

---

##  Output Analysis Methods

| Method | Purpose |
|---|---|
| Time Series | Spot the transient startup phase |
| Welch's Method | Determine and discard the warm-up period |
| Replication / Deletion | CI from multiple simulation runs |
| Batch Means | CI from a single long run |
| Histogram & Box Plot | Understand the wait time distribution |

---

##  Getting Started

### Requirements

```bash
pip install numpy matplotlib scipy
```

### Run the Notebook

```bash
jupyter notebook PT_OutputAnalysis_Supermarket.ipynb
```

### Customize the Simulation

Edit the parameters in **Step 2** to test different scenarios:

```python
LAMBDA       = 8.0    # Increase for busier stores
MU           = 3.0    # Increase for faster cashiers
CASHIERS     = 3      # Add lanes to reduce wait times
SIM_TIME     = 480    # Adjust for different shift lengths
REPLICATIONS = 8      # More replications → narrower CI
```

---

##  Business Use Case

The final summary answers:
- **Is the store over/understaffed?** (based on average wait time)
- **How confident are we?** (95% confidence interval)
- **How busy are cashiers?** (utilization ρ)

Example output:
```
On average, customers wait 2.13 minutes to be served.
We are 95% confident the true average is between 1.94 and 2.32 minutes.
✓ Wait times are acceptable. Current staffing is efficient.
✓ Cashiers are at 88% utilization — good balance of service and cost.
```

---

##  Concepts Covered

- **M/M/c Queueing Theory** — Markovian arrivals, Markovian service, c servers
- **Monte Carlo Simulation** — stochastic modeling with random seeds
- **Output Analysis** — techniques for extracting reliable statistics from simulations
- **Confidence Intervals** — t-distribution based inference
- **Warm-Up Problem** — handling initial transient bias in simulation data
