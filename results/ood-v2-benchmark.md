# Strict Post-Cutoff Cross-Material OOD Benchmark (`v2.0.0` Sealed & `v2.1.0` Expansion)

To evaluate zero-training in-context learning (ICL) and residual-driven scientific discovery without pretraining memorization or selection bias, we constructed a deterministic, journal-level, post-cutoff external benchmark spanning four experimental materials domains.

> **Evaluation integrity notice**: To prevent contamination prior to manuscript publication, ground-truth measurement labels and isolated blind-audit provenance files (`blind_audit_only/`) are withheld from this public preview repository. Only aggregate cohort statistics and protocol specifications are published here.

## 1. Anti-Contamination Protocol

- **Unified knowledge cutoff**: **`2026-02-28`** (inclusive); external publication window locked to **`2026-03-01` – `2026-11-26`**.
- **Deterministic journal-level admission**: Exclusions for full-text accessibility are applied strictly at the **journal (ISSN-L) level** (826-journal OA whitelist + expanded cross-material OA whitelist meeting automated full-text availability thresholds), preventing per-article cherry-picking.
- **Sample-level first-publication & training zero-overlap**: Every admitted observation is verified against its original printed table/text, checked for first-public chronology post-cutoff, and deduplicated against **37+ pinned public training assets** (e.g., Polymer Benchmark 2026, PolyGraphMT, RefractiveIndexGPT, SciGlass v2.0, Deep4Chem v2/v3, and Matbench/alloy corpora).
- **Strict public-benchmark static I/O parity**:
  - **Polymers**: linear homopolymer double-`*` `repeat_psmiles` (RDKit validated); composites, blends, copolymers, and crosslinked networks excluded.
  - **Alloys**: closed quantitative `at.%` / `wt.%` bulk composition; unquantified commercial trade grades excluded.
  - **Inorganic non-metallic glasses**: normalized oxide/element molar fractions; phase-separated or glass-ceramic composites excluded.
  - **Organic photophysical small molecules**: canonical chromophore SMILES + single pure solvent SMILES (solution measurements only).
- **Physical blind-audit isolation**: Non-static processing histories, characterization notes, and author mechanistic discussions are stored exclusively in physically separated `blind_audit_only/` archives for downstream blind residual-discovery scoring (`4,200/4,200` blind-field injection tests rejected in `v2.0.0`).

## 2. Sealed `v2.0.0` Release Summary (Adopted 2026-12-08)

`v2.0.0` seals **525 verified primary experimental observations** across **173 unique materials/formulations**, **279 distinct static input combinations**, **76 DOIs**, **4 material families**, and **13 experimental properties** (`0` cross-queue duplicates, `517/517` physical blind archives verified, `37/37` release assets SHA-256 verified; 6 historical crystal DFT records are preserved separately).

| Material System | Sealed `v2.0.0` Obs. | Unique Materials / Formulations | Distinct Static Inputs | Unique DOIs |
| --- | ---: | ---: | ---: | ---: |
| Organic photophysics | 344 | 80 | 185 | 40 |
| Alloys (mechanical) | 102 | 38 | 38 | 23 |
| Inorganic glasses | 49 | 41 | 41 | 10 |
| Polymers (homopolymers) | 30 | 14 | 15 | 3 |
| **Total (`v2.0.0`)** | **525** | **173** | **279** | **76** |

## 3. Property-Level Breakdown & `v2.1.0` Deep-Mine Expansion

Following `v2.0.0`, an article-level LLM entity-resolution pass (resolving parametric composition series, cross-table sample labels, and institutional prior-art PDFs) expanded coverage without adding any new 2026 literature beyond the sealed corpus:

- **Locked `v2.1.0` increments**: Inorganic glasses (**`49 → 101`**, `+52`, including `G_Young` `1 → 13` and `G_Tg` `11 → 34`) and Organic photophysics (**`344 → 381`**, `+37`).
- **Finalizing `v2.1.0` increments**: Alloys & Polymers (`+26` itemized in the deep-mine ledger + `+7` additional alloy observations verified from institutional prior-art PDFs currently folding into final closeout).

| System | Property | Unit | Sealed `v2.0.0` | Itemized `v2.1.0` Increment | Itemized Total (`v2.1.0` Draft) | Status |
| --- | --- | --- | ---: | ---: | ---: | --- |
| Organic | `O_Lambda_em` | nm | 154 | +16 | **170** | Locked |
| Organic | `O_Lambda_abs` | nm | 111 | +4 | **115** | Locked |
| Organic | `O_PLQY` | 1 | 79 | +17 | **96** | Locked |
| Alloy | `A_HV` | HV | 50 | +7 | **57** | Finalizing* |
| Alloy | `A_Elongation` | % | 19 | +6 | **25** | Finalizing* |
| Alloy | `A_YS` | MPa | 17 | +7 | **24** | Finalizing* |
| Alloy | `A_UTS` | MPa | 16 | +4 | **20** | Finalizing* |
| Glass | `G_Density_exp` | g/cm³ | 34 | +17 | **51** | Locked |
| Glass | `G_Tg` | K | 11 | +23 | **34** | Locked |
| Glass | `G_Young` | GPa | 1 | +12 | **13** | Locked |
| Glass | `G_HV` | GPa | 3 | 0 | **3** | Locked |
| Polymer | `P_Tg` | K | 20 | +2 | **22** | Finalizing* |
| Polymer | `P_Tm` | K | 10 | 0 | **10** | Finalizing* |
| **Total** | **13 properties** | — | **525** | **+115** | **640*** | *+7 manual-PDF alloy obs. finalizing* |
