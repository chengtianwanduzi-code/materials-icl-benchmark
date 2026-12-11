# Material-state observability and example-based prediction

Phase 0 protocol for the v2.1.0 post-cutoff benchmark. Prepared on 2026-12-11 for timestamping after investigator approval. This protocol governs the first controlled comparison on the frozen v2.1.0 membership. Prior measurement release, curation, and any historical prediction exposure retain their recorded retrospective status.

## 1. Dataset commitment

Both material identity and the original measurement must satisfy the frozen release qualification. The inclusive knowledge cutoff is 2026-02-28. The main panel contains 797 observations from 122 original studies. The appendix contains 50 observations. The combined release contains 847 observations from 128 studies. Endpoint study counts overlap. Effective study count is the concentration statistic N²/Σnⱼ². Inference uses actual study clusters and matched observations.

| Layer | Endpoint | Unit | Observations | DOI | Effective DOI |
|---|---|---|---:|---:|---:|
| Main | O_Lambda_em | nm | 170 | 31 | 19.14 |
| Main | O_Lambda_abs | nm | 115 | 28 | 19.14 |
| Main | O_PLQY | 1 | 96 | 21 | 11.58 |
| Main | A_HV | HV | 146 | 34 | 14.66 |
| Main | A_YS | MPa | 72 | 34 | 24.92 |
| Main | A_UTS | MPa | 67 | 37 | 26.25 |
| Main | A_Elongation | % | 41 | 17 | 11.92 |
| Main | G_Density_exp | g/cm³ | 51 | 14 | 10.79 |
| Main | G_Tg | K | 39 | 8 | 7.49 |
| Appendix | P_Tg | K | 24 | 4 | 1.88 |
| Appendix | P_Tm | K | 10 | 3 | 1.85 |
| Appendix | G_Young | GPa | 13 | 2 | 1.17 |
| Appendix | G_HV | GPa | 3 | 1 | 1.00 |
| Zero coverage | P_Density_exp | g/cm³ | 0 | 0 | N/A |
| Zero coverage | P_nD_exp | 1 | 0 | 0 | N/A |
| Zero coverage | G_nD_exp | 1 | 0 | 0 | N/A |

| Frozen asset | SHA-256 |
|---|---|
| v2.1.0 registered descriptor | `f3bfedcbf2961b9bac5f57ac6145263a49b3b91aca40c61cb358714aec0f40b4` |
| anonymous_inputs/A_Elongation | `52cf0f3cb7e3d7c54b86d35d952c3728d42126bb627b19cd0dc2c1881f368e1e` |
| anonymous_inputs/A_HV | `cd75ea6765e737509334e29173a970efdcbe6879f3b6540e081090facfd936a8` |
| anonymous_inputs/A_UTS | `6c8860fb4987fa0348a7051e76020f590b4666b57d876836faf0f56f15179a64` |
| anonymous_inputs/A_YS | `ee1b30c1d7ffbc13fe3e70e804b435626f1e4864eb94803f2fa8ad565757aafb` |
| anonymous_inputs/G_Density_exp | `0bc96e89fc810755f2ec92f8dcab636d38d86e5317c8344769d4df71228be3b5` |
| anonymous_inputs/G_Tg | `f8dae875d779565f921821a51d115f641c6f40f05a310678c37d2646b14ace54` |
| anonymous_inputs/O_Lambda_abs | `df21f9822e1c1334d5e6c919ed55b5731a74b7cf41ea1dd321e88085707983c2` |
| anonymous_inputs/O_Lambda_em | `4423d2658c08ee886b3b278c9204c24a37bcfb46af4872920b70f15358b6235e` |
| anonymous_inputs/O_PLQY | `332ddb4a45a7a01347c95a58885e154f2463017a230b2b07c5ddf0ba5c430e8d` |
| archive_blind_audit_index | `7f9fd3aaad6b83c480355146cb311f564e9e049012e45fd4e031184997c4a08b` |
| archive_queries | `659f3604308bc6b43ddf2b12085ccf5e931ee3a2d191406141d9840f03bf29bf` |
| archive_score_labels | `b0e72a1ca31995229edb48310a02d82cd2de2e1e14260656e52ed3c0fc7075a4` |
| blind_audit_index | `a10ffcc2cdae5b99287901d61d43c229355c982fda9be11dc487fe29e0f7b28b` |
| builder | `12675d423bf500cd6ff762705c39b921f3edf116ea8819f94004a6e466d7f055` |
| endpoint_governance | `f1baa0af6a03d41716f73caea36f7ca758bb9570b0fb1d2d67b6771d95fb0032` |
| merge_receipt | `568e5c338e9080b89366bf49166c35a10b03d0a04dec66711760644431530b7b` |
| queries | `02da6ce0da5c720d8aa23bf96f2e56f887d811b6fc2772c4d5ada11e39753c3d` |
| release_manifest | `6786c10f192c156d5c5bb20c356a376a5b28aea35853d2722a50da499aa790cb` |
| release_training_exclusions | `093383111d083a9687af1903f81b6c64a4ec40525d517bc0a54819ba77d2dc71` |
| report | `c506aaa622c68ae37112f73af996f36ccd56cb00ad20138fd01b18fc144be367` |
| score_labels | `b8b37dd0ec399e65cb84ee79e3fb77a3011a2436647b8c218bcbcb91d77a06ff` |
| target_counts | `1a0d595477a8d9d24c13fc4fbe3577172e17d22dbda8f56e6529d4e05455bc8e` |
| training_exclusions | `093383111d083a9687af1903f81b6c64a4ec40525d517bc0a54819ba77d2dc71` |

The release manifest commits to the exact bytes of the whole frozen release. The query files are the only release rows used by prediction jobs. The scoring files are accessed by the evaluator after all predictions and failure logs have been sealed. The group index is used for aggregate design and scoring. Submission inputs omit source identifiers, target values for the external observations, record locators, measurement narratives, sample names, and blind evidence. The public protocol exposes aggregate study counts and file digests. The per-study cluster vectors, the identity crosswalk, and source notes stay in the internal evidence directory.

## 2. Common public training and development

Use Deep4Chem v3 single-solvent experimental rows for absorption peak, emission peak, and PLQY. Use the 1,136-record public alloy mother library for its four room-temperature mechanical endpoints. Use SciGlass v2.0 for glass density and Tg. Keep the same property definition, unit and admissible input across all learners on that endpoint. Record source and measurement definition, quarantine unresolved labels or measurement provenance, and publish aggregate filtering counts. SciGlass temperature is converted from degrees Celsius to kelvin. Only measured PLQY in [0,1] qualifies. Glass hardness and modulus require exact definition and test mode, and polymer appendix fits use the registered endpoint-matched r26 public polymer pool and canonical repeated units. Record an uncovered cell if a method or public pool does not support its endpoint. The confirmed appendix denominator stays fixed.

An isolated preparation job applies the release exclusion keys to all public training, development, retrieval and auxiliary pools before deriving the common manifests. Use chromophore connectivity for organic identity, normalized atomic fractions and registered aliases for alloys, normalized oxide or elemental composition plus registered alias equivalence for glass, and canonical repeat-unit identity for polymer. Across all properties, keep external-compound identities and origination sources out of the accessible pools. Preserve unknown measurement-source identities as unresolved and exclude them from paired development calibration. For development, assign five folds by original study using a deterministic GroupKFold ordered by stable source/row keys. For each held-out DOI fold, purge the entire validation material set from its training partition across all endpoints. Labels and fold-wise normalization are fitted within the remaining public training partition. All comparison methods use the same fold manifests. Select model hyperparameters by DOI-equal RMSE on these folds and use a frozen manifest of eligible public members for the final refit. Do not select endpoints, features, models or thresholds after external scoring.

Organic queries supply canonical chromophore SMILES and single-solvent SMILES. Alloy queries supply nominal composition on the declared basis, with deterministic atomic conversion where needed. Glass queries supply the declared normalized composition and basis. Supplementary polymer queries supply the released repeat unit. Do not add cross-property labels, name lookups, author-provided commentary, target provenance, or test-derived features.

| Public source commitment | SHA-256 |
|---|---|
| Alloy public mother library | `87b7cf6fd63d983cd380894cc94f2a55d33c2fa3cdf020853ed75cae46bb15bd` |
| Deep4Chem v3 original CSV | `f92a55144c46ca0a0ef063c5ea82996161d65ea5c21643796cdeb897e173994c` |
| SciGlass v2.0 original archive | `476fba156fd0dd6f31ad1be8075084c82f00976431c93ec35e1647ecc2169554` |
| Phase 0 closed state code specification | `4e4a196986bb1e026f2735bea695af34e84d90b01a977a96fc234745877ab7eb` |

## 3. Prediction arms

The two family anchors are `gpt-5.2-2025-12-11` (reasoning effort none) and Qwen3-32B at the revision below (thinking disabled). GPT-4.1 and Qwen2.5-7B are prespecified secondary core models. Run the same prompt template, parameters and three independent repetitions, indexed 0, 1, 2, in all models. Use temperature 0.2 and top-p 1 where supported. A route that cannot set sampling parameters uses its documented fixed settings, recorded before the run. For open models use the pinned Transformers chat template, deterministic per-request seed and one generated numeric answer. GPT-4.1 uses the exact dated ID. Public quantization, dtype, tokenizer, serving stack, GPU type and exact revision must be in the execution receipt before external dispatch. The researcher's signature authorizes the first run after successful arithmetic-only runtime verification.

| Open model | Immutable weights and tokenizer revision |
|---|---|
| Qwen/Qwen2.5-7B-Instruct | [`a09a35458c702b33eeacc393d103063234e8bc28`](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/tree/a09a35458c702b33eeacc393d103063234e8bc28) |
| Qwen/Qwen3-32B | [`9216db5781bf21249d130ec9da846c4624c16137`](https://huggingface.co/Qwen/Qwen3-32B/tree/9216db5781bf21249d130ec9da846c4624c16137) |
| deepseek-ai/DeepSeek-V3.2 | [`a7e62ac04ecb2c0a54d736dc46601c5606cf10a6`](https://huggingface.co/deepseek-ai/DeepSeek-V3.2/tree/a7e62ac04ecb2c0a54d736dc46601c5606cf10a6) |
| zai-org/GLM-4.5-Air | [`a24ceef6ce4f3536971efe9b778bdaa1bab18daa`](https://huggingface.co/zai-org/GLM-4.5-Air/tree/a24ceef6ce4f3536971efe9b778bdaa1bab18daa) |

The optional four-model extension is restricted to emission and HV under the identical three arms. The dated Claude Sonnet 4.5 ID, the identified DeepSeek-V3.2 and GLM-4.5-Air weights above, and the Gemini 3 Flash preview build of 2025-12-17 require independent runtime/version confirmation. A current routing alias is insufficient evidence of an historical build. An unavailable snapshot leaves its registered cell empty.

For each endpoint and unique permitted query input, compare (i) no examples, (ii) the same five nearest public examples with their true labels, and (iii) those examples with permuted labels. Use Morgan radius 2 and 512-bit features per molecule and mean solute/solvent Jaccard distance for organic, the 22-property Magpie feature set with the six weighted statistics and fold-standardized Euclidean distance for alloys, and atomic-fraction L1 distance for glass. For polymer appendix retrieval use RDKit radius-2 2,048-bit Morgan fingerprints of the hydrogen-capped repeat unit and Jaccard distance. In all modalities break exact distance ties by stable public training row ID. For the masked organic arm compute distance from the chromophore alone and omit solvent from every query and example. Freeze the representation and k=5 for every method that uses these cases. A numerical inverse-distance 5-NN uses the same five cases and floors the distance at 10⁻⁶. Prompt and numeric baselines receive the same allowed fields. Train supervised peers on the entire permissible common pool for their endpoint.

Generate each label permutation over the full endpoint-specific sorted public training rows. Seed PCG64 with the first eight bytes, big-endian, of SHA-256 of the UTF-8 string `v2.1.0|permutation|<endpoint>|<repeat>`. Use the same permuted table in all models and visibility arms, with original instance and label order preserved across the true and permuted prompts. Every label is rendered as a fixed-width numeric field of the declared native unit and a fixed endpoint-specific precision. Panel budgets are equal across arms and actual tokenization may differ by numeral. The no-example arm keeps the same task definition, units and output specification. Seed open-model generation by the same rule with `generation` replacing `permutation` and append the stable canonical input digest. Seed stochastic numerical refits 202612110, 202612111 and 202612112. Reuse each canonical input output across observational replicates with identical model-side content. Include arm order, all RNG seeds, architecture settings, fitting failures, and response digests in the execution ledger.

The fixed eligible architecture roster includes Joung, SubOptGraph and the dual-fingerprint tree for organic where natively supported, and Greenman's dual-graph D-MPNN for absorption. It includes Roost, CrabNet, Magpie GBDT, 5-NN and the training mean for alloy, and a single-task GlassNet architecture retraining, oxide DNN and composition GBDT for glass. Importing the published multitask GlassNet weights or Greenman's extra computational labels changes the information boundary and is restricted to an independently labelled deployment appendix. Publish the exact code snapshots, compatibility changes, input coverage and fit costs. Trainable peer development has up to three predeclared configurations on each of the five shared folds followed by three final fits. Configuration ranges and failure cases are committed before external queries.

## 4. Outcomes and fixed decisions

**H1. The incremental effect of correct cases.** For each anchor on emission peak and alloy HV, calculate the DOI-equal RMSE, the square root of the average of the within-DOI mean squared error, and report 1 − RMSE(true)/RMSE(control) against both the no-example and permuted controls. First calculate each replicate's metric on the complete scoring denominator. Report all repetitions and use their arithmetic mean as the contrast from a given DOI resample, with replicate indices paired across arms. Two endpoints × two independent families × two controls form one eight-comparison Holm family at two-sided 0.05. A cross-system success requires all eight positive Holm rejections, each point estimate at least 5% and a positive direction after deletion of every individual DOI. The 5% practical floor is a requirement on the observed estimate. Evidence for a minimum improvement of 5% requires a confidence lower bound above 5%. A fixed contrast with a two-sided 90% interval wholly inside [−5%, +5%] passes the unadjusted TOST equivalence test at 0.05. Report separately multiplicity-adjusted equivalence by Holm on the eight maximum one-sided TOST p-values. A failed difference or equivalence test yields an inconclusive estimate. Equal-information superiority over a numerical peer requires a separate prespecified comparison and does not follow from H1.

**H2A. Organic observability.** Use the 31 emission DOI × chromophore groups with 303 distinct solvent pairs across 16 studies. Order pair endpoints by canonical solvent SMILES and average same-solvent replicates before differencing. Form the group means of solvent-pair absolute error in the predicted wavelength difference. The primary statistic is `[MAE(no examples) − MAE(true examples)]visible − [MAE(no examples) − MAE(true examples)]masked`, group equal within DOI and DOI equal. The additional true-versus-permuted interaction uses the same geometry. Direction accuracy is evaluated for pairs with |observed shift| >1 nm. A zero predicted shift on a directional pair is an error. Retain and count near-zero pairs for the magnitude outcome, and report their count as a separate direction-denominator component. The polarity baseline is a one-slope, no-intercept ridge regression (alpha 1) of the within-DOI/chromophore centered wavelength on negative solvent Crippen logP, fitted on public data. It estimates each ordered shift using the solvent logP difference. Require DiD >0 with an interval excluding zero and a direction-accuracy estimate at least 10 percentage points above the rule with an interval excluding zero. Two metrics across two anchors form a four-comparison Holm family. The full three-arm table includes the true-versus-permuted DiD as secondary. The fixed absorption sensitivity adds 18 groups and 190 pairs, co-resampling original DOIs across endpoints and averaging outcomes across endpoints within a shared group. Absorption does not replace a failed emission result.

**H2B. Alloy observability.** Closed state codes are derived from the pre-cutoff alloy library. Tier-1 is CAST, WROUGHT, ANNEAL, POWDER, OTHER, with missing separately identified. Tier-2 is an ordered route from the observed training codes and a measured phase class with an explicit unknown category. The thermal marker denotes the presence of a training-supported anneal/solution-anneal step. Temperature, time, author mechanism, post-test failure descriptions and free text are excluded. A difference requires two known comparable field values that disagree. The geometry would require same-composition, same-study pairs for the confirmatory contrast. Phase 0 sets C (No-Go for the external state-reveal run on this release). The main alloy analysis scores the prespecified finite-sample static-input floor. Its RMSE is the square root of the pooled within-composition sum of squared deviations divided by the entire endpoint's observation count. Evaluate the MAE lower bound using within-composition medians. Variation unexplained by static inputs can reflect state, measurement variability or laboratory differences. It supports inference about the benchmark under a common static prediction.

**Multiplicity and go decisions.** Estimate the full eight-contrast H1 and four-contrast H2A panels regardless of direction when executable. Treat H1 and H2A as a fixed-sequence confirmatory tree if both attain at least 80% prospective power at their prespecified practical effects and all required runtimes are available before external dispatch. H1 opens H2A only after passing its entire family. The Phase 0 assessment assigns the current panels estimation status wherever their power is below 80% or the anchor matrix is incomplete. Preserve Holm adjustments and intervals as prespecified evidence even for estimation. H2B remains closed on the current release. The other seven main endpoints contribute estimates only. Reaching two systems and two families for a state intervention would require independently prespecified evidence on another qualifying cohort. No external-error-driven model substitution, sample addition or endpoint promotion is permitted.

For efficacy, draw 20,000 paired original DOI cluster bootstrap resamples with seed 20261212, retaining all methods, observations and replicates of each drawn cluster. Use two-sided centered bootstrap p-values with the +1 correction and percentile intervals for the raw effect, with Holm p-values alongside. For equivalence use the corresponding two one-sided centered bootstrap tests. Report leave-one-DOI-out effects and a sensitivity that clusters linked studies by shared material identity. If fewer than eight sources support an outcome or if the resampled contrast degenerates, give individual study estimates and withhold confirmatory inference. Publish RMSE, MAE, coverage, and R² (where defined) in native units for all 9 main and 4 appendix endpoints. Report row-, material-, and paper-weighted results, with the latter primary.

## 5. Failures, dispatch and cost

Every external request contains one canonical input query and a strict single finite numeric output. Cap the four-family benchmark prompt at 2,048 model-token input and 32 generated tokens per request including any reasoning. Interpret a refusal, extra unsupported entries, invalid numbers or units, or a value outside p≥0 (and PLQY ≤1) as invalid. Each invalid row incurs absolute error P and squared error P², with P fixed as the 99th percentile of the fold-out training-mean absolute error for that endpoint from the same public development manifests. Frozen P values for additional appendix targets must be established from public training/development before dispatch. On a pair whose affected query failed, apply pair absolute-error penalty 2P and count directional prediction as incorrect when a direction is defined. Present complete-denominator and complete-pair sensitivity results, all failure counts, and uncovered cells. Allow replay of the exact payload once for transport failures without a returned model answer, preserving the original attempt. Returned refusals or invalid outputs remain results. Whole-model route failure remains an unavailable panel.

Use separate task requests for every unique canonical input, with 10 request lines per dispatch group by endpoint, arm and repeat. The provider batch packages those lines without sharing query context between lines. Reuse the visible organic predictions for H2A and pay only for the masked extension. All input, output, cached and billed reasoning tokens, network attempts, GPU active and reserved time, preprocessing, storage, and data movement are costed by component. Report fully loaded totals C(M)=C_prepare+C_tune+C_fit+C_host+C_infer(M)+C_retries(M) for M=1, 100 and 1,000 distinct materials with fixed endpoint mix and state multiplicities. Give marginal costs for an already fitted/deployed system and disclose the measured request expansion per material. List GPU model and USD/hour or CU/hour on the execution date, currency, cached rates and price source. Publish actual billable usage and planning caps as distinct quantities.

Freeze author identifiers, model/weight receipts, prepared public member manifests, configuration ranges, execution logs, predictions, and raw failures before isolated external scoring. This pre-registration protocol was locked and publicly timestamped in this repository prior to executing any external v2.1.0 prediction queries.
