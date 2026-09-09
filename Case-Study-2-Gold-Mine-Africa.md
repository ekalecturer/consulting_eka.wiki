# Case Study #2: Gold Mine Risk Model, Africa

A Monte Carlo simulation reconstruction demonstrating why correlated market variables (gold price, exchange rate, inflation) must be modeled together, not independently — built around a real published case study.

## The decision

A large opencast gold mining company in Africa completed a feasibility study for an expansion. The deterministic NPV came back "very positive," and risk was handled the usual way: a qualitative register, a discount-rate premium, contingency padding. Management wasn't satisfied and commissioned an independent quantitative risk model instead — calibrated from the mine's own historical operating variance, with gold price, exchange rate, and inflation modeled together using a copula.

## The real case study

**Lane, G.R. et al. (2013).** *Case study on quantitative risk modelling to obtain a realistic risk-adjusted project valuation.* Journal of the Southern African Institute of Mining and Metallurgy.

### Confirmed findings (from the published synopsis)

| Metric | Value |
|---|---|
| Deterministic NPV | "Very positive" (qualitative) |
| Original risk handling | Qualitative register + discount-rate premium |
| Model platform | Cyest Carbon Modelling Technology |
| Input calibration | Historical actual-vs-budget operating variance |
| Market variables modeled together | Gold price, exchange rate, inflation |
| Dependency method | Copula |
| **Probability of a negative NPV** | **44%** |

## The lesson

Ignoring correlation between variables that actually move together (a weaker currency and a stronger gold price often arrive in the same market conditions) is the most common way a risk model understates real risk.

## Why this matters for Indonesia right now

Gold volatility has recently sat in the top 5th percentile of the range recorded since 1971, and Indonesia is a primary growth region for new gold production capacity, with miners across the sector raising capex for three consecutive years. A project with this shape is exactly the kind of decision a single NPV cannot safely represent — and exactly the kind being made across Indonesia's resource sector today.

## What this means for your desk

Qualitative risk processes produce documentation, not probabilities, and a board that mistakes one for the other has less information than it believes. Market variables that move together in reality need to be modeled together, or the risk estimate will be too comfortable. Are your risk ranges built from real historical variance, and are your correlated variables actually modeled as correlated?

## What's in the reconstruction

- An **illustrative reconstruction**: a representative gold mine, a Gaussian copula linking gold price / currency / inflation, run twice — once correlated, once with correlation destroyed — to isolate what the copula step buys you
- The confirmed facts above, structured as data
- The reconstruction's own simulation output (correlated vs. independent runs), for comparison against the published figure

**Important:** the full paper is not open-access. This project worked from the public synopsis only — no dollar figures, correlation coefficients, or mine-specific details from the real paper were available, so none are presented as fact. The reconstruction's correlated run lands close to the paper's 44% finding (45.6%), but that closeness is a calibration choice on invented inputs, not evidence of having recovered the authors' actual model. The gap between the correlated and independent runs in this reconstruction is more modest than the real paper's implied finding — stated directly inside the notebook. **Do not cite the reconstruction's specific dollar figures or correlation coefficients as the paper's numbers.**

---
*Part of [The Feasibility Stress Test](Home) — real Monte Carlo and financial-engineering case studies for capex decisions.*
