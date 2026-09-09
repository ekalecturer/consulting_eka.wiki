# Case Study #5: Underground Gold Mine, Brazil

An underground gold mine project in Brazil, evaluated using the Long Hole mining method. A deterministic cash flow gave an NPV of $287.5M (IRR 19%). A full Monte Carlo simulation on the same project — 5,000 trials across seven real input distributions — gave a mean NPV of $261.2M, and in 59.6% of simulated scenarios the actual outcome landed *below* the deterministic figure. The project was still very likely profitable (98.6% probability of a positive NPV); the single-point estimate just wasn't the average outcome.

## The real case study

**Cardozo, F.A.C., Petter, C.O., Albuquerque, N.R. (2022).** *Monte Carlo simulation risk analysis for underground mining projects.* Tecnologia em Metalurgia, Materiais e Mineração, 19, e2681. [DOI: 10.4322/2176-1523.20222681](https://doi.org/10.4322/2176-1523.20222681) — open access, Creative Commons Attribution License.

The full paper was read directly; every confirmed number here is transcribed from the paper's own tables, not inferred from an abstract.

### The technical and financial case

10 million tons of reserve (uniform range 8–12M), a 5-meter stope width, roughly 5 g/t gold grade, 80% planned mining recovery, 3-year commissioning. Gold price calibrated to two years of real market data, a 7.74% discount rate via CAPM, and a flat 21% tax rate.

### Confirmed findings

| Metric | Value |
|---|---|
| Deterministic NPV | $287.5M |
| Deterministic IRR | 19% |
| Monte Carlo mean NPV (5,000 trials) | $261.2M |
| Monte Carlo standard deviation | $133.1M |
| Coefficient of variation | 0.51 |
| P(NPV > 0) | 98.6% |
| P(NPV < deterministic figure) | 59.6% |

## Why the number moved down, not up

Seven inputs carried real uncertainty: tonnage (uniform), stope width (normal), capex and opex precision (triangular indices), ore grade (lognormal), mining recovery (triangular), and gold price (lognormal). A tornado analysis flagged gold price, mining recovery, and ore grade as the three inputs actually driving the outcome. When all seven varied together across 5,000 trials, the average settled below the deterministic figure — nothing in the project got worse, the simulation just showed where $287.5M actually sat inside the real range, and it wasn't the center.

## The pattern worth remembering

This is the mirror image of the usual warning about base cases running too optimistic. Here the base case ran the other way — quietly optimistic — and only the full distribution caught it. A project can be very likely to succeed and still be described by a number that oversells its typical outcome.

## What this means for your desk

Before a number goes into a board deck: ask whether it's a single point estimate or the mean of a real distribution, check where that point estimate falls relative to the distribution's mean and median, and separate "probability of loss" from "probability of underperforming the approved figure" — they are different questions with different answers, as this case shows.

## What's in the reconstruction

- A full Python reconstruction of the paper's 7-variable Monte Carlo model (real distributions, parametric CAPEX/OPEX cost equations, CAPM-derived discount rate), executed end to end
- Every real number transcribed from the paper, and the paper's seven input distributions (shape, parameters, source table)
- An interactive browser-based simulator: adjust the seven inputs, run it, watch the NPV distribution move

## Honesty disclosure

The paper's PDF extraction garbled some of the exponents in its published CAPEX/OPEX parametric cost equations. This reconstruction uses a defensible interpretation — CAPEX scaling sub-linearly with tonnage (consistent with the "six-tenths rule" the paper explicitly cites), OPEX per tonne declining mildly with production rate (matching the one exponent that was legible) — with the overall CAPEX scale constant calibrated so the deterministic case reproduces the paper's real $287.5M exactly. The Monte Carlo mean/std this reconstruction produces are in the same direction and order of magnitude as the paper's (roughly $210–220M mean vs. the paper's $261.2M; both clearly below the deterministic figure) but do not match to the dollar. This gap is stated directly inside the reconstruction's own output, not smoothed over.

---
*Part of [The Feasibility Stress Test](Home) — real Monte Carlo and financial-engineering case studies for capex decisions.*
