<div align="center">

<img src="assets/header.svg" width="100%" alt="Raina Liu — Reliability · Verification · Reproducible science" />

<a href="https://github.com/Raina-ya">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=720&lines=A+system+can+look+successful+while+its+state+has+degraded.;I+build+experiments+that+make+that+gap+measurable.;Hypotheses+first+%C2%B7+fully+regenerable+%C2%B7+honestly+labeled." alt="Typing tagline" />
</a>

<br/>

<a href="https://doi.org/10.5281/zenodo.24360451"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24360451-a78bfa?style=for-the-badge&labelColor=0a0f1f" alt="Software DOI"/></a>
<a href="https://osf.io/y7m29/"><img src="https://img.shields.io/badge/OSF-preregistered-5eead4?style=for-the-badge&logo=osf&logoColor=white&labelColor=0a0f1f" alt="OSF preregistered"/></a>
<a href="https://doi.org/10.5281/zenodo.24443391"><img src="https://img.shields.io/badge/DOI-10.5281%2Fzenodo.24443391-f0abfc?style=for-the-badge&labelColor=0a0f1f" alt="sense-correct-abstain DOI"/></a>
<a href="https://github.com/Raina-ya/sense-correct-abstain/blob/main/followup/ibm-hardware-pilot/RESULTS.md"><img src="https://img.shields.io/badge/IBM_Quantum-2_hardware_studies-fbbf24?style=for-the-badge&logo=ibm&logoColor=white&labelColor=0a0f1f" alt="Two hardware studies"/></a>

</div>

<br/>

## ⚛️ What I work on

My research looks at **reliability and verification**: the cases where a result passes one metric while the thing it was supposed to measure has already gone wrong. So far my testbed has been **noisy quantum computation** — error mitigation, runtime detection, decision policies, and the metadata those decisions rest on. I combine analytic derivation, numerical simulation, regression tests, and preregistration so that every claim can be checked end to end, and I publish negative results with the same care as positive ones.

## 🧭 Research arc

<p align="center">
  <img src="assets/pipeline.svg" width="100%" alt="Research arc: 01 Benchmark (adaptive-qem-benchmark) → 02 Detect (bias-probe-visibility) → 03 Decide (sense-correct-abstain) → 04 Audit (quantum-calibration-staleness)" />
</p>

## 🔬 Projects

<a href="https://github.com/Raina-ya/bias-probe-visibility">
  <img src="assets/card-bias-probe.svg" width="100%" alt="bias-probe-visibility — complete, v1.1. Runtime probe rule reduced false certification by +0.0080 on a 100-graph holdout; hardware addendum on ibm_marrakesh with 0 of 56 readout tests rejected; paper v4.2 with 80 verified citations." />
</a>

<p align="center">
  <a href="https://github.com/Raina-ya/bias-probe-visibility/blob/main/paper/main_v4.pdf"><b>📄 Paper</b></a> ·
  <a href="https://github.com/Raina-ya/bias-probe-visibility/tree/main/docs/results"><b>📊 Results</b></a> ·
  <a href="https://doi.org/10.5281/zenodo.24362003"><b>🏷️ v1.1 DOI</b></a>
</p>

<a href="https://github.com/Raina-ya/adaptive-qem-benchmark">
  <img src="assets/card-adaptive-qem.svg" width="100%" alt="adaptive-qem-benchmark — 144 operating cells; raw estimation won in 77; 179 of 432 mitigated summaries had worse RMSE than raw; documented hardware no-go." />
</a>

<p align="center">
  <a href="https://github.com/Raina-ya/adaptive-qem-benchmark/blob/main/slides/qem_project_slides.pdf"><b>🎞️ Slides</b></a> ·
  <a href="https://github.com/Raina-ya/adaptive-qem-benchmark/blob/main/docs/hardware_readiness_review.md"><b>🛑 Hardware review</b></a> ·
  <a href="https://github.com/Raina-ya/adaptive-qem-benchmark/blob/main/results/processed/final_evidence_matrix_v1.csv"><b>🧾 Evidence matrix</b></a>
</p>

<a href="https://github.com/Raina-ya/sense-correct-abstain">
  <img src="assets/card-sca.svg" width="100%" alt="sense-correct-abstain — complete, v1.0. Four prelocked gates (1A fail, 1B pass, 2 pass, 3 fail), stopped at M6; IBM hardware pilot HW-P1 found precision inconclusive; 62-slide talk and technical report." />
</a>

<p align="center">
  <a href="https://github.com/Raina-ya/sense-correct-abstain/blob/main/paper/technical_report_v1.pdf"><b>📄 Technical report</b></a> ·
  <a href="https://github.com/Raina-ya/sense-correct-abstain/blob/main/presentation/slides.pdf"><b>🎞️ 62-slide talk</b></a> ·
  <a href="https://github.com/Raina-ya/sense-correct-abstain/blob/main/followup/ibm-hardware-pilot/RESULTS.md"><b>🖥️ IBM pilot</b></a> ·
  <a href="https://github.com/Raina-ya/sense-correct-abstain/blob/main/docs/claim_ledger.md"><b>📒 Claim ledger</b></a>
</p>

<a href="https://github.com/Raina-ya/quantum-calibration-staleness">
  <img src="assets/card-qcs.svg" width="100%" alt="quantum-calibration-staleness — in progress, pre-registration. Audits how far backend calibration timestamps understate benchmark age; 160 screened records, 13 close papers, two blind windows." />
</a>

<p align="center">
  <a href="https://github.com/Raina-ya/quantum-calibration-staleness/blob/main/docs/protocol_freeze_candidate.md"><b>🧊 Protocol candidate</b></a> ·
  <a href="https://github.com/Raina-ya/quantum-calibration-staleness/blob/main/docs/decision_log.md"><b>🧭 Decision log</b></a> ·
  <a href="https://github.com/Raina-ya/quantum-calibration-staleness/blob/main/docs/collision_check_route_b.md"><b>🔍 Prior-art check</b></a>
</p>

## 🗓️ Recent milestones

| Date | Milestone |
| :--- | :--- |
| **2026‑12‑01** | `quantum-calibration-staleness` — pre-freeze verification, claim audit, and OSF registration packet prepared |
| **2026‑11‑30** | `quantum-calibration-staleness` — started; scope narrowed to a technical note after a prior-art collision check |
| **2026‑11‑23** | `sense-correct-abstain` — technical report, 62-slide talk, and locked IBM hardware pilot (HW-P1) reported |
| **2026‑11‑22** | `sense-correct-abstain` — v1.0.0 archived on Zenodo with the full negative result and errata trail |
| **2026‑11‑19** | `bias-probe-visibility` — v1.1 released with a first hardware addendum on `ibm_marrakesh`; registered prediction held |
| **2026‑11** | `adaptive-qem-benchmark` — selector audit and hardware readiness review concluded as documented no-gos |

## 🧰 Toolkit

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Qiskit-6929C4?style=for-the-badge&logo=qiskit&logoColor=white" alt="Qiskit"/>
  <img src="https://img.shields.io/badge/Qiskit_Aer-8a3ffc?style=for-the-badge&logo=qiskit&logoColor=white" alt="Qiskit Aer"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" alt="Matplotlib"/>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest"/>
  <img src="https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white" alt="LaTeX"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/Zenodo-1682D4?style=for-the-badge&logo=zenodo&logoColor=white" alt="Zenodo"/>
</p>

## 📐 Research standards

> **Hypotheses first** — questions, predictions, and stopping rules are frozen before an experiment runs.<br/>
> **Fully regenerable** — every figure, table, and paper number is rebuilt from committed code and results.<br/>
> **Negative results stay** — no-go reviews and methods that lost are kept on the record.<br/>
> **Honest labeling** — results are classical or noisy simulation unless explicitly marked as hardware.

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Raina-ya/Raina-ya/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Raina-ya/Raina-ya/output/snake.svg" />
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/Raina-ya/Raina-ya/output/snake.svg" width="100%" />
</picture>

<sub>⟨ψ| measured, not assumed |ψ⟩</sub>

</div>

<!-- profile v2 · 2026-11 -->
