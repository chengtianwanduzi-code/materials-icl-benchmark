# Transparent In-Context Learning and Cross-Material Post-Cutoff Benchmarking for Materials Property Prediction

**Research progress preview · 9 December 2026 · Manuscript in preparation**

We investigate whether general-purpose language models using zero-training in-context learning (ICL) can match or surpass domain-specialized materials models under **strict temporal and material isolation**, and whether structured first-order reasoning plus systematic prediction residuals ($P_{\text{obs}} = \hat{P}_{\text{1st-order}} + r_{\text{discovery}}$) enable blind scientific discovery on genuinely unseen post-cutoff materials.

---

## 1. Cross-Material Peer Comparison Matrix (Author-Aligned, 169/169 Cells)

Under identical public training splits, static benchmark inputs, and strict post-cutoff external cohorts (**463 evaluation states across 143 distinct materials, 43 sources, and 11 properties**), we compare 7 LLM configurations (full-context ICL, retrieval ICL, and no-example direct prediction across GPT and DeepSeek families) against **17 author-aligned peer and traditional baselines** (`42/42` specialized model–property configurations aligned to original paper architectures, optimizers, and schedules; 3 independent repeats per cell).

> **Figure downloads**: [English PNG](figures/fig1_strict_ood_comparison_matrix.png) · [English Vector PDF](figures/fig1_strict_ood_comparison_matrix.pdf) · [**中文矩阵图 (PNG)**](figures/fig1_strict_ood_comparison_matrix_zh.png) · [中文矢量版 (PDF)](figures/fig1_strict_ood_comparison_matrix_zh.pdf)

![Strict Temporal & Material Isolation Benchmark — RMSE Best-Score Matrix](figures/fig1_strict_ood_comparison_matrix.png)

### Key Findings from the Strict Isolation Matrix

- **Strong cross-domain competitiveness**: **Sol (Full-Context ICL)** ranks **#1 overall on 5/11 properties (45.5%)** and **outperforms the best author-aligned peer baseline on 8/11 properties (72.7%)**; **Sol (Retrieval ICL)** likewise beats the best peer on **8/11 (72.7%)**, followed by **DeepSeek V4 Pro** (**7/11, 63.6%**) and **GPT-6-Luna** (**6/11, 54.5%**).
- **Clear physical domain stratification**:
  - **Alloys (4/4 wins by large margins)**: On composition-driven mechanical properties, Sol Full-Context ICL substantially outperforms the best author-aligned numerical peers (Roost / CrabNet): Yield strength **288.7 vs. 533.6 MPa**, UTS **379.6 vs. 543.4 MPa** (Direct: **373.1 MPa**), Elongation **9.39 vs. 22.37%**, Vickers hardness **173.5 vs. 201.9 HV**.
  - **Polymers (3/4 wins)**: LLM ICL outperforms author-aligned polymer foundation models (polyBERT, TransPolymer, MMPolymer, PerioGT, MolCLR, Uni-Mol) on $T_g$ (**29.13 vs. 38.49 K**), experimental density (**0.1358 vs. 0.421 g/cm³**), and experimental refractive index (**0.0333 vs. 0.1147**), while Random Forest leads the small $T_m$ cohort (**23.23 K**, $n=6, m=4$).
  - **Inorganic crystals (3D elastic geometry boundary)**: Dedicated 3D crystal graph networks remain superior on 3D elastic tensors—**ALIGNN** leads bulk modulus (**13.52 GPa**) and **Matformer** leads shear modulus (**13.81 GPa**)—highlighting where explicit 3D periodic geometry still dominates text-serialized inputs.

| Detailed Numerical Tables | Description | Link |
| --- | --- | --- |
| **Shared training splits (author-aligned)** | Complete 169/169 mean ± SD RMSE table across all 11 properties and 24 models | [shared-training.md](results/shared-training.md) |
| **Prior-study reference training pools** | Comparison using each property's corresponding published reference dataset | [reference-training.md](results/reference-training.md) |

---

## 2. ChemReason-ICL v2 Development Pilot — Nested Calibration & Context Controls

To test whether structured neighbor-difference reasoning and nested calibration improve over full-context ICL without leakage, we ran a controlled 4-fold development pilot on **Alloy Hardness ($n=290$)**, **Alloy UTS ($n=214$)**, and **Polymer $T_g$ ($n=240$)** using `GPT-5.6 Sol` and `DeepSeek V3.2` (external strict OOD cohorts remained 100% sealed).

> **Figure downloads**: [PNG](figures/fig2_chemreason_v2_pilot.png) · [Vector PDF](figures/fig2_chemreason_v2_pilot.pdf)

![ChemReason-ICL v2 Four-Fold Development Pilot](figures/fig2_chemreason_v2_pilot.png)

- **Nested-calibrated fusion (Method C)**: Significantly reduces Alloy Hardness RMSE for **both** models (`GPT-5.6 Sol`: **155.53 → 141.05 HV**, **−9.3%**, 95% CI `[−20.77, −8.21]`; `DeepSeek V3.2`: **188.95 → 163.04 HV**, **−13.7%**, 95% CI `[−33.13, −18.67]`). For the weaker backbone (`DeepSeek V3.2`), Method C also improves UTS (**−5.2%**) and $T_g$ (**−6.0%**); for `GPT-5.6 Sol`, UTS and $T_g$ paired CIs cross zero.
- **Mechanistic sanity checks**: Under equal-batch training-label shuffling, **5/6** model–property pairs degrade sharply (up to **+108.8%** on Sol HV and **+143.3%** on DeepSeek $T_g$), confirming genuine context utilization; Sol independent bidirectional antisymmetry pass rates rose from **43.3% → 71.7%** (HV) and **61.7% → 76.7%** ($T_g$).

---

## 3. Next-Generation Post-Cutoff (`> 2026-02-28`) Multi-System OOD Benchmark (`v2.0.0` & `v2.1.0`)

To eliminate pretraining-cutoff ambiguity across modern multi-family LLMs and broaden experimental diversity beyond the `v1.0.0` 463-state cohort, we built and sealed a deterministic post-cutoff OOD benchmark (**knowledge cutoff `2026-02-28`**, publication window **`2026-03-01` – `2026-11-26`**) spanning **Organic Photophysics**, **Alloys**, **Inorganic Non-Metallic Glasses**, and **Homopolymers**.

> **Figure downloads**: [PNG](figures/fig3_ood_v2_benchmark_coverage.png) · [Vector PDF](figures/fig3_ood_v2_benchmark_coverage.pdf) · [Protocol & Full Breakdown](results/ood-v2-benchmark.md)

![Post-Cutoff Cross-Material OOD Benchmark Coverage](figures/fig3_ood_v2_benchmark_coverage.png)

- **Sealed `v2.0.0` baseline (2026-12-08)**: **525** verified primary experimental observations across **173** unique materials/formulations, **76** DOIs, **4** material families, and **13** experimental properties (`0` cross-queue duplicates, `517/517` physical blind-audit archives verified, `4,200/4,200` blind-field injection tests rejected).
- **Ongoing `v2.1.0` deep-mine & prior-art verification**:
  - **Locked**: Inorganic Glasses doubled from **`49 → 101` (+52)**—including $T_g$ **`11 → 34`** and Young's modulus **`1 → 13`**—and Organic Photophysics expanded **`344 → 381` (+37)**.
  - **Finalizing**: Alloys & Polymers have **`+26`** itemized additions (`102 → 126` Alloys, `30 → 32` Polymers) plus **`+7`** additional institutional-PDF alloy verifications currently completing final ledger closeout.

---

## Scope & Transparency Notes

1. **Cohort distinction**: Section 1's 169/169 matrix evaluates the completed `v1.0.0` strict isolation cohort (463 states / 143 materials). Full multi-family LLM and peer re-evaluation on the expanded post-`2026-02-28` four-system benchmark (`v2.0.0` / `v2.1.0`) is the immediate next milestone after `v2.1.0` freeze.
2. **Small-sample endpoints in `v1.0.0`**: Several `v1.0.0` endpoints have small material counts (e.g., $T_m$: $m=4$; crystal moduli: $m=7$; PBE band gap: $m=9$, with 7 zero-gap metals). Tables report both evaluation states ($n$) and distinct materials ($m$).
3. **Blind-test protection**: Ground-truth labels for `v2.0.0`/`v2.1.0` and isolated `blind_audit_only/` archives are withheld from this public repository until evaluation completion.
