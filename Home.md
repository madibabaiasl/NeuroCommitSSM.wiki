# NeuroCommitSSM: Decision-Centric Shared Autonomy for Safe Assistive Manipulation via EEG–EMG–ET Commit Readiness


**NeuroCommitSSM** is a decision-centric shared autonomy framework for assistive robotic manipulation that predicts **commit readiness** (i.e., *when to execute*) from synchronized **EEG–EMG–Eye Tracking (ET)** signals and gates robot motion using **dwell/hysteresis** and a feasibility-checked **HOLD–ASSIST–COMMIT (HAC)** supervisor.

---

## Quick links (Paper / Code / Video)
- **Project page (paper/code/video for now):** https://github.com/madibabaiasl/NeuroCommitSSM/tree/main

---

## Overview
NeuroCommitSSM addresses a core deployment failure mode in biosignal-driven assistive robotics: **window-level intent confidence is not the same as safe commit-to-execute readiness**. Instead of triggering motion from a raw classifier score, NeuroCommitSSM learns a continuous readiness signal and converts it into stable commit events, then **requires feasibility** (perception + robot-state checks) before executing.

![NeuroCommitSSM overview](https://raw.githubusercontent.com/madibabaiasl/NeuroCommitSSM/main/Figures/modeltoexperiment.png)

---

## What’s new / Why it matters
### Decision-centric “commit readiness” (not just intent)
- Predicts a continuous **commit readiness** score `c_t ∈ [0,1]`
- Converts readiness into discrete **commit events** using:
  - **Dwell** (must stay high for N windows)
  - **Hysteresis** (separate commit-on/off thresholds)
- Designed to minimize **REST false commits** and reduce **state flapping**

### Feasibility-gated shared autonomy (HAC)
Even with correct intent, execution may be infeasible (occlusions, unreachable pose, collision risk, joint limits). HAC initiates motion only when:
- `gate(c_t) = 1` (**user readiness is sustained**), AND
- `f_cv(t) = 1` (**perception feasibility**), AND
- `f_robot(t) = 1` (**IK + collision-free plan + limits**)

![Tri-modal pipeline](https://raw.githubusercontent.com/madibabaiasl/NeuroCommitSSM/main/Figures/tri-modalsafety-awarepipeline.png)

---

## System components (high-level)
### 1) Tri-modal sensing
- EEG (8ch @ 250 Hz), EMG (4ch), Eye Tracking features (ET)
- Time-aligned and windowed (2.0 s windows, 0.25 s stride)

### 2) NeuroCommitSSM model
- Modality-specific encoders (EEG / EMG / ET)
- Reliability-aware fusion + dominance regularization
- Outputs:
  - **Action**: REST vs ACTION
  - **Task**: T1–T5 (for ACTION)
  - **Commit readiness**: continuous `c_t`

![Model architecture](https://raw.githubusercontent.com/madibabaiasl/NeuroCommitSSM/main/Figures/TNeuroCommitSSM.png)

### 3) HAC Supervisor (ROS2)
A three-state supervisor couples user readiness + feasibility:
- **HOLD:** wait / suppress transients / monitor feasibility
- **ASSIST:** prepare motion only when feasibility is stable (anti-flap safeguards)
- **COMMIT:** execute while continuously monitoring feasibility; abort/recover on failure

---

## Dataset (summary)
- **Participants:** N = 32 total
  - **LOSO development:** 30 subjects
  - **Robot evaluation:** 2 held-out subjects
- **Tasks:** five ICF-aligned ADL tasks (T1–T5), plus REST
- **Labels:** REST/ACTION and task labels; onset-aware supervision used for readiness learning

> More dataset details (sensors, protocol, labeling, splits) can be placed on a separate Wiki page: **Dataset**.

---

## Evaluation protocol (summary)
### Offline robustness evaluation
- **LOSO** cross-validation (subject-independent)
- **Sensor dropout scenarios:** S0–S6 (tri-modal → single-modality)
- Decision-quality metrics emphasize deployment safety/stability:
  - **FP/1k REST** (false commit events per 1000 REST windows)
  - **Flaps/min** (state toggles per minute)

### System-level validation (robot)
- **Kinova Gen3** + ROS2 HAC supervisor
- **Hardware-in-the-loop (HIL) replay** of recorded biosignals through the full perception/planning/gating pipeline
- Supervisor ablations (e.g., commit-only, feasibility-only, HOLD/COMMIT, full HAC)

---

## Repository structure (suggested wiki description)
- `Figures/` — paper figures used in this wiki and manuscript  
- `src/` or `code/` — model training/evaluation (if applicable)  
- `ros2/` — HAC supervisor + integration (if applicable)  
- `data/` — dataset utilities or download instructions (if applicable)  

> Update this section after you finalize the exact folder names in the repo.

---

## How to cite
we will update it

```bibtex
@inproceedings{sultan2026neurocommitssm,
  title     = {NeuroCommitSSM: Decision-Centric Shared Autonomy for Safe Assistive Manipulation via EEG--EMG--ET Commit Readiness},
  author    = {Sultan, Tipu and Sangani, Param and Cool, Kody and Sikorski, Pascal and Liu, Guangping and Akbarpour, Hadi and Babaiasl, Madi},
  booktitle = {IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)},
  year      = {2026},
  note      = {Under review}
}