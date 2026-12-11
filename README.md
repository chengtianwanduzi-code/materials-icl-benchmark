# Transparent In-Context Learning and Cross-Material Post-Cutoff Benchmarking for Materials Property Prediction

**Research progress preview · 11 December 2026 · Manuscript in preparation**

We investigate whether general-purpose language models using zero-training in-context learning (ICL) can match or surpass domain-specialized materials models under **strict temporal and material isolation**, and whether structured first-order reasoning plus systematic prediction residuals ($P_{\text{obs}} = \hat{P}_{\text{1st-order}} + r_{\text{discovery}}$) enable blind scientific discovery on genuinely unseen post-cutoff materials.

---

## 1. Cross-Material Peer Comparison Matrix (Author-Aligned, 169/169 Cells)

Under identical public training splits, static benchmark inputs, and the historical r34 strict-isolation cohort (**463 measurement states across 143 distinct materials, 43 sources, and 11 properties**), we compare 7 LLM configurations (full-context ICL, retrieval ICL, and no-example direct prediction across GPT and DeepSeek families) against **17 author-aligned peer and traditional baselines** (`42/42` specialized model–property configurations aligned to original paper architectures, optimizers, and schedules; 3 independent repeats per cell).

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

## 3. Post-Cutoff Cross-Material OOD Benchmark v2.1.0

The benchmark pairs primary experimental measurements with static material inputs. The knowledge cutoff is **28 February 2026** and the fixed source window runs from **1 March to 26 November 2026**. The release was registered on **11 December 2026**.

![Post-cutoff cross-material validation coverage](figures/fig3_ood_v2_benchmark_coverage.png)

[Figure PNG](figures/fig3_ood_v2_benchmark_coverage.png) · [Vector PDF](figures/fig3_ood_v2_benchmark_coverage.pdf) · [Coverage, endpoint criteria, and release history](results/ood-v2-benchmark.md)

- **Default leaderboard** — **797** primary experimental observations from **122** source DOIs across **9 properties and 3 material systems**. Organic photophysics contributes 381, alloys 326, and inorganic glasses 90.
- **Archived endpoints** — **50** verified observations from **8** source DOIs across **4 properties** with limited sample or source coverage. Another three endpoints have zero eligible observations.
- **Isolation checks** — All 847 retained observations were checked against **52 pinned public training and validation assets** and the applicable SciGlass and Deep4Chem references. The registered identity checks found zero exact or near overlaps.

---

## Scope & Transparency Notes

1. The historical r34 matrix in Section 1 uses **463 measurement states across 11 properties**. The separately registered **v1.0.0** release contains **507 states**. The r34 scores describe its own cohort.
2. The **v2.0.0** release contains **525** observations across **13** experimental properties. The **v2.1.0** leaderboard shown above uses its own post-cutoff cohort. No v2.1.0 model scores are reported here.
3. The preview contains aggregate coverage. Sample-level labels, identities, and audit records are held in the private evaluation package.
