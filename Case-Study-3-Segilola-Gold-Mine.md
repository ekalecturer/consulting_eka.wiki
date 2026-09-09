# Case Study #3: Base Case vs. Monte Carlo Mean, Segilola Gold Mine

A Monte Carlo simulation reconstruction demonstrating that a single-point "base case" NPV can be wrong in either direction, not just optimistically — built around a real published case study.

## The decision

A base-case discounted cash flow analysis on Nigeria's Segilola gold project returned a **negative** NPV of $7.46 million — on a strict single-point basis, a rejection. Sensitivity analysis identified four real value drivers (gold price, gold grade, strip ratio, operating costs). Running those through Monte Carlo simulation instead of one guess each told a different story.

## The real case study

**Ugwuegbu, C. (2013).** *Segilola gold mine valuation using Monte Carlo simulation approach.* Mineral Economics, 26, 39–46.

### Confirmed findings (from the published abstract)

| Metric | Value |
|---|---|
| Base-case NPV | −$7.46 million |
| Monte Carlo mean NPV | +$30.79 million |
| Monte Carlo standard deviation | $58.26 million |
| Probability of a positive NPV | 69.2% |
| Value drivers (sensitivity analysis) | Gold price, gold grade, strip ratio, operating costs |
| Gap: base case to mean | ~$38 million |

## The lesson

A base case is one combination of point estimates — not the most likely outcome, and not automatically the conservative one. It can make a genuinely good project look like a reject just as easily as it can overstate a bad one. The common assumption is that deterministic estimates run too optimistic; this case shows the opposite failure mode is just as real.

## Three case studies, one discipline

This case closed a three-part trilogy in the original publication series: [Case Study #1](Case-Study-1-Post-Mining-Land-Indonesia) showed that a small number of variables usually drive most of a project's risk, and most of that risk is controllable. [Case Study #2](Case-Study-2-Gold-Mine-Africa) showed that risk ranges belong in historical data, and correlated market variables need to be modeled together. This one showed that a single-point base case can be wrong in either direction, and the Monte Carlo mean — not the base case — is the number that represents a project's real expected value.

## What this means for your desk

If a project on your desk was approved or rejected on a single NPV, base case or otherwise, ask what the full distribution would show. The gap could run either direction, and $38 million is exactly the kind of gap a single number will never reveal.

## What's in the reconstruction

- An **illustrative reconstruction**: a representative gold project calibrated around the four confirmed value drivers, comparing a base-case NPV against a full Monte Carlo mean
- The confirmed facts above, structured as data
- The reconstruction's own simulation output, for comparison against the published figures

**Important:** the full paper is not open-access. This project worked from the public abstract only. The reconstruction uses invented but plausible distributions for the four confirmed value drivers, tuned so its four headline outputs (base case, mean, std. dev., probability of profit) land close to the published figures — not to reproduce them exactly. **Do not cite the reconstruction's specific dollar figures as the paper's numbers.**

---
*Part of [The Feasibility Stress Test](Home) — real Monte Carlo and financial-engineering case studies for capex decisions.*
