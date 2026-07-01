# The Secretary Problem: Optimal Stopping Theory

A mathematical and computational exploration of the Secretary Problem in both the
no-information (rank-based) and full-information cases, including formal proofs,
simulations, and visualizations in R.

---

## Overview

The Secretary Problem is a classical optimal stopping problem. Given N candidates
interviewed sequentially, the goal is to maximize the probability of selecting the
globally best candidate under the constraint that each candidate must be accepted
or rejected immediately with no recall.

Two cases are studied:

| Case | Observable | Optimal Cutoff | Win Probability |
|---|---|---|---|
| No Information | Relative rank only | k* = n/e | P* = 1/e ~ 0.368 |
| Full Information | Absolute percentile P | c_m = e^{-lambda/m} | P* ~ 0.580 |

---

## Repository Structure
secretary-problem/

│

├── README.md

│

├── code/

│   ├── SEC_FULL.Rmd        # no information case

│   └── SEC_NO.Rmd      # full information case

│

├── figures/

│   ├── NI_TE.png        # simulated P(win) and derivative, continuous objective -x ln x and its derivative

│   ├── NI_EX.png      # Optimal k expected value

│   ├── FI_T.png      # discrete vs continuous threshold c_m

│   └── FI_C.png    # convergence of P(win) as m -> inf

│

└── proofs/

├── No_information.pdf        # formal LaTeX proof

└── Full_information.pdf      # formal LaTeX proof

---

## No Information Case

The optimal strategy is to observe the first k* candidates without hiring
(exploration phase), then hire the first candidate who beats all previous ones.

**Key result:**

- Optimal cutoff:      k* ~ n/e
- Win probability:     P* = 1/e ~ 0.368
- The same constant 1/e governs both the optimal exploration fraction and
  the maximum achievable success probability

**Proof sketch:**

P(k, n) = (k/n) * sum_{i=k+1}^{n} 1/(i-1)

Taking the continuous limit as n -> inf, letting x = k/n:

P(x) = -x ln x

Maximized at x = 1/e, giving P* = 1/e.

---

## Full Information Case

Each candidate's score is drawn from a known distribution and observed as a
percentile P ~ Uniform[0,1]. The optimal policy hires candidate j if P_j > c_m,
where c_m is the threshold when m candidates remain.

**Key result:**

- Threshold:           c_m = e^{-lambda/m}  as m -> inf
- Lambda:              solved from integral equation ~ 0.804
- Win probability:     P* ~ 0.580

**Threshold condition:**

sum_{j=1}^{m} (c_m^{-j} - 1) / j = 1

In the continuous limit this becomes:

integral from 0 to 1 of (e^{lambda*x} - 1) / x dx = 1  =>  lambda ~ 0.804

---

## Simulations

Both cases are validated via Monte Carlo simulation:

- No information:   n = 100 candidates, 10000 replicates per cutoff k
- Full information: N = 10 candidates,  up to 20000 replicates

Simulations confirm:
- Empirical peak at k/n ~ 1/e for the no-information case
- Convergence to P* ~ 0.580 for the full-information case as m -> inf

---

## Dependencies

R packages:

```r
install.packages("pacman")
pacman::p_load(tidyverse, patchwork)
```

PDF output requires XeLaTeX:

```yaml
output:
  pdf_document:
    latex_engine: xelatex
```

---

## Author

Venkatanaga Venuthurumilli  
[LinkedIn](https://www.linkedin.com/in/manjushvenuthurumilli)