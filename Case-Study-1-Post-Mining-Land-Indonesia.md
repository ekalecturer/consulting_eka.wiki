# Case Study #1: Post-Mining Land, Indonesia

A Monte Carlo simulation reconstruction demonstrating why single-point NPV estimates hide the real risk profile of a capex decision, built around a real published case study.

## The decision

Indonesia has reclaimed roughly 4 million hectares of mining and plantation land in the past year, much of it headed toward a second life as industrial estates, farmland, or forestry. Turning a former mine into an industrial park is a real capital budgeting decision: capex committed now against revenue, cost, and timing that stay uncertain for years. A 2024 paper in *Resources Policy* studied exactly this decision — modeling the conversion of post-mining land in Indonesia into an industrial estate — and instead of stopping at a single feasibility number, ran it through Monte Carlo simulation.

## The real case study

**Ronyastra, I.M., Saw, L.H., Low, F.S. (2024).** *Monte Carlo simulation-based financial risk identification for industrial estate as post-mining land usage in Indonesia.* Resources Policy, 89, 104639. [DOI: 10.1016/j.resourpol.2024.104639](https://doi.org/10.1016/j.resourpol.2024.104639)

### Confirmed findings (from the published abstract)

| Metric | Value |
|---|---|
| Input variables | 31 |
| Output variables | 3 |
| Probability of positive NPV | 94.23% |
| Probability of payback within 25 years | 82.32% |
| Variables explaining 80% of earnings variance | 3 |
| Total financial risk factors identified | 13 |
| Internal (controllable) risk factors | 10 |

## The lesson

A small number of variables usually drive most of a project's risk, and most identified risk factors turn out to be controllable once someone builds a mitigation plan for them. A favorable probability (94%) is a starting point for a mitigation plan, not a substitute for one — the researchers built one anyway.

## What this means for your desk

A single NPV number is not a risk assessment; it's one scenario out of many. If you're sitting on a capex decision shaped like this one — mining expansion, a construction project, land redevelopment — the question is the same one this case study answers: what are you underwriting to, a single number or a distribution with a plan behind it?

## What's in the reconstruction

- An **illustrative reconstruction** of the Monte Carlo methodology (not the authors' real model)
- The confirmed facts above, structured as data
- The reconstruction's own simulation output, for comparison against the published figures

**Important:** the full paper is not open-access. This project worked from the published abstract only. The notebook models a *representative* post-mining industrial estate project — invented but plausible input variables tuned so its output probabilities land close to the published figures. It is a teaching tool for the methodology, not a recovery of the authors' private dataset. **Do not cite the reconstruction's specific dollar figures as the paper's numbers** — cite the table above, sourced to the paper itself.

---
*Part of [The Feasibility Stress Test](Home) — real Monte Carlo and financial-engineering case studies for capex decisions.*
