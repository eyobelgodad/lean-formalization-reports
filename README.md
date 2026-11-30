# Lean Formalization Reports

This repository accompanies six mathematical reports by Eyobel Godad. Each report describes a machine-checked formalization in Lean 4 and its mathematical proof structure.

## Reports

| Report | Topic |
| --- | --- |
| `erdos-matching-triples` | The Erdős matching theorem for triple systems |
| `three-disjoint-sets` | Families without three pairwise disjoint sets |
| `complete-intersection` | The Ahlswede--Khachatrian complete intersection theorem |
| `graph-genus` | Certified genus bounds for finite graphs |
| `chromatic-numbers` | Tucker's lemma, Schrijver graphs, and chromatic lower bounds |
| `zero-sum-congruence` | Length-constrained zero sums in rank-two abelian groups |

The initial web upload includes `lean-formalization-reports-2026-11-30.zip`, which preserves the complete directory layout. Extract that archive to access each report's rendered PDF and LaTeX source. Formalization source releases and build instructions will be added in tagged releases.

## Reproducibility

The reports use Lean 4 and Mathlib. Exact Lean and Mathlib revisions belong in the source archive associated with each tagged release. The initial public release is intended to preserve the paper sources and PDFs; it does not include benchmark evaluation harnesses.

## Citation

Use the citation metadata in `CITATION.cff`. Zenodo DOI metadata will be added after the archival deposit is published.
