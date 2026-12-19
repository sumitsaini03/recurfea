# RecurFEA: Diagnostic-Guided Recursive Finite Element Simulation Using LLM Agents

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
<!-- Replace with your Zenodo badge after your first GitHub Release:
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)
-->

**Author:** Sumit Saini · Department of Mechanical Engineering, Delhi Technological University (DTU)

## Research Question

Under an equal finite-element solver budget, does an LLM agent executing **recursive simulation**—reading structured solver failure diagnostics and recursively triggering guardrailed geometry updates plus fine-mesh verification—converge to a constraint-satisfying mechanical design in fewer runs than Bayesian optimization (Optuna) and random search, and does that advantage scale with parameter count?

## Two-Level Recursive Architecture

Unlike single-pass or proprietary-solver prototypes, **RecurFEA** uses a fully open-source physics stack (**CalculiX** + **Gmsh** via **pygccx**) organized into two nested loops:

1. **Inner Diagnostic Recursion (Coarse-to-Feasible Loop):**
   - Runs parametric 3D FEA and extracts a structured JSON failure report (violated constraints, peak von Mises stress coordinates, max deflection margin, and local parameter sensitivities).
   - Feeds the diagnostic JSON to an LLM agent, which proposes bounded dimensional updates while guarding against invalid geometry or cyclic edits.
2. **Outer Verification Recursion (Multi-Fidelity Gate):**
   - Whenever a candidate satisfies all engineering constraints on the working mesh, the harness recursively launches a refined-mesh simulation (and analytic mechanics cross-check where applicable) before accepting the design as valid.

## Benchmark Design

| Component | Specification |
| :--- | :--- |
| **Solver & Mesher** | CalculiX (`ccx`) + Gmsh (`pygccx` Python bridge) |
| **Parametric Parts** | Cantilever bracket, plate with a hole, L-bracket (scaling parameter dimensionality) |
| **Methods Compared** | RecurFEA LLM agent, Bayesian Optimization (Optuna), Random Search |
| **Control Condition** | Shuffled-diagnostic LLM control (verifies causal use of solver feedback) |
| **Statistical Rigor** | Equal solver budget across methods; ≥10 random seeds per method per part; full raw run logs |
| **Models Evaluated** | Open-weight local models + frontier API models |

## Repository Structure

```text
recurfea/
├── benchmarks/          # Parametric Gmsh/CalculiX geometries & constraint specs
├── solver/              # CalculiX runner, mesh refinement & JSON diagnostic extractor
├── agents/              # Recursive LLM agent loop, guardrails & shuffled-feedback control
├── baselines/           # Equal-budget Optuna (Bayesian opt) & random search runners
├── evaluation/          # Multi-seed runner, convergence plots & variance tables
├── CITATION.cff         # Machine-readable software citation metadata
├── LICENSE              # Apache-2.0 open-source license
└── requirements.txt     # Python dependencies
```
