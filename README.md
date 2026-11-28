# Response accuracy and stability misclassification in a forced arch energy model

**Haoqi Li · Preprint and reproducibility materials · v1.0.0**

In the forced arch model studied here, a low-order modal model can predict the periodic response accurately while misclassifying its stability. The paper compares truncated and full-space periodic solutions using validated Floquet calculations and examines how modal feedback affects a selected local stability boundary.

[Read the preprint](01_Manuscript/Manuscript.pdf) · [Technical supplement](02_Supplement/Technical_Supplement.pdf) · [LaTeX sources](03_LaTeX_Source/) · [Certificate index](05_Reproducibility/README.md)

## Quick start

Download and extract [the round 304 replay](05_Reproducibility/Portable_Replays/exact_second_derivative_replay.zip) into a fresh directory. From the extracted directory, run:

```sh
python run.py fresh-output
```

Use Python 3.12. This replay uses the standard library and checks exact first and second multiplier derivatives against frozen reference results using supplied flow enclosures. The output directory must be new. A successful run prints `PORTABLE304 PASSED`.

## Reproducibility scope

The repository provides three focused, same-implementation replays and selected frozen certificates. Some of the checks start from supplied orbit certificates or flow enclosures. The round 316 convexity evidence includes partition, source-precision, and known-derivative checks. An isolated portable replay of that convexity calculation remains outstanding.

## Build the PDFs

From `03_LaTeX_Source`, run each command twice with XeLaTeX and Times New Roman installed.

```sh
xelatex -interaction=nonstopmode -halt-on-error manuscript.tex
xelatex -interaction=nonstopmode -halt-on-error supplement.tex
```

Use GitHub's **Cite this repository** button for a formatted citation.
