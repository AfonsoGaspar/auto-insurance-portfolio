## Overview

This project presents a simulated **auto insurance portfolio** developed to explore fundamental actuarial concepts using Python.

The objective is to generate a synthetic insurance dataset, calculate key actuarial performance indicators and analyse the profitability of different policyholder segments through **Loss Ratio segmentation**.

The project focuses on three main actuarial KPIs:

- **Claim Frequency**
- **Claim Severity**
- **Loss Ratio**

The portfolio is analysed according to:

- Age group
- Region
- Vehicle type

---

## Objectives

The main objectives of this project are to:

- Generate a synthetic auto insurance portfolio
- Simulate claim frequency using a **Poisson distribution**
- Simulate claim costs using a **LogNormal distribution**
- Calculate key actuarial KPIs
- Analyse portfolio profitability across different risk segments
- Identify potentially underpriced segments
- Visualise Loss Ratios relative to the 100% break-even level

---

## Dataset

The simulated portfolio contains **10,000 policyholders**.

Each policyholder is characterised by:

| Variable | Description |
|---|---|
| Age | Policyholder age between 18 and 80 |
| Region | Lisbon, North, Center, South or Islands |
| Vehicle Type | Light, SUV, Commercial or Motorcycle |
| Exposure | Fraction of the year insured |
| Premium | Premium paid by the policyholder |
| Number of Claims | Simulated number of claims |
| Total Costs | Aggregate cost of claims |

A fixed random seed is used to ensure reproducibility.

---

## Risk Simulation

### Claim Frequency

The number of claims is simulated using a **Poisson distribution**.

The expected claim frequency depends on:

- Age
- Vehicle type
- Region
- Exposure

Higher frequency factors are assigned to selected risk segments such as younger policyholders, motorcycles and some geographical regions.

The Poisson parameter is adjusted for exposure.


### Claim Severity

Individual claim costs are simulated using a **LogNormal distribution**.

This distribution is suitable for a simplified insurance severity model because claim amounts are:

- Non-negative
- Right-skewed
- Able to generate occasional large losses

For policyholders with multiple claims, individual claim amounts are aggregated to obtain the total claim cost.

---

## Premium Calculation

Premiums are generated using a base annual premium adjusted according to policyholder characteristics.

Premium relations are applied according to:

- Age
- Region
- Vehicle type

The annual premium is then adjusted for policyholder exposure.

This creates a simplified insurance pricing structure that can be compared with the simulated underlying risk.

---

## Actuarial KPIs

### Claim Frequency

Claim Frequency measures how frequently claims occur relative to exposure.

$$
Frequency =
\frac{\text{Number of Claims}}
{\text{Exposure}}
$$

### Claim Severity

Claim Severity represents the average cost per claim.

$$
Severity =
\frac{\text{Total Claim Cost}}
{\text{Number of Claims}}
$$

### Loss Ratio

The Loss Ratio compares claim costs with premium.

$$
Loss\ Ratio =
\frac{\text{Claim Costs}}
{\text{Premium}}
$$

For each portfolio segment, Loss Ratio is calculated as:

$$
\text{Loss Ratio}_{\text{segment}} = \frac{\sum \text{Claim Costs}}{\sum \text{Premium}}
$$

A Loss Ratio:

- **Below 100%** indicates that premiums exceed claim costs
- **Above 100%** indicates that claim costs exceed premiums

This project considers claim costs only and therefore does not include operating expenses, commissions or other insurer expenses.

---

## Portfolio Segmentation

### Age

Policyholders are divided into age brackets to compare profitability across age groups.

Under the assumptions of the simulation, the **18–25 age group presents the highest Loss Ratio**, making it the least profitable age segment.

### Region

Loss Ratios are compared across:

- Lisbon
- North
- Center
- South
- Islands

Under the simulated risk assumptions, **Lisbon presents the highest regional Loss Ratio**, while South and Islands show comparatively better profitability.

### Vehicle Type

The analysis considers:

- Light vehicles
- Commercial vehicles
- SUVs
- Motorcycles

**Motorcycles represent the most problematic vehicle segment**, displaying the highest Loss Ratio under the simulated assumptions.

---

## Key Findings

The simulated portfolio highlights several important patterns:

- **Young policyholders exhibit higher simulated insurance risk**, with the 18–25 segment presenting the highest Loss Ratio among the age groups.
- **Lisbon shows the highest regional Loss Ratio**, suggesting that the premium adjustment applied to this segment may not fully compensate for its simulated claim frequency.
- **Motorcycles represent the least profitable vehicle segment** under the current simulated pricing structure.
- Several other segments remain below the **100% break-even Loss Ratio**, indicating positive underwriting results before expenses.
- Portfolio segmentation demonstrates how different risk characteristics can lead to materially different underwriting performance.

These findings illustrate the importance of **risk classification, segmentation and adequate premium relativities** in insurance pricing.

---

## Visualisation

Loss Ratios are represented using bar charts for:

1. Age Group
2. Region
3. Vehicle Type

A horizontal line at:

$$
Loss\ Ratio = 1
$$

represents the **100% break-even point**, making it easy to identify segments where claim costs exceed collected premiums.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook
