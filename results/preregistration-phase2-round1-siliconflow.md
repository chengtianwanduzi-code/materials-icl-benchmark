# Phase 2, round 1 | Qwen inference amendment, 12 December 2026

This amendment applies only to the Qwen execution specified in the [original public protocol](https://github.com/chengtianwanduzi-code/materials-icl-benchmark/blob/18724863f78e477a80c94262169a9a5449978b04/results/preregistration-phase2-round1.md). The investigator requested hosted inference after hardware allocation attempts yielded zero Qwen study outputs. The GPT-5.2 batches had started. A label-free inspection of first-batch GPT responses had occurred. No prediction was scored against the evaluation labels. Before this amendment, the hosted Qwen checks were limited to service availability and arithmetic unrelated to study data. This change precedes the first hosted Qwen study request.

## Replacement execution

Use SiliconFlow's China chat completions endpoint exclusively for all 14,400 Qwen slots. Request and check the model identifier `Qwen/Qwen3-32B`. Send only the original single user message as study content. Set `enable_thinking=false`, `temperature=0.2`, `top_p=1`, `top_k=-1` (filter disabled), `max_tokens=32` and `stream=false`. No self-hosted or other provider fallback. SiliconFlow usage is accounted for separately from the unchanged USD 32 OpenAI Batch limit.

The service controls weight revision, numeric precision, chat rendering, hardware and random streams. The planned revision-specific NF4 run and common Qwen random seeds across arms are withdrawn. Keep the three separate provider draws, pair by query and repeat index, and retain the original randomization of examples. A contrast between models includes deployment differences. Exact regeneration and reproducibility under a particular quantization cannot be inferred.

Record attempts, returned model identifiers, outputs, service token counts and failures. Use the provider's prompt token count including chat formatting to enforce the 2,048-token input limit at receipt. Never truncate. Count over-limit inputs as failures even if served and billed. Keep invalid or incomplete answers without resampling. Only unprocessed work or transport failures without an answer may be recovered once with the identical payload, as originally specified. Pause dispatch on a service-wide outage or identity mismatch. Retain all affected slots.

## Unchanged design

The locked request file SHA-256 remains `f075853d3a081eeb92b455b6a8d760534a904392c1f67e6361830681b30551da`. All four endpoints, 800 queries, six arms, repeats, prompt text, GPT execution, comparisons, error penalties, bootstrap and multiplicity rules remain as registered. Reconcile and seal both panels before scoring. This public-data experiment does not reopen Phase 1.
