# Data and software availability

This repository contains adaptive-sampling campaign code and GROMACS templates for MOAS / TAPS.

The curated JCIM manuscript deposit (protocol definitions, offline evaluation scripts, representative `.mdp` templates, and compact campaign-level tables) is:

https://github.com/liying0128/segment-aware-adaptive-md-eval

Repository: https://github.com/liying0128/TAPS  
License: MIT (`LICENSE`).

## What remains in this repository

| Item | Location |
|---|---|
| Production adaptive loops | `taps-gromacs/stage13_cln025_discover.py`, `moas-adk/stage_adk_discover.py`, `moas-mbp/stage_mbp_discover.py` |
| MDP templates | `moas-adk/shared/mdp/`, `moas-mbp/shared/mdp/`, and MDP files under `taps-gromacs/` |
| AdK LID/NMP helpers | `moas-adk/adk_angles.py`, `moas-adk/systems/adk/angle_refs.json` |
| MBP domain/hinge helpers | `moas-mbp/mbp_cvs.py`, `moas-mbp/systems/mbp/cv_refs.json` |
| kNN-AS runners | `moas-knn/`, `moas-adk/knn_as.py` |

## What is not in git

Full GROMACS trajectories, checkpoints, and per-frame `cvs.npz` are hundreds of gigabytes (`*.xtc`, `*.tpr`, `analysis/` are gitignored). They are available from the corresponding author on request.

## Software versions used for production MD

- GROMACS 2024.3 (GPU builds on the lab machines) and GROMACS 2025.1 on the writing workstation
- Force field AMBER99SB-ILDN, water TIP3P
- Python 3 with NumPy (ranking / CVs)
- See `requirements.txt` for the analysis stack

## Suggested Data and Software Availability statement (manuscript)

Protocol definitions, evaluation code, representative GROMACS run-input templates, and compact campaign-level tables are deposited at https://github.com/liying0128/segment-aware-adaptive-md-eval. Adaptive-campaign drivers and system-specific helpers are available at https://github.com/liying0128/TAPS. Full MD trajectories are available from the corresponding author upon request.
