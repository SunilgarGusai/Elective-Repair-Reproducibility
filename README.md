<p align="center">
  <img src="docs/assets/repository-banner.svg" alt="Elective Repair research data companion" width="100%" />
</p>

<h1 align="center">Elective Repair</h1>

<p align="center"><strong>Data availability and numerical reproducibility companion for</strong><br/>
<strong>Lexicographic Elective Repair and Cumulative Recourse under Successive Capacity Shocks</strong></p>

<p align="center">
  <a href="https://github.com/SunilgarGusai/Elective-Repair-Reproducibility/tree/v1.0.1"><img src="https://img.shields.io/badge/data%20snapshot-v1.0.1-167d87" alt="Data snapshot v1.0.1"/></a>
  <a href="data/"><img src="https://img.shields.io/badge/results-CSV-24785f" alt="CSV results"/></a>
  <a href="MANIFEST.csv"><img src="https://img.shields.io/badge/integrity-SHA--256-416b9b" alt="SHA-256 checksums"/></a>
  <a href="CITATION.cff"><img src="https://img.shields.io/badge/citation-CITATION.cff-455b8c" alt="Citation metadata"/></a>
  <a href="https://orcid.org/0009-0004-0739-4812"><img src="https://img.shields.io/badge/ORCID-author-A6CE39?logo=orcid&amp;logoColor=white" alt="Author ORCID"/></a>
</p>

<p align="center">
  <a href="#study-at-a-glance">Study</a> ·
  <a href="#numerical-evidence">Evidence</a> ·
  <a href="#visual-evidence">Figures</a> ·
  <a href="#reviewer-map">Reviewer map</a> ·
  <a href="#data-availability">Availability</a> ·
  <a href="#citation">Citation</a>
</p>

---

## Study at a glance

Capacity reductions after elective placements have been published can force repeated reassignment. The study distinguishes immediate disruption, original-placement stability and cumulative recourse, and examines the value of advance information in a restricted single-elective allocation model.

> **Research question:** How do successive capacity shocks and limited advance information affect cumulative reassignment and stability?

This repository accompanies a manuscript prepared for the *Journal of Decision Science and Optimization*. It is a public research-data companion, not a complete implementation or a copy of the manuscript.

## Numerical evidence

| Evaluation | Recorded evidence |
|---|---:|
| Constructed cumulative-recourse cases | 35 |
| Random two-shock scenarios | 64 |
| Feasible exact random scenarios | 45 |
| Cases with greater myopic cumulative recourse | 37 of 45 |
| Constructed lookahead cases | 54 |
| Public-preference projections | 36 |

## Visual evidence

<p align="center">
  <img src="figures/lookahead_cumulative_recourse_v1.png" alt="Numerical results from the associated manuscript" width="88%" />
</p>

<p align="center"><sub>Archived manuscript figure; no scientific results have been redrawn or altered.</sub></p>

## Reviewer map

| Evidence or material | Data location |
|---|---|
| Feasibility and objective agreement | [CSV](data/summary_all.csv) |
| Two-reference stability | [CSV](data/random_two_shock.csv) |
| Preference-budget frontier | [CSV](data/factorial_frontier_exact_points.csv) |
| Constructed cumulative-recourse comparison | [CSV](data/constructed_cumulative_gap.csv) |
| Myopic versus full-information repair | [CSV](data/random_offline_two_shocks.csv) |
| Effect of lookahead | [CSV](data/rolling_lookahead_constructed.csv) |
| Published allocation comparison | [CSV](data/native_published_two_shock_comparison.csv) |
| Public-preference projection | [CSV](data/native_public_preference_two_shock.csv) |
| Data description | [Data documentation](docs/DATA_DESCRIPTION.md) |
| Figures | [Figure collection](figures/) |
| File integrity | [SHA-256 manifest](MANIFEST.csv) |

## Data availability

The selected machine-readable results support inspection of reported numerical findings and recalculation of summary statistics using standard spreadsheet or statistical software. Start with the relevant CSV in the reviewer map, read its column headings alongside the manuscript, and compare totals or grouped summaries with the reported values.

Research implementation code, raw third-party archives and internal development materials are not distributed. Requests for additional material may be directed to the corresponding author, subject to availability and applicable permissions.

The versioned data snapshot contains the same numerical files as v1.0.0; v1.0.1 improves documentation and visual presentation only.

## Scientific scope and limitations

All placement histories and capacity shocks are synthetic. Public anonymized preference ratings inform only selected projections. No actual institutional revision history, identifiable student records or third-party source archives are distributed. The published allocation methods have different objectives from dynamic repair.

## Citation

Please cite the associated manuscript when available and the versioned data artifact:

> Gusai, S. (2026). *Lexicographic Elective Repair and Cumulative Recourse under Successive Capacity Shocks — Research data companion*. GitHub, v1.0.1. https://github.com/SunilgarGusai/Elective-Repair-Reproducibility/tree/v1.0.1

See [CITATION.cff](CITATION.cff).

---

<p align="center"><strong>Sunilgar Gusai</strong><br/>
Faculty of Computer Applications, Marwadi University<br/>
Rajkot, Gujarat, India</p>

<p align="center">
  <a href="https://sunilgargusai.github.io/sunilgar-portfolio/">Academic portfolio</a> ·
  <a href="https://github.com/SunilgarGusai">GitHub profile</a> ·
  <a href="https://orcid.org/0009-0004-0739-4812">ORCID</a>
</p>
