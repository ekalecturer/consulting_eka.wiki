# Case Study #6: Combined Heat & Power Plant

A new plant for combined production of electrical and thermal energy (a cogeneration/CHP plant, fueled mostly by natural gas) went through a deterministic cash flow first: NPV of €598.5M, IRR of 35%, payback in 3 years. A full Monte Carlo simulation on the same project — 50,000 trials across four real input distributions with a positive revenue/cost correlation — gave a mean NPV of only €172.9M, a **71% drop** from the deterministic figure, the largest optimism gap of any case in this series. The project still cleared its acceptance thresholds most of the time: an 86.1% probability of a positive NPV and a 91.1% probability the IRR beat the 9% discount rate.

## The real case study

**Marić, B., Grozdić, V. (2016).** *Monte Carlo Simulation in Valuation of Investment Projects.* Proceedings of the 27th DAAAM International Symposium, pp.0686–0692. DOI: 10.2507/27th.daaam.proceedings.099

The full six-page paper was read directly (via a scispace-hosted PDF mirror), not just the abstract. Every confirmed number here is transcribed from the paper's own tables and text. The paper does not name the plant's country; the authors are affiliated with the University of Novi Sad, Serbia, but this case does not claim a location the paper itself doesn't state.

### The technical and financial case

20-year project life, 4-year construction phase, gas covering 80% of operating costs. 9% discount rate, revenue from electricity and thermal sales, four variables carried into the simulation after an eleven-variable sensitivity screen.

### Confirmed findings

| Metric | Value |
|---|---|
| Deterministic NPV | €598.5M |
| Deterministic IRR | 35% |
| Monte Carlo mean NPV (50,000 trials) | €172.9M |
| Monte Carlo standard deviation (NPV) | €160.2M |
| Coefficient of variation (NPV) | 0.9266 |
| P(NPV > 0) | 86.1% |
| P(IRR > 9% discount rate) | 91.1% |

## Why the number moved down, not up

An eleven-variable sensitivity screen found electricity revenue and gas cost explained most of the swing in NPV — a 40% move and a 26% move for every 10% shock. Revenue and variable cost were modeled with a positive correlation, since gas prices shape both the cost side and, eventually, the power price. That correlation, plus the spread across 50,000 trials, pulled the expected value far below the confident number in the original study.

## The pattern worth remembering

This is the same failure mode as [Case Study #5](Case-Study-5-Underground-Gold-Mine-Brazil), where the deterministic NPV also outran the simulated mean. The difference is scale: Case #5's gap was about 9%, this one is 71%. A project can clear every acceptance test — 86% and 91% probabilities of success — and still have been sold to its board on a number nobody should expect to see again. The size of the gap changes the governance question, even when the answer to "approve or not" stays the same.

## What this means for your desk

Before a number goes into a board deck: confirm whether it's a point estimate or an expected value from a real distribution. If it's a point estimate, ask where it sits relative to the distribution's mean, not just whether the project is profitable. Size the conversation to the gap — a 5% difference between approved and expected value is routine, a 71% difference is not, even when both projects clear their hurdle rate.

## What's in the reconstruction

- A Python reconstruction of a four-variable Monte Carlo model (triangular revenue, normal gas-dominated cost, uniform investment, triangular discount rate) with a Gaussian-copula correlation between revenue and cost, executed end to end for 50,000 trials
- Every real number transcribed from the paper, the paper's four named input distributions, and the paper's eleven-variable ±10% sensitivity screen (Table 1)
- An interactive browser-based simulator: adjust the four inputs, run it, watch the NPV distribution move

## Honesty disclosure

The paper does not publish its underlying cash flow schedule, the exact triangular/normal parameters used inside Crystal Ball, or its exact correlation method between revenue and variable cost. This reconstruction calibrates a simplified 20-year flat-annuity cash flow (after a 4-year construction phase) so the deterministic case reproduces the paper's real €598.5M NPV exactly, then tunes the four distribution spreads so the simulation's coefficient of variation lands almost exactly on the paper's reported 0.9266, and its probability of a positive NPV lands within a few points of 86.1%. That tuning is a deliberate parameter search, not an incidental result, and it is disclosed as such: the reconstruction's absolute mean NPV does not match the paper's €172.9M to the euro. The paper's own text also contains a minor internal inconsistency (91.1% vs. 91.9% for the IRR success probability), which is flagged rather than silently resolved.

---
*Part of [The Feasibility Stress Test](Home) — real Monte Carlo and financial-engineering case studies for capex decisions.*
