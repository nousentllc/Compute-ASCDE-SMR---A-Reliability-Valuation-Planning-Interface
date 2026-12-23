# Nous Enterprises — UEVF / Compute-ASCDE

## Research guide

Reviewed 23 December 2026 · [Source revision 8b1b55e98](https://github.com/nousentllc/Compute-ASCDE-SMR---A-Reliability-Valuation-Planning-Interface/tree/8b1b55e98a10d21d34d82c1d2fb5d4e42e3032f1)

### Manuscript and publication

[Compute, ASCDE and the SMR planning interface](Compute-ASCDE-SMR.tex) is available as manuscript source. The [catalog](docs/ARTIFACT_CATALOG.md) records the gap in compiled coverage.

### Findings and implications

Two facilities with the same average demand may deliver different useful work and tolerate different interruptions. Goodput and workload stiffness affect the value of serving each load.

### Verification and Lean coverage

The planning equations connect workload and energy assumptions in model scenarios. This repository contains no Lean proof files.

### Negative results and counterexamples

A load factor alone loses the timing and cost of interrupting a compute sprint.

### Open questions

How much of the ranking survives measured workloads and uncertainty in interruption penalties?

### Versions and reproduction

Vary tokens per facility joule and the interruption penalty separately while holding the power budget fixed. [Recorded file identities](docs/artifact-manifest-2026-12-13.json)

## Manuscripts and preservation · December 13, 2026

[Manuscript and PDF catalog](docs/ARTIFACT_CATALOG.md) · [File identities and compilation gaps](docs/artifact-manifest-2026-12-13.json).

The committed manuscript sources are indexed with their exact identities. A fresh compiled PDF was not established in this reconciliation; the catalog records the observed dependency or build gap.


This repository hosts the working research stack behind **UEVF** and **Compute-ASCDE**: a reliability-complete valuation and planner interface for AI campuses, interconnection decisions, and grid-constrained power procurement.

The core thesis is simple: **MW-block planning fails for modern compute**. What matters is the joint geometry of (i) **goodput conversion** (useful tokens per facility joule), (ii) **workload stiffness** (cost + reliability penalty of interruption), and (iii) **temporal densification / sprinting**, because these primitives determine **seasonal tail coincidence** with scarcity hours and therefore the **reliability externality** imposed on the grid.

## What’s inside
- **Compute-ASCDE (AI)**: present value of total system cost divided by present value of survival-weighted reliable intelligence delivered.
- **Tranche control model**: explicit decomposition into stiff vs flexible compute with auditable controls and contract mapping.
- **Reliability translation layer**: MRV / eMRV shadow pricing via EUE (and seasonal tail event conditioning), suitable for insertion into fractional programs (e.g., Dinkelbach form).
- **Grid interface operators**: deliverability treated as an **active constraint geometry** (PTDF/interface binding sets), not a scalar factor.
- **SMR coupling interface (optional)**: SMR as boundary-condition state that restricts feasible control trajectories (minimum generation, ramp, availability, islanding, heat rejection, governance constraints).

## Why this matters
For hyperscale compute, the dominant planning risk is not “average energy cost”—it is **tail alignment**:
- queue delay vs silicon time,
- sprint coincidence with scarcity regimes,
- and feasibility constraints that turn “cheap” power into **non-deliverable** or **non-dispatchable** value.

This stack is intended to be **planner-usable**: it prioritizes explicit state, admissible control sets, and auditable assumptions over black-box claims.

## Status
Active research and tooling. The goal is a clean, reproducible interface suitable for:
- scenario sweeps,
- Monte Carlo evaluation,
- and decision support under ISO/RTO deliverability and reliability constraints.

## Project files

The [planning manuscript](Compute-ASCDE-SMR.tex) is the research artifact here. The scenario tools described above are development goals.

## Citation / attribution
If you use this framework in analysis, benchmarking, or planning work, cite the relevant manuscript(s) in `papers/` and reference this repository as the implementation/workbench.

## Contact
Justin Candler — Nous Enterprises LLC  
Email: nousentllc@gmail.com
