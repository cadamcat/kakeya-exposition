# The Kakeya set conjecture in dimensions n ≥ 4: an exposition

An exposition of two 2026 OpenAI preprints that claim the Kakeya set conjecture in every dimension n ≥ 4, and of the Lean statements that accompany the second. It covers the problem and its history, compares the MathDB, preprint and Lean statements, explains the main ideas of the four-dimensional argument and of the local-smoothing argument from which Kakeya follows, and maps the steps of the second manuscript to Lean declarations.

[Read the article (PDF)](https://github.com/cadamcat/kakeya-exposition/releases/latest/download/kakeya-exposition-article.pdf) · [MathDB problem #315983](https://mathdb.com/p/315983)

- Author: Yao Xu.
- Version: v1.2.0.
- Date: 25 December 2026.

## Status

*Every four-dimensional Kakeya set has full Hausdorff dimension* (24 September 2026) claims the case n = 4. *Local smoothing for the Euclidean wave equation* (25 October 2026) claims Sogge's local smoothing conjecture in all dimensions and derives the Kakeya maximal and Hausdorff-dimension conjectures from it, among other consequences. [openai/math](https://github.com/openai/math/tree/25d68c071b4859f800ddbe07a3d51f37830104d2/lean) at commit `25d68c07` has Lean source for local smoothing, the theorem `kakeya` and four other consequences, but none for the September argument. We compared these statements with each other and with MathDB's; we did not referee either preprint, and we did not compile or check the Lean proof. As of 23 December 2026, MathDB lists the problem as claimed solved, unverified, and no referee report is recorded for either preprint.

This exposition has not been peer reviewed. Our contribution is the explanation, the comparison of the statements, and the map from the manuscript's argument to the Lean declarations. The mathematics is due to the authors cited. Developed with AI assistance.

## Changes in v1.2.0

- Sources are named in the sentences themselves; the coloured evidence labels are gone, and each caveat is given in full once.
- The abstract is rewritten, and the statement of what we checked now follows the overview instead of being spread through it.
- Six passages explain in words what the technical text then does, with citations to the manuscripts: why averaging in time helps a focusing wave (Section 2.2), the tension behind the four-dimensional contradiction (4.1), two-colour matching (4.3), the three narrowness regimes (4.4), the lifted current (5.2) and the correction term in the energy (5.4).
- Credits added for earlier and parallel work that the October manuscript names: local smoothing in higher dimensions, Stein's square function, almost everywhere convergence of Bochner–Riesz means, Schrödinger local smoothing, a separate OpenAI preprint on restriction to the sphere, and Kaiser's conserved current.
- Undated wording such as "remained open" is replaced by dated statements.

## Changes in v1.1.0

Corrections to the text, labels and citations after a further source review.

## Sources

- Both preprints and the Lean development are in [openai/math](https://github.com/openai/math) at commit `25d68c071b4859f800ddbe07a3d51f37830104d2` (`preprints/` and `lean/`).
- The Lean excerpts quoted in the article are in `article/generated/`, extracted verbatim from that commit; `article/generated/manifest.json` gives the file and line range of each.

## Build

```bash
cd article
latexmk -xelatex main.tex
```

## Licences

- Article text and figures: [CC BY 4.0](LICENSE-CC-BY-4.0.txt).
- Third-party material keeps its rights; see [THIRD_PARTY.md](THIRD_PARTY.md).
