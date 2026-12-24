# The Kakeya set conjecture in dimensions n ≥ 4: an exposition

An exposition of two 2026 OpenAI preprints that claim the Kakeya set conjecture in every dimension n ≥ 4, and of the Lean statements that accompany the second: the problem and its history, the MathDB, preprint and Lean statements compared, the main ideas of the four-dimensional argument and of the local-smoothing proof from which Kakeya follows, and a map from the manuscript to the Lean declarations.

[Read the article (PDF)](https://github.com/cadamcat/kakeya-exposition/releases/latest/download/kakeya-exposition-article.pdf) · [MathDB problem #315983](https://mathdb.com/p/315983)

- Author: Yao Xu.
- Version: v1.1.0.
- Date: 24 December 2026.

## Changes in v1.1.0

Corrections to the text, labels and citations after a further source review.

## Status of each part

- **Paper claims:** *Every four-dimensional Kakeya set has full Hausdorff dimension* (24 September 2026) claims the case n = 4; *Local smoothing for the Euclidean wave equation* (25 October 2026) claims Sogge's local smoothing conjecture in all dimensions and derives from it the Kakeya maximal and Hausdorff-dimension conjectures, among other consequences. Neither has been refereed.
- **Lean:** [openai/math](https://github.com/openai/math/tree/25d68c071b4859f800ddbe07a3d51f37830104d2/lean) at commit `25d68c07` states local smoothing itself, the theorem `kakeya` (every Kakeya set in ℝⁿ, n ≥ 2, has Hausdorff dimension n) and four other consequences of local smoothing, with proof terms in its library that we did not compile. We read the statements against MathDB's formulation and the manuscripts; we did **not** build or check the Lean proof.
- **Not established here:** independent refereeing of either preprint.

The main claims in the article are marked with one of four labels: **Classical** (established literature, cited), **Paper claim** (asserted in a cited preprint, with section and page), **Stated in the Lean source** (read from the pinned Lean source, not built by us), and **Interpretation** (our explanation or comparison).

This exposition has not been peer reviewed. Our contribution is the explanation, the comparison of the MathDB, preprint and Lean statements, and the map from the manuscript's argument to the Lean declarations. The mathematics is due to the authors cited. Developed with AI assistance.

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
