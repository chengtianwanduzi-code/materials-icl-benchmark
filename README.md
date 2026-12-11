# Transparent In-Context Learning and Cross-Material Post-Cutoff Benchmarking for Materials Property Prediction

**Research progress preview · 11 December 2026 · Manuscript in preparation**

We investigate whether general-purpose language models using zero-training in-context learning (ICL) can match or surpass domain-specialized materials models under strict temporal and material isolation, and how material-state observability and static-input identifiability govern what models learn from examples on unseen post-cutoff materials.

---

## 1. Cross-Material Peer Comparison Matrix (Author-Aligned, 169/169 Cells)

Under identical public training splits, static benchmark inputs, and the historical `r34` strict-isolation cohort (**463 measurement states across 143 distinct materials, 43 sources, and 11 properties**), we compare 7 language-model configurations (full-context ICL, retrieval ICL, and no-example direct prediction across GPT and DeepSeek families) against **17 author-aligned peer and traditional baselines** (42 specialized model-property configurations aligned to original paper architectures, optimizers, and schedules; 3 independent repeats per cell).

> **Figure downloads**: [English PNG](figures/fig1_strict_ood_comparison_matrix.png) · [English Vector PDF](figures/fig1_strict_ood_comparison_matrix.pdf) · [**中文矩阵图 (PNG)**](figures/fig1_strict_ood_comparison_matrix_zh.png) · [中文矢量版 (PDF)](figures/fig1_strict_ood_comparison_matrix_zh.pdf)

![Strict Temporal & Material Isolation Benchmark: RMSE Best-Score Matrix](figures/fig1_strict_ood_comparison_matrix.png)

### Summary of the Historical Strict-Isolation Matrix

- **Cross-property rankings**: `Sol` (full-context ICL) ranks first overall on **5/11 properties (45.5%)** and achieves lower RMSE than the best evaluated specialized baseline on **8/11 properties (72.7%)**; `Sol` (retrieval ICL) likewise leads the best peer on **8/11 (72.7%)**, followed by `DeepSeek V4 Pro` (**7/11, 63.6%**) and `GPT-6-Luna` (**6/11, 54.5%**).
- **Domain stratification and prior-versus-example effects**:
  - **Alloys (4/4 properties)**: Language models achieve lower RMSE than composition-based networks (`Roost` and `CrabNet`) on yield strength (**288.7 vs. 533.6 MPa**), ultimate tensile strength (**379.6 vs. 543.4 MPa**; no-example direct prediction reaches **373.1 MPa**), fracture elongation (**9.39 vs. 22.37%**), and Vickers hardness (**173.5 vs. 201.9 HV**), motivating explicit separation of pretraining priors from example-driven gains on a larger post-cutoff cohort.
  - **Polymers (3/4 properties)**: Full-context ICL achieves lower RMSE than evaluated polymer representation baselines (`polyBERT`, `TransPolymer`, `MMPolymer`, `PerioGT`, `MolCLR`, `Uni-Mol`) on $T_g$ (**29.13 vs. 38.49 K**), experimental density (**0.1358 vs. 0.421 g/cm³**), and experimental refractive index (**0.0333 vs. 0.1147**), whereas Random Forest leads the small $T_m$ subset (**23.23 K**, $n=6, m=4$).
  - **Inorganic crystals (3D elastic geometry boundary)**: Dedicated 3D crystal graph networks retain clear advantages on elastic moduli (`ALIGNN` **13.52 GPa** on bulk modulus; `Matformer` **13.81 GPa** on shear modulus), reflecting information present in explicit 3D periodic coordinates.

| Detailed Numerical Tables | Description | Link |
| --- | --- | --- |
| **Shared training splits (author-aligned)** | Complete 169/169 mean ± SD RMSE table across 11 properties and 24 model settings | [shared-training.md](results/shared-training.md) |
| **Prior-study reference training pools** | Comparison using each property's corresponding published reference dataset | [reference-training.md](results/reference-training.md) |

---

## 2. ChemReason-ICL v2 Development Pilot: Nested Calibration & Context Controls

To test whether neighbor-difference reasoning and nested calibration improve upon standard full-context ICL without data leakage, we ran a 4-fold development pilot on **Alloy Vickers hardness ($n=290$)**, **Alloy ultimate tensile strength ($n=214$)**, and **Polymer $T_g$ ($n=240$)** using `GPT-5.6 Sol` and `DeepSeek V3.2` while keeping external post-cutoff cohorts sealed.

> **Figure downloads**: [PNG](figures/fig2_chemreason_v2_pilot.png) · [Vector PDF](figures/fig2_chemreason_v2_pilot.pdf)

![ChemReason-ICL v2 Four-Fold Development Pilot](figures/fig2_chemreason_v2_pilot.png)

- **Nested-calibrated fusion (Method C)**: Reduces Alloy Vickers hardness RMSE for both backbones (`GPT-5.6 Sol`: **155.53 → 141.05 HV**, **−9.3%**, 95% CI `[−20.77, −8.21]`; `DeepSeek V3.2`: **188.95 → 163.04 HV**, **−13.7%**, 95% CI `[−33.13, −18.67]`, alongside a same-input 5-NN baseline of **151.62 HV**). On ultimate tensile strength and $T_g$, Method C reduces `DeepSeek V3.2` error (**−5.2%** and **−6.0%**), whereas `GPT-5.6 Sol` paired confidence intervals cross zero.
- **Label-permutation controls**: Under equal-batch training-label shuffling, **5/6** model-property pairs degrade substantially (up to **+108.8%** on `Sol` hardness and **+143.3%** on `DeepSeek` $T_g$), confirming sensitivity to in-context input-label pairings.

---

## 3. Post-Cutoff Cross-Material Benchmark v2.1.0 & Data Provenance

To evaluate frontier language models and domain-specialized baselines under verifiable temporal and material isolation, we curated `v2.1.0` (registered **11 December 2026**) from OpenAlex DOAJ open-access articles published between **1 March and 26 November 2026**, strictly after an inclusive knowledge cutoff of **28 February 2026**. Starting from **14,233** unique candidate DOIs, journal full-text accessibility filtering ($\ge 50\%$ machine-readable full-text availability) retained **9,894** articles across **925** DOAJ journals, five-registry earliest-publication screening retained **8,899** post-cutoff research articles, and sample-level verification (printed experimental values under standard test conditions, closed static inputs, dual first-publication provenance, and zero exact or near-neighbor overlap with **55 pinned public training and reference datasets**) yielded **847** primary observations across **299** distinct materials from **128** source DOIs.

> **Coverage figure**: [English PNG](figures/fig3_ood_v2_benchmark_coverage.png) · [Vector PDF](figures/fig3_ood_v2_benchmark_coverage.pdf) · [Endpoint Coverage Summary](results/ood-v2-benchmark.md)

![Post-cutoff cross-material validation coverage](figures/fig3_ood_v2_benchmark_coverage.png)

- **Default leaderboard (797 observations, 9 properties, 3 material systems, 122 DOIs)**: Meets all four pre-prediction coverage criteria ($N \ge 30$, $D \ge 7$ unique DOIs, effective source count $\text{EffDOI} \ge 5$, and largest single-DOI share $< 50\%$). Organic photophysics contributes **381** records (including **31** within-article multi-solvent chromophore groups / **303** solvent pairs on emission wavelength), metallic alloys **326** records (with repeated-composition static-input RMSE lower bounds of **37.7 HV**, **119.9 MPa** for yield strength, **81.6 MPa** for ultimate tensile strength, and **6.84%** for elongation), and inorganic glasses **90** records.
- **Archived and zero-coverage tasks**: **50** verified observations across **4** source-concentrated properties (`P_Tg` 24, `P_Tm` 10, `G_Young` 13, `G_HV` 3; $\text{EffDOI} \le 1.88$) are preserved with full audit records outside default rankings, and **3** tasks (`P_Density_exp`, `P_nD_exp`, `G_nD_exp`) yielded zero eligible records under linear-homopolymer and sodium D-line experimental definitions.

### Literature Curation Workflow and Step-by-Step Reproducibility

> **Workflow figure**: [English PNG](figures/fig4_v2_1_curation_workflow.png) · [English Vector PDF](figures/fig4_v2_1_curation_workflow.pdf) · [**中文溯源筛选流程图 (PNG)**](figures/fig4_v2_1_curation_workflow_zh.png) · [中文矢量版 (PDF)](figures/fig4_v2_1_curation_workflow_zh.pdf)

![Literature curation and provenance workflow](figures/fig4_v2_1_curation_workflow.png)

| Provenance Documentation & Machine-Readable Registries | Contents | Link |
| --- | --- | --- |
| **Pre-registered evaluation protocol (`v2.1.0`)** | Locked pre-prediction protocol specifying SHA-256 dataset commitments, frozen language-model snapshots and open-weight commits, 5-NN retrieval and label-permutation seeds, 3-system peer retraining rules, DOI-cluster bootstrap inference, and cost accounting | [preregistration-v2-1.md](results/preregistration-v2-1.md) |
| **Data curation and provenance descriptor** | *Scientific Data*-format `Methods`, `Data Records`, `Technical Validation`, and `Usage Notes` (verbatim OpenAlex queries, five-registry temporal screening, 16-task definitions, canonicalization tolerances, and SHA-256 pre-commitments) | [data-provenance-and-reproducibility.md](results/data-provenance-and-reproducibility.md) |
| **1,102-journal eligibility registry (`CSV`)** | `ISSN-L` / OpenAlex source IDs, discovery counts, full-text verification rates, and $\ge 50\%$ accessibility decisions (`826` base + `99` extension = `925` eligible journals) | [journal_disposition_1102.csv](data/journal_disposition_1102.csv) |
| **55 pinned training & reference datasets (`CSV`)** | Registered dataset IDs, upstream benchmark collections, deduplication roles, and SHA-256 file digests (`52` alloy/polymer + `3` `SciGlass`/`Deep4Chem`) | [pinned_training_and_reference_assets_55.csv](data/pinned_training_and_reference_assets_55.csv) |

---

## Scope & Transparency Notes

1. The historical `r34` comparison in Section 1 evaluates **463 measurement states across 11 properties** (158 cells with three repeats and 11 single-run mean baselines). The separately registered `v1.0.0` release contains **507 states**.
2. The sealed `v2.0.0` release contains **525** observations across **13** experimental properties. The `v2.1.0` default leaderboard (797 observations across 9 properties) and archive (50 observations across 4 properties) constitute the frozen cohort for upcoming multi-family evaluations; no `v2.1.0` model scores are reported yet.
3. Sample-level DOIs, molecular structures, compositions, and measured labels for `v2.1.0` are held under blind-evaluation embargo and locked via public SHA-256 pre-commitment digests in [data-provenance-and-reproducibility.md](results/data-provenance-and-reproducibility.md).
