# Methodology and Honesty Disclosures

This page explains how each case study in [The Feasibility Stress Test](Home) series was built, and — deliberately — what each one does *not* claim. The honesty disclosure is not boilerplate; it is the actual differentiator of this series, and it should be read before citing any of these case studies in client-facing work.

## Two tiers of source fidelity

The six case studies split into two groups by how much of the source material was actually available:

**Abstract-only reconstructions (Case Studies #1, #2, #3):** the full papers are paywalled. Each reconstruction works from the published abstract's confirmed numbers only, using invented-but-plausible input distributions tuned so the simulation's headline outputs land close to the real published figures. These are teaching tools for the *methodology* — deterministic vs. probabilistic feasibility analysis, correlation modeling, base-case vs. mean — not attempts to recover the authors' private datasets. **Their specific dollar figures should never be cited as the paper's numbers**; only the confirmed facts tables (sourced to the paper itself) should be cited.

**Full-paper reconstructions (Case Studies #4, #5, #6):** the complete papers were read, and every input distribution, correlation coefficient, and confirmed result quoted in these pages is transcribed directly from the paper's own tables — not invented. Where the paper's mechanics were fully disclosed (Case #5, open access), the reconstruction is a full end-to-end implementation. Where a paper's cash-flow mechanics were partially undisclosed (Case #4's depreciation/depletion/royalty schedule; Case #6's exact Crystal Ball parameters), the reconstruction uses a transparent, stated proxy calibrated to reproduce the deterministic base case exactly — and is explicit that it reproduces the *direction* of the paper's finding, not always the *magnitude*.

## Why this matters for consulting work

A feasibility study built on a reconstruction with unstated proxies, presented as if it were the underlying research, would be a real professional liability the moment a client's board asked "where did this number come from." The discipline here — cite the real published number, disclose the interpretive gap when a proxy was used, never round the reconstruction up to research — is the same discipline a client-facing engagement needs: distinguishing between what the data actually supports and what a defensible model fills in.

## Standing gaps across the series

- Case Studies #1–3 use invented input distributions calibrated to abstract-level summary statistics, not the papers' real distributions.
- Case Study #4 does not reproduce the paper's exact depreciation, depletion allowance, royalty, and salvage-value mechanics (undisclosed in the source); it uses a margin/annuity scaling proxy instead.
- Case Study #5 could not fully recover two garbled cost-equation exponents from PDF extraction; it uses a defensible interpretation consistent with the paper's own cited "six-tenths rule."
- Case Study #6 does not reproduce the source's exact Crystal Ball distribution parameters or correlation method (undisclosed); it back-calibrates a simplified model to match the paper's reported deterministic NPV and coefficient of variation.

None of these gaps are hidden inside the reconstructions — each is stated in the corresponding notebook's own output and on that case study's wiki page.

---
*Part of [The Feasibility Stress Test](Home).*
