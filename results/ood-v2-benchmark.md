# Strict post-cutoff materials benchmark v2.1.0

The release registered on **11 December 2026** includes **797** core observations from **122** original research DOIs across **9 experimental properties and 3 material systems**. The archive preserves **50** verified observations from **8** DOIs across **4 additional properties**. The full collection contains **847 observations**, **299 distinct materials or formulations**, and **128 source DOIs**.

## Protocol

- Material identities and their sample-specific experimental answers require post-cutoff first-publication evidence. The inclusive cutoff is **28 February 2026**, with sources drawn from the fixed 1 March to 26 November 2026 corpus. The targeted glass-transition review contributed 5 observations from that corpus, bringing the endpoint to 39 observations and 8 original research DOIs.
- The isolation check covers **52 pinned public training and validation assets** and the registered SciGlass and Deep4Chem references. The composition, repeat-unit, and molecular identity checks found zero exact or near overlaps among admitted observations.
- Prediction inputs contain composition, polymer repeat-unit structure, or chromophore and solvent as appropriate. Each retained query has a separate score label and physical audit evidence. All 6,776 blind-field injection probes were rejected, and all 800 linked audit files passed SHA-256 verification.
- The fixed corpus reflects journal accessibility and search coverage. The final glass-transition review was a targeted check of three locally available studies.

## Endpoint criteria and coverage

After inspecting endpoint coverage and before model prediction, we set four joint leaderboard criteria. Each endpoint requires at least **30 observations**, at least **7 unique source DOIs**, an **effective DOI count of at least 5**, and a **largest single-DOI share strictly below 50%**. The effective DOI count is N² / Σnⱼ², where nⱼ is the number of measurements contributed by study j. The exact counts determine eligibility. The rounded values below summarize concentration.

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
| Zero coverage | Homopolymers | `P_Density_exp` | 0 | 0 | 0 | 0 | — | — |
| Zero coverage | Homopolymers | `P_nD_exp` | 0 | 0 | 0 | 0 | — | — |
| Zero coverage | Inorganic glasses | `G_nD_exp` | 0 | 0 | 0 | 0 | — | — |

All models and peer baselines use the same core membership for a given endpoint. The four archive endpoints retain their individual evidence and are outside the default leaderboard. Three more endpoints have zero eligible observations.

## Release and comparison cohorts

| Cohort | Observations or states | Properties | Role |
| --- | ---: | ---: | --- |
| Historical r34 shared-training matrix | 463 | 11 | Cohort underlying the historical shared-training scores |
| Registered v1.0.0 | 507 | 11 supported | Registered historical strict-isolation cohort |
| Sealed v2.0.0 | 525 | 13 | Post-cutoff predecessor spanning four material systems |
| Registered v2.1.0 core | 797 | 9 | Default post-cutoff leaderboard |
| v2.1.0 archive | 50 | 4 | Verified observations for endpoints below the coverage thresholds |

[Coverage figure (PNG)](../figures/fig3_ood_v2_benchmark_coverage.png) · [Vector PDF](../figures/fig3_ood_v2_benchmark_coverage.pdf) · [Data curation & provenance descriptor](data-provenance-and-reproducibility.md) · [Curation workflow (EN PNG)](../figures/fig4_v2_1_curation_workflow.png) · [中文溯源流程图 (ZH PNG)](../figures/fig4_v2_1_curation_workflow_zh.png)
