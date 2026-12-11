# Strict post-cutoff materials benchmark v2.1.0

The release registered on **11 December 2026** includes **797** core observations from **122** original research DOIs across **9 experimental properties and 3 material systems**. The archive preserves **50** verified observations from **8** DOIs across **4 additional properties**. Across **14,233** OpenAlex DOAJ open-access candidate articles published between **1 March and 26 November 2026** (`9,894` in `925` journals meeting the $\ge 50\%$ full-text threshold; `8,899` clearing the five-registry **28 February 2026** temporal cutoff), sample-level verification retained **847 observations**, **299 distinct materials or formulations**, and **128 source DOIs**.

## Protocol

- Material identities and their sample-specific experimental answers require post-cutoff first-publication evidence strictly after **28 February 2026** within the fixed 1 March to 26 November 2026 DOAJ open-access corpus.
- Isolation checks cover **52 pinned public training and validation assets** together with **SciGlass v2.0** and **Deep4Chem v2/v3** (`55` total reference files). Canonical composition, repeat-unit, and molecular connectivity checks found zero exact or near-neighbor overlaps among all 847 retained observations.
- Model-facing inputs contain static alloy or glass compositions, linear homopolymer repeat-unit structures, or chromophore and pure single-solvent SMILES as appropriate. Each retained query has a physically separated score label and audit evidence file; all 6,776 blind-field injection probes were rejected, and all 800 linked audit files passed SHA-256 verification.

## Endpoint criteria and coverage

Prior to model prediction on `v2.1.0`, we applied four joint leaderboard criteria: each endpoint requires at least **30 observations**, at least **7 unique source DOIs**, an **effective DOI count of at least 5** ($\text{EffDOI} = N^2 / \sum n_j^2$, where $n_j$ is the observation count from study $j$), and a **largest single-DOI share strictly below 50%**. Exact integer counts determine eligibility; rounded values below summarize concentration.

| Status | Material system | Endpoint | Observations | Materials | Static inputs | DOIs | Effective DOIs | Largest DOI |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Core | Organic photophysics | `O_Lambda_em` | 170 | 67 | 169 | 31 | 19.14 | 16/170 |
| Core | Organic photophysics | `O_Lambda_abs` | 115 | 54 | 115 | 28 | 19.14 | 10/115 |
| Core | Organic photophysics | `O_PLQY` | 96 | 46 | 95 | 21 | 11.58 | 17/96 |
| Core | Alloys | `A_HV` | 146 | 76 | 76 | 34 | 14.66 | 28/146 |
| Core | Alloys | `A_YS` | 72 | 50 | 50 | 34 | 24.92 | 6/72 |
| Core | Alloys | `A_UTS` | 67 | 45 | 45 | 37 | 26.25 | 6/67 |
| Core | Alloys | `A_Elongation` | 41 | 27 | 27 | 17 | 11.92 | 6/41 |
| Core | Inorganic glasses | `G_Density_exp` | 51 | 51 | 51 | 14 | 10.79 | 6/51 |
| Core | Inorganic glasses | `G_Tg` | 39 | 39 | 39 | 8 | 7.49 | 6/39 |
| Archive | Homopolymers | `P_Tg` | 24 | 13 | 14 | 4 | 1.88 | 17/24 |
| Archive | Homopolymers | `P_Tm` | 10 | 5 | 5 | 3 | 1.85 | 7/10 |
| Archive | Inorganic glasses | `G_Young` | 13 | 13 | 13 | 2 | 1.17 | 12/13 |
| Archive | Inorganic glasses | `G_HV` | 3 | 3 | 3 | 1 | 1.00 | 3/3 |
| Zero coverage | Homopolymers | `P_Density_exp` | 0 | 0 | 0 | 0 | n/a | n/a |
| Zero coverage | Homopolymers | `P_nD_exp` | 0 | 0 | 0 | 0 | n/a | n/a |
| Zero coverage | Inorganic glasses | `G_nD_exp` | 0 | 0 | 0 | 0 | n/a | n/a |

All models and peer baselines evaluate the same core membership for a given endpoint. The four archive endpoints retain their individual evidence outside the default leaderboard, and three endpoints have zero eligible observations.

## Release and comparison cohorts

| Cohort | Observations or states | Properties | Role |
| --- | ---: | ---: | --- |
| Historical r34 shared-training matrix | 463 | 11 | Cohort underlying the historical shared-training scores |
| Registered v1.0.0 | 507 | 11 supported | Registered historical strict-isolation cohort |
| Sealed v2.0.0 | 525 | 13 | Post-cutoff predecessor spanning four material systems |
| Registered v2.1.0 core | 797 | 9 | Default post-cutoff leaderboard |
| v2.1.0 archive | 50 | 4 | Verified observations for endpoints below the coverage thresholds |

[Coverage figure (PNG)](../figures/fig3_ood_v2_benchmark_coverage.png) · [Vector PDF](../figures/fig3_ood_v2_benchmark_coverage.pdf) · [Data curation & provenance descriptor](data-provenance-and-reproducibility.md) · [Screening workflow (EN PNG)](../figures/fig4_v2_1_curation_workflow.png) · [中文筛选流程图 (ZH PNG)](../figures/fig4_v2_1_curation_workflow_zh.png)
