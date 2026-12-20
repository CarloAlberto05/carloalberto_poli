# Coherent Amplification for Sub-SQL Rare-Event Searches

Independent study (2026): research proposal for an MSc thesis, about 500 words plus references.

- **[coherent_amplification_Riva.pdf](coherent_amplification_Riva.pdf)**: the proposal (2 pages)
- **[coherent_amplification_Riva.tex](coherent_amplification_Riva.tex)**: LaTeX source

## Research question

Coherent amplification, squeezing a levitated nanoparticle's motion by briefly lowering its trap frequency, resolves impulses below the standard quantum limit (SQL), but so far only for kicks with known arrival times. For random events, such as dark-matter scattering, the protocol has to be repeated with dead time between windows. Can it still outperform continuous monitoring, and under which conditions?

The starting point is recent work of the ETH Zurich Photonics Lab (Skrabulis et al., Phys. Rev. Lett. 136, 233604 (2026)).

## Contents

1. State of the art: continuous monitoring and coherent amplification in levitated optomechanics
2. The gap: no quantitative comparison of the two approaches for randomly timed kicks
3. Preliminary result: an analytical bound on the reset time below which squeezing beats continuous monitoring
4. Objectives and methods: Gaussian covariance dynamics, Kalman filtering, matched-filter and likelihood-ratio detectors (Python)
5. Timetable and risk

## Limitations

The preliminary result holds in an **ideal model**: motional ground state, perfect detection, no heating, and a blind reset between windows. It is an order-of-magnitude estimate meant to motivate the project, not a published result. Thermal occupation, finite detection efficiency and recoil heating are what the proposed work sets out to model.

## Building

Compile with `pdflatex` (run it twice for references). It requires a standard TeX Live installation with the Libertinus fonts (`libertinus-type1`, `libertinust1math`), TikZ/pgfplots, `siunitx`, `physics` and `tcolorbox`. The data for Fig. 1 are written directly in the source, so no external files are needed.
