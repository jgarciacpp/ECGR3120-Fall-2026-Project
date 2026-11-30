# Magnetically Steered Cardiac Ablation — End-to-End Simulation

**Course:** ECGR 3120: Electromagnetic Fields and Waves (Fall 2026)  
**Institution:** University of North Carolina at Charlotte  
**Instructor:** Soumitra R. Joy, Ph.D.  
**Author:** Juan Garcia-Suarez

## Overview
End-to-end Python simulation of a remote-navigation cardiac catheter ablation system, modeling both magnetostatic aiming (Helmholtz coil field synthesis, equivalent-loop tip force/torque, and coil thermal/mechanical budgeting) and quasi-static RF conduction in tissue (axisymmetric finite-volume solution of $\nabla \cdot (\sigma \nabla V) = 0$ across a blood–myocardium interface).

## Repository Structure
- `emlab/` — Core physics package
  - `constants.py`, `geometry.py`, `plotting.py`, `warmup.py` — Provided constants, device/tissue dataclasses, plotting helpers, and warmup reference
  - `magnetostatics.py` — Milestone 1: vectorized Biot–Savart solver, Helmholtz pair field, closed-form checks, and working-volume uniformity
  - `steering.py` — Milestone 2: tip dipole moment, equivalent bound-current loop, Lorentz force/torque integrals, and shaft torque-balance solver
  - `thermal.py` — Milestone 3: winding resistance, per-turn $I^2R$ Joule dissipation, current density, inter-coil attractive force, and lumped free-convection temperature rise
  - `conduction.py` — Milestone 4: axisymmetric finite-volume solver with harmonic-mean face conductances, electrode impedance, myocardial power split, and iso-power lesion volume
- `tests/` — 29 `pytest` acceptance tests validating every solver against closed-form analytical limits
- `scripts/` — Milestone driver scripts that print terminal summaries and export plots into `figures/`
- `figures/` — Generated Milestone 0–5 PNG plots (`m0_warmup.png`, `m1_navigation_field.png`, `m2_steering.png`, `m3_coil_budget.png`, `m4_tissue.png`, `m5_system.png`)
- `requirements.txt` — Python package dependencies

## Setup & Installation
From the repository root, create a virtual environment and install the required dependencies:

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt

**Linux/macOS:**
```terminal
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt