# A Determinate Order: The Sign Runs of the Keiper-Li Second Differences

Author: Michaël Perreault

Version 1.0.2, 2026-12-11.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25104750.svg)](https://doi.org/10.5281/zenodo.25104750)

Archived at [doi:10.5281/zenodo.25104750](https://doi.org/10.5281/zenodo.25104750).

This Ontological Bridge Essay reads four papers on one sequence, the second differences c(n) = λ(n+1) - 2λ(n) + λ(n-1) of the Keiper-Li coefficients, as one study of how a sequence that looks erratic is in fact fixed down to its longest run. Unconditionally, c(n) takes both signs infinitely often and is positive exactly up to n=117; assuming the Riemann hypothesis, every run of one sign has length at most 621, then 592, then 590; and assuming in addition a hypothesis of linear independence on the zero angles, the longest run is exactly 590. On 20 November 2026 Levent Alpöge released a Lean-verified proof of the Riemann hypothesis, with peer review ongoing; with it these upper bounds become unconditional, and only the exact equality needs a further hypothesis. Part A states only these results, each with the hypotheses it uses and the way it was checked; nothing in this essay is itself a proof of the Riemann hypothesis. Part B is a philosophical and physical synthesis that reads the sequence as the interference of the zeros of the zeta function and links it to the Principle of Sufficient Reason as The God Series states it; it is argued, not proved, and none of it follows from the theorems.

Source: [paper.md](paper.md). Text and figures: CC BY 4.0 ([LICENSE-paper.md](LICENSE-paper.md)).

Archive contents: `paper.md`, the PDF, the figures with their TikZ sources (`figures/`), `build.sh` and `PROVENANCE.md`.

To rebuild the figures and the PDF, run `./build.sh` (needs XeLaTeX and mdtexpdf).

## Cite as

Perreault, M. A Determinate Order: The Sign Runs of the Keiper-Li Second Differences. See [CITATION.cff](CITATION.cff).
