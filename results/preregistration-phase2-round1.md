# Phase 2, round 1 | What information do frozen models use in materials regression?

Registered 12 December 2026, before either model receives these queries. Independent protocol for a public-data development experiment. The protocol at 7fe41f3 stands unchanged. Prior aggregate observations motivated the hypotheses. Neither the post-cutoff evaluation nor any new laboratory measurements are part of this round. Public labels and older studies can have been seen in pretraining. This experiment is exploratory and cannot establish a new blind cohort, model adoption or a physical mechanism.

## Population and isolation

Use the existing exclusion-filtered public pools and their five source-group folds. Deep4Chem v3 supplies single-solvent peak emission and absorption in nm, the public multicomponent alloy pool supplies room-temperature Vickers hardness in HV, and SciGlass supplies measured Tg in K. Use original measurement study wherever identified. For glass the unique bibliography ID is a source proxy. The external exclusion list previously applied to the pools covers 128 sources. For each fold retain only its approved training IDs after material purging and exclude validation sources. Each test input is evaluated independently of the other queries, with no feedback.

Pick 200 distinct material identities per endpoint, cycling through sources in deterministic hash order and selecting the first unused material in each source's hash-ordered rows. No response-based sampling. Sampling favors breadth over repeated measurements and does not estimate a random-row population. The four panels contain 651 distinct source identifiers in total. Three draws per model and arm are paired by query and repeat and are never counted as new sources.

## Interventions

Use the same plain numeric prompt definition and units across models. Sort candidate rows by ID before nearest-neighbor search. Keep five examples ranked by distance, resolving ties by ID. Use the mean of solute and solvent Morgan radius-2 512-bit Jaccard distances, Euclidean distances of 132 training-standardized Magpie statistics for alloys, and atomic-fraction L1 for glass. The following six arms use the same target and query.

- A0 supplies no examples.
- A1 supplies the training-fold mean, population standard deviation and 10th, 50th and 90th percentiles.
- A2 supplies the five neighbors after a global training-fold permutation of the endpoint labels, one permutation per repeat and fold.
- A3 supplies the same five inputs and their sorted label multiset without assignments.
- A4 uses those inputs in the same order with a five-position derangement of the local labels. Draw three distinct derangements per query. Identical labels can make a derangement numerically invisible. Retain and count such cases.
- A5 gives the original five correct assignments.

Scientific numbers are in native units with example labels rounded to two decimals. The request manifest fixes PCG64 draws, pairing, row identities, prompt text and order. Both models receive identical user messages. A3 changes the representation of the examples. A5 versus A4 can reflect harm from misinformation, so A5 versus A3 is also necessary for interpretation. These are conditional contrasts, not additive shares of an internal mechanism.

## Execution

Use gpt-5.2-2025-12-11 on the official asynchronous Responses Batch endpoint with reasoning effort none and storage disabled. Use Qwen/Qwen3-32B at 9216db5781bf21249d130ec9da846c4624c16137 with its own chat template, thinking disabled, frozen NF4 double quantization with BF16 compute. Use temperature 0.2, top-p 1, no top-k filter for Qwen, and up to 32 generated tokens. Pair Qwen random streams by query and repetition across arms. GPT uses separate provider draws. Do not select best samples. Record actual devices, software versions and any incomplete runs. No model substitution, fine-tuning, model-specific prompt search, external retrieval or downstream routing is allowed.

There are 14,400 slots per model. The input cap is 2,048 tokens. Count over-limit inputs as failures and never truncate them. Hash and preserve predictions, raw outputs, failures and unsuccessful batches. Only unprocessed or transport-failed work without a returned answer may be recovered, with the same payload, at most once per affected request. Never resample an invalid answer. A whole-model outage remains unavailable. Lock both panels and reconcile identities before scoring. Full initial GPT batch provision at the caps is USD 29.0304. Include retries in an expense limit of USD 32. No paid synchronous fallback.

## Analysis and decision rules

The primary hypothesis is that keeping the correct assignments improves prediction versus the local derangement. The estimand is study-equal MSE(A4) minus study-equal MSE(A5) in squared native units, averaging squared loss over the three repeats within each observation, then over observations within each source, then equally over sources. Positive values favor A5. Eight two-sided comparisons (four endpoints by two models) form one Holm family at 0.05. Use 20,000 paired source bootstrap draws using PCG64 seed 20261212 with fixed endpoint order emission, absorption, hardness and Tg. Use percentile 95% intervals and centered two-sided p-values with plus-one correction. Shared inputs across models and arms are resampled together. Report per-arm RMSE, MAE, coverage, leave-one-source-out extrema on the primary difference and complete-pair primary sensitivity. Report raw counts of numerically identical local permutations. Also report training mean and same-neighbor inverse-distance 5-NN (distance floor 1e-6) on those members.

Secondary differences in loss use A0 minus A1, A2 minus A4, A3 minus A5 and A0 minus A5. Compare the direction of total benefit and absolute correction magnitude descriptively by model. Scores from these secondary questions do not rescue the primary family. No equivalence or superiority over other learners is inferred from a non-rejection. Repeated model inputs, folds sharing training rows and known public benchmarks limit generalization. Uncertainty is conditional on the training pools. Under independent source contrasts and the conservative first Holm cutoff, an approximate 80% power calculation gives detectable standardized differences of 0.253 for 200 sources and 0.395 for 82. No claim of adequate power for small effects.

Only a completed single finite nonnegative numeric answer without extra text counts as valid. For failures charge absolute error equal to the training-fold 99th percentile of absolute deviation from the training mean and its square for squared loss. Missing, invalid and out-of-cap slots stay in the denominator. Keep all rows when scoring and document missing panels. No selection of follow-up methods or changes to Phase 1 are authorized by these results.

## Frozen counts and SHA-256 commitments

|Endpoint|Public rows|Selected|Sources|Pool digest|
|---|---:|---:|---:|---|
|O_Lambda_em|18436|200|200|5274a6b658ac4625e213f620b8e696d4f7256e6fdd7225ad4a6d6abf21554678|
|O_Lambda_abs|17309|200|200|d5b6d6a89a168f4b8001efc55516110082bcdae31e8b55daf2af777972fb95c9|
|A_HV|375|200|82|79bfd4b510840ce3e3e0d34719cba90a129060d5982b217233af305e929f0b53|
|G_Tg|53314|200|200|c67f8da557536dfaae24ab06d1ba4588a8aa5cee511d7de859ffca83b388f986|

|Asset|SHA-256|
|---|---|
|public_folds|c7869ee6c6e3f1d75a6d8a0ed018ff982fb9252219ca2b4cd29f31b5d5637863|
|preparation|6c3924fc7372f546c97201f5789d82c4c6d5c72a20993053333139f0a77981c2|
|openai_r0.jsonl|2c5224bc34f3e9c04008b57ad26fa1dad4af5e4d37db7331cdef7af4ed0849b6|
|openai_r1.jsonl|453f62dd2825105bac87ed961e3c9836de7e4ec5424ed133be1c0e6edab9972b|
|openai_r2.jsonl|b4eac9a91f7e2b55e4f0e4e60a4d16b587506a2a7a61693e65d0aef16bd94c9e|
|manifest.jsonl|9c80614c600c1f7f8ad4451e48aaf79bcb6e6e28638b1eb49413b3d054be7d83|
|evidence.jsonl|29f791b6201029751b65070b197c86934107c6885dd542e9ac0f9fea0fe00edf|
|requests.jsonl|f075853d3a081eeb92b455b6a8d760534a904392c1f67e6361830681b30551da|
