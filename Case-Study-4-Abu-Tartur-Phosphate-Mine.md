# Case Study #4: Correlation vs. Independence, Abu Tartur Phosphate Mine

A Monte Carlo simulation built on the **real, fully-read data** of a published case study — unlike Case Studies #1–3, this one is not a reconstruction from an abstract. It demonstrates the paper's own central finding: correlation between variables matters more than the choice of distribution shape.

## The decision

Egypt's Abu Tartur phosphate project was valued four times, each pass adding a layer of real-world uncertainty on top of the last. Technical case: 30% average grade, a 77.5 million tonne reserve, an 8.5 stripping ratio, 3.5 million tonnes of ore planned per year over a 22-year mine life. Financial case: $766/tonne phosphate price, $60/tonne total operating cost, $1.38 billion capital cost, 10% discount rate.

## The real case study

**Kamel, A., Elwageeh, M., Bondua, S., Elkarmoty, M. (2023).** *Evaluation of mining projects subjected to economic uncertainties using the Monte Carlo simulation and the binomial tree method: Case study in a phosphate mine in Egypt.* Resources Policy, 80, 103266. [DOI: 10.1016/j.resourpol.2022.103266](https://doi.org/10.1016/j.resourpol.2022.103266)

The full paper was read, not just the abstract. Every number in this case's data is transcribed directly from the paper's own tables.

### Confirmed results (Table 8)

| Scenario | Method | Uncertain variables | Mean NPV | vs. base case | 95% CI |
|---|---|---|---|---|---|
| 1 | DCF | None | $2.26B | 0% | — |
| 2 | BDT | Ore price | $2.13B | −6% | <50% confidence |
| 3 | MCS | Price + operating cost | $2.35B | +4% | $0–$4.26B |
| 4 | MCS | Price, opex, grade, recovery, interest, inflation, tax | $3.04B | +34% | $0–$5.94B |

**The paper's own conclusion:** *"Correlations must be included in Monte Carlo Simulation otherwise the analysis leads to an underestimate of risk. It is relatively more important to investigate and allow correlations between the variables than to select the best fit distribution to represent the parameters."*

Confirmed correlations: phosphate price and inflation moved together at 0.94, price and operating cost at 0.77, price and grade at 0.80.

## A detail worth knowing

Two of the seven "uncertain" parameters in scenario 4 — income tax rate and mill recovery — are reported with **0% standard deviation** in the paper's own data table. A variable with zero standard deviation does not vary in a simulation. The 34% uplift ran on five variables that actually moved, not seven.

## What this means for your desk

Before trusting a probabilistic model: check how many listed variables actually have nonzero variance, whether correlated variables were modeled as correlated, and which direction the uncertainty pushed the number — that direction is not automatic (the binomial tree scenario here landed *below* the deterministic case, while the Monte Carlo scenarios landed above it).

## What's in the reconstruction

- Uses the paper's **real** distributions and **real** correlation matrix (corrected for positive semi-definiteness) via a Gaussian copula, comparing a correlated run against an independent run to demonstrate the paper's own headline finding
- The project's real technical and financial inputs (Tables 2–3), the four-scenario comparison table (Table 8), the real distributions for the seven "uncertain" parameters including the two with 0% SD (Table 6), and the real 7×7 correlation matrix (Table 7)

**Important — what's real and what isn't:** the distributions and correlation matrix are the paper's real, published numbers, not invented. What isn't reproduced is the paper's exact cash-flow mechanics: the NPV formula involves depreciation, depletion allowance, royalty, and salvage value whose year-by-year schedules the paper doesn't fully disclose. This reconstruction uses a transparent proxy (scaling the published $2.26B base-case NPV by margin and annuity ratios) instead of guessing at that missing data. It reproduces the **direction** of the paper's core finding (correlation widens the risk spread) faithfully; it does not reproduce the **magnitude** of the reported 34% mean uplift, which likely stems from a tax-asymmetry mechanic this proxy doesn't model. Stated directly inside the notebook.

---
*Part of [The Feasibility Stress Test](Home) — real Monte Carlo and financial-engineering case studies for capex decisions.*
