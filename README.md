# Derivatives Pricing — Credit, Commodities, Fixed Income

**Master in Quantitative Finance — POLIMI Graduate School of Management**  
Marco Caputo, Giovanni Mangone, Lorenzo Padula, Mario Giulio Carta

---

This repository collects three pricing projects developed during the MFQ program at POLIMI GSoM. Each module covers a different asset class, combining analytical derivations with numerical implementation in Python.

---

## Modules

### 1. `commodities/` — Mean-Reverting Black–Scholes Model

Pricing framework for commodity spot and futures prices under the **mrBS model** (mean-reverting Black–Scholes):

$$dx_t = a(1 - x_t)\,dt + \sigma x_t\,dW_t, \qquad S_t = x_t F_0(t)$$

Topics covered:
- Spot price dynamics via Itô's lemma
- Non-negativity conditions ($a \geq 0$, $F_0(t) \geq 0$)
- Martingale condition for the discounted spot and financial interpretation
- Closed-form futures price $F_t(T) = F_0(T)(1-(1-x_t)e^{-a(T-t)})$
- Drift-free futures dynamics — verified via Monte Carlo simulation
- Forward price of a self-financing ETP strategy

### 2. `credit/` — CDS Bootstrapping and CVA

Calibration of a default intensity curve from CDS market quotes, followed by unilateral CVA computation on an OTC forward contract.

**Part I — CDS bootstrapping:**
- Piecewise-constant default intensity: $\lambda_1$ on $[0, 3Y]$, $\lambda_2$ on $(3Y, 5Y]$
- End-of-period approximation for the default leg
- Calibrated values: $\lambda_1 = 4.98\%$, $\lambda_2 = 4.47\%$

**Part II — CVA on a Bachelier forward:**
- Underlying dynamics: $dX_t = \sigma^X dW_t$ (no drift — martingale under $\mathbb{Q}$)
- Analytical CVA via numerical integration of the expected exposure
- Monte Carlo validation: 100,000 simulations, 98% confidence interval
- Results: CVA$_{\text{analytical}}$ = −0.5506 EUR, CVA$_{\text{MC}}$ = −0.5591 EUR ✓

### 3. `fixed_income/` — Bond Pricing: Single-Curve and Multi-Curve Framework

Pricing of a Fixed Rate Bond (FiRB) and a Floating Rate Bond (FRB) in the EUR market as of 31 October 2019, characterised by **negative short-term rates**.

Topics covered:
- Defaultable ZCB construction via credit z-spread ($z = 200$ bps)
- FiRB dirty/clean price with defaultable annuity
- FRB pricing with EURIBOR 6M forward rates; implicit floor via **shifted Black** caplets ($\lambda = 3\%$)
- Coupon margin calibration (Solver): $m^* = 2.782\%$ equates FiRB and FRB clean prices
- Multi-curve framework: OIS discounting with z-spread recalibration to $\approx 217$ bps

The notebook reads numerical results directly from the accompanying Excel file. Full implementation — curve interpolation, discount factor construction, caplet pricing, and Solver calibration — is in `Esercizio_FixedIncome_GRUPPO1.xlsx`.

---

## Repository Structure

```
pricing-polimi/
│
├── README.md
│
├── commodities/
│   └── commodities.ipynb
│
├── credit/
│   └── credit.ipynb
│
└── fixed_income/
    ├── fixed_income.ipynb
    └── Esercizio_FixedIncome_GRUPPO1.xlsx
```

---

## Requirements

```bash
pip install numpy scipy matplotlib openpyxl
```
