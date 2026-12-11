# Post-cutoff cross-material benchmark v2.1.0: data curation and provenance

## Background & Summary

Evaluating general-purpose language models alongside domain-specialized machine learning models on materials property prediction requires test measurements that lie outside both pretraining corpora and public benchmark splits. Standard splits of established repositories such as Matbench [1], the multi-principal element alloy (MPEA) database [2], Deep4Chem [3], and SciGlass [4] evaluate interpolation or structural extrapolation on literature published years before frontier model cutoffs. Conversely, filtering new articles by publication year alone does not guarantee temporal isolation, because experimental papers frequently report baseline measurements on commercial alloys, reference dyes, or formulations synthesized in earlier studies.

Here we describe the source scope, screening rules, and step-by-step attrition counts of the strict post-cutoff cross-material benchmark (`v2.1.0`, registered 11 December 2026). Starting from 14,233 unique open-access candidate articles published between 1 March and 26 November 2026 in journals indexed by the Directory of Open Access Journals (DOAJ), five sequential screening gates (journal full-text accessibility, five-registry earliest-publication date verification against an inclusive 28 February 2026 cutoff, printed experimental value and condition filtering, sample-level dual first-publication and 55-dataset zero-overlap deduplication, and pre-prediction task coverage thresholds) yielded 847 verified primary experimental observations across 299 distinct materials from 128 articles: 797 observations in the nine-property default leaderboard (122 articles across organic photophysics, metallic alloys, and inorganic glasses) and 50 observations archived across four source-concentrated endpoints (8 articles), with three additional endpoints yielding zero eligible observations (Fig. 1 and Table 1).

![Dataset source scope and multi-stage screening workflow](../figures/fig4_v2_1_curation_workflow.png)

**Fig. 1 | Dataset source scope and multi-stage screening workflow (`v2.1.0`).** Step-by-step screening rules and article/observation counts from OpenAlex DOAJ literature retrieval (`2026-03-01` to `2026-11-26`) to the nine-property default leaderboard (`797` observations) and four archived low-coverage endpoints (`50` observations). [English PNG](../figures/fig4_v2_1_curation_workflow.png) · [English PDF](../figures/fig4_v2_1_curation_workflow.pdf) · [中文流程图 PNG](../figures/fig4_v2_1_curation_workflow_zh.png) · [中文矢量版 PDF](../figures/fig4_v2_1_curation_workflow_zh.pdf)

**Table 1 | Summary of screening stages, rules, and step-by-step counts.**

| Stage | Screening rule | Retained count | Excluded / partitioned count & breakdown |
| --- | --- | --- | --- |
| **Step 1. Source scope** | OpenAlex DOAJ open-access research articles (`type:article`, `is_in_doaj:true`, `has_doi:true`, `is_retracted:false`), `2026-03-01` to `2026-11-26`, excluding review/editorial titles | **14,233** unique candidate articles (`12,740` alloy/polymer sweep; `1,728` glass/organic sweep; `235` shared DOIs) | Retracted items and review/editorial title matches filtered at query time |
| **Step 2. Journal accessibility gate** | Journal machine-readable full-text verification rate $\ge 50\%$ (XML, HTML, PDF, or Europe PMC OA package) across `1,102` audited journals ([`journal_disposition_1102.csv`](../data/journal_disposition_1102.csv)) | **9,894** articles across **925** eligible DOAJ journals (`826` base + `99` domain extension journals) | **4,339** articles excluded in journals with $< 50\%$ full-text availability (`459` seed + `86` extension journals), pending rate (`63` journals), or zero target systems (`28` journals) |
| **Step 3. Article temporal gate** | Earliest public timestamp strictly $> \text{2026-02-28}$ across Crossref (including preprint/version relations), Europe PMC, OpenAIRE, DataCite repository links, and publisher pages | **8,899** post-cutoff primary research articles | **995** articles excluded: `535` linked preprints or versions $\le \text{2026-02-28}$; `233` earliest public date unconfirmed; `136` reviews/non-research; `76` published $\le \text{2026-02-28}$; `15` outside date window |
| **Step 4. Sample eligibility & 55-dataset deduplication** | (i) Exact printed experimental values under standard test conditions; (ii) closed static composition or molecular/repeat-unit structure; (iii) material and measurement both first public $> \text{2026-02-28}$; (iv) zero exact or near-neighbor overlap with `55` pinned public files | **847** verified primary observations (**299** distinct materials, **419** static inputs, **128** DOIs: `381` organic, `326` alloys, `106` glasses, `34` homopolymers) | Candidates failing target material definitions (commercial grades without batch stoichiometry, copolymers/blends/networks, solid films), plot-only curves, derived/non-standard quantities, pre-cutoff controls, or reference-dataset overlaps |
| **Step 5. Pre-prediction task coverage filter** | Joint endpoint thresholds locked before model evaluation: $N \ge 30$, unique DOIs $D \ge 7$, effective sources $\text{EffDOI} = N^2 / \sum n_j^2 \ge 5$, and largest single-DOI share $< 50\%$ | **797** observations in **Default leaderboard** (**9** properties, **3** systems, **268** materials, **386** inputs, **122** DOIs) | **50** observations archived across **4** source-concentrated tasks (`P_Tg` 24, `P_Tm` 10, `G_Young` 13, `G_HV` 3; $\text{EffDOI} \le 1.88$); **0** eligible observations across **3** tasks (`P_Density_exp`, `P_nD_exp`, `G_nD_exp`) |

---

## Methods

### Source scope and OpenAlex search queries (Steps 1 and 2)

All candidate articles were retrieved from the OpenAlex Works API (`https://api.openalex.org/works`) over the fixed publication window `2026-03-01` to `2026-11-26` using `type:article`, `primary_location.source.type:journal`, `primary_location.source.is_in_doaj:true`, `has_doi:true`, and `is_retracted:false` (Table 2). Titles matching review or survey patterns (`review`, `mini-review`, `overview`, `meta-analysis`, `bibliometric`, `recent advances`, `recent progress`, `state of the art`, or `scoping review`) were excluded. Non-DOAJ hybrid subscription journals and articles published after 26 November 2026 lie outside this frozen sampling frame.

To prevent partial-access bias within individual journals, we retained only journals in which at least 50% of date-qualified candidate articles provided verifiable machine-readable full text. Out of 1,102 DOAJ journals audited in [`data/journal_disposition_1102.csv`](../data/journal_disposition_1102.csv), 925 met the $\ge 50\%$ threshold (826 base journals covering alloy and polymer queries and 99 additional optical and glass journals), retaining 9,894 unique candidate DOIs and excluding 4,339 DOIs.

**Table 2 | Verbatim OpenAlex Boolean search queries (`2026-03-01` to `2026-11-26`).**

| Material domain | OpenAlex query field & verbatim Boolean expression | Candidate DOIs |
| --- | --- | ---: |
| **Metallic alloys** | `search`: `(alloy OR steel) AND ("yield strength" OR "ultimate tensile strength") AND ("tensile test" OR "tensile properties")`; `(alloy OR steel) AND ("elongation at break" OR "fracture elongation" OR "total elongation")`; `(alloy OR steel) AND ("Vickers hardness" OR "Vickers microhardness")` | 12,740 (combined alloy & polymer sweep; 8,758 in 826 base journals) |
| **Linear homopolymers** | `search`: `polymer AND ("glass transition temperature" OR "DSC Tg")`; `(polymer OR copolymer) AND "melting temperature" AND DSC`; `(polymer OR copolymer) AND ("measured density" OR pycnometry)`; `(polymer OR copolymer) AND ("refractive index" OR refractometry)` (co-run with historical `v1.0.0` DFT screening queries) | (included above) |
| **Inorganic glasses** | `search.title_and_abstract`: `(glass OR glasses OR glassy) AND (silicate OR borate OR phosphate OR tellurite OR chalcogenide OR oxide OR oxyfluoride OR fluoride OR germanate OR aluminosilicate OR borosilicate OR borotellurite OR sulfide OR selenide OR "melt quenching" OR "melt quenched" OR "inorganic glass") AND ("glass transition" OR "transition temperature" OR Tg OR "calorimetric transition" OR density OR "specific gravity" OR pycnometer OR Archimedes OR "refractive index" OR "refractive indices" OR refractometry OR "sodium D line" OR "Vickers hardness" OR Vickers OR microhardness OR "elastic modulus" OR "elastic moduli" OR "young modulus" OR "Young's modulus")` | 285 (1,728 combined with organic; 1,310 in 925 eligible journals) |
| **Organic photophysics** | `search.title_and_abstract`: `(fluorophore OR chromophore OR "organic dye" OR "fluorescent dye" OR "fluorescent probe" OR "organic emitter" OR "OLED emitter" OR BODIPY OR azaBODIPY OR fluorogenic OR "organic molecule" OR "small molecule" OR TADF OR AIE OR "aggregation-induced emission" OR coumarin OR carbazole OR rhodamine OR xanthene OR cyanine OR chalcone OR naphthalimide OR perylene OR quinoline OR merocyanine) AND (photoluminescence OR "quantum yield" OR "quantum efficiency" OR PLQY OR photophysics OR photophysical OR "optical properties" OR fluorescence OR fluorescence spectra OR "fluorescence maxima" OR "fluorescence maximum" OR "emission maximum" OR "emission maxima" OR "emission peak" OR "emission wavelength" OR "absorption maximum" OR "absorption maxima" OR "absorption peak" OR "absorption wavelength" OR solvatochromic)` | 1,456 (included in 1,728 union; 14,233 total unique DOIs across all domains) |

### Multi-registry article temporal gate (Step 3)

Because journal issue dates in OpenAlex can lag initial online release or preprint posting, each of the 9,894 in-scope DOIs was checked across five independent bibliographic and version registries: (1) Crossref (`published-online`, `published-print`, `published`, `issued`, `created`, and `posted` dates, plus recursive traversal of `has-preprint`, `is-preprint-of`, `has-version`, `is-version-of`, `has-manuscript`, and `is-manuscript-of` links); (2) Europe PMC and NCBI PMC electronic publication and preprint records; (3) the OpenAIRE Research Graph; (4) DataCite `relatedIdentifier` links covering Zenodo, Figshare, Dryad, and institutional data repositories; and (5) publisher landing-page history headers and arXiv `v1` submission dates. Retaining only articles whose earliest verified timestamp across all five registries exceeded `2026-02-28` removed 995 articles and left 8,899 post-cutoff research articles (Table 1).

### Sample-level eligibility, standardization, and 55-dataset deduplication (Step 4)

Candidate observations extracted from the full texts and supplementary files of the 8,899 date-cleared articles [5] had to pass four sample-level requirements:

1. **Printed experimental values and standard test conditions.** Only exact numerical values printed in primary or supplementary tables, author Source Data files, specimen-linked body text, or printed numeric labels stamped onto figure bars or points were accepted; visual reading or pixel digitization from unlabeled curves, thermograms, stress-strain traces, or scatter plots was prohibited. Each of the 16 target properties enforced fixed experimental technique and ambient/medium constraints (Table 3), excluding derived or surrogate quantities (such as Makishima-Mackenzie calculated glass moduli, nanoindentation reduced moduli $E_r$, optical-bandgap refractive index estimates, nonlinear $n_2$ coefficients, dynamic mechanical analysis $\tan\delta$ peaks for polymer $T_g$, molecular-dynamics densities, elevated-temperature or compressive alloy tests, and solid-state or mixed-solvent optical spectra).
2. **Closed static structure and composition inputs.** Alloy compositions require at least two elements ($Z \in [1, 118]$) in atomic (`at`) or weight (`wt`) percent closing to $100$ within $10^{-8}$ (excluding commercial alloy designations lacking batch compositions) and are converted to 12-decimal atomic fractions using IUPAC atomic weights. Inorganic glass compositions require molar oxide or elemental fractions closing to $1$ within $10^{-8}$ (excluding batches with unverified volatilization compensation) and are reduced stoichiometrically to elemental mole fractions. Organic photophysical records require canonical isomeric RDKit SMILES without wildcards or atom maps for both the chromophore and a single connected pure liquid solvent (with IUPAC names resolved via OPSIN and verified against structure figures). Polymer records require a single connected linear homopolymer repeat unit with two unmapped terminal `[*]` attachment points canonicalized under periodic symmetry (excluding copolymers, blends, crosslinked networks, and composites).
3. **Sample-level dual first-publication provenance.** Both the normalized material identity (`material_first_public`) and the specimen measurement (`answer_first_public`) had to be newly synthesized or first disclosed after `2026-02-28`, verified via explicit table/page locators and antecedent citation checks (including direct inspection of 20 cited historical subscription PDFs). Pre-cutoff reference controls re-measured in 2026 papers (for example, a `25 Li2O - 15 Al2O3 - 60 B2O3` mol% baseline glass previously tabulated in `10.1016/j.jnoncrysol.2018.09.018` and a borotellurite base glass previously published in `10.1016/j.apradiso.2025.111799`) and specimens with unconfirmed thesis dates or internal text-versus-table value conflicts were excluded.
4. **Zero-overlap deduplication against 55 pinned reference datasets.** Every candidate was checked against 52 pinned public alloy and polymer training/validation files plus `SciGlass v2.0`, `Deep4Chem v2`, and `Deep4Chem v3` ([`data/pinned_training_and_reference_assets_55.csv`](../data/pinned_training_and_reference_assets_55.csv)). Both exact matches and near-neighbor matches were excluded: within $\max_k |x_k - x_k^{\text{ref}}| \le 0.001$ ($0.1\text{ at.\%}$) for alloys across `Matbench Steels` [1], `Borg et al. MPEA` [2], and `r22`/`r26` splits; within $\max_k |\Delta p_k| \le 0.05\text{ percentage points}$ across `SciGlass v2.0` [4] `Gcomp` (`wt%` and `mol%`) and `AtMol` tables for glasses; across all solvents by canonical SMILES, 14-character `InChIKey` connectivity skeleton, and counterion-stripped parent chromophore connectivity block ($\ge 6$ heavy atoms containing carbon) in `Deep4Chem v2/v3` [3]; and by exact, stereo-agnostic, or counterion-stripped (`[Na+]`, `[K+]`, `[Cl-]`) periodic repeat units across `PolyMetriX`, `OpenPoly`, `PolyBench26`, `MMPolymer`, `PerioGT`, `PolyGraphMT`, `SimPoly`, `nd2023`, and `r10`/`r26` polymer splits.

**Table 3 | Experimental task definitions, measurement conditions, target units, and `v2.1.0` counts.**

| Task ID | Material system | Property & required experimental method | Standard condition filter | Target unit & conversion | Static input fields | `v2.1.0` records ($D$ DOIs) & tier |
| --- | --- | --- | --- | --- | --- | --- |
| `O_Lambda_em` | Organic photophysics | Fluorescence / photoluminescence emission maximum ($\lambda_{\text{em,max}}$) | Single pure liquid solvent | `nm` ($> 0$) | `chromophore_smiles`, `solvent_smiles` | 170 (31) · Default leaderboard |
| `O_Lambda_abs` | Organic photophysics | First / principal UV-Vis absorption maximum ($\lambda_{\text{abs,max}}$) | Single pure liquid solvent | `nm` ($> 0$) | `chromophore_smiles`, `solvent_smiles` | 115 (28) · Default leaderboard |
| `O_PLQY` | Organic photophysics | Photoluminescence quantum yield ($\Phi_{\text{QY}}$) | Single pure liquid solvent | `1` ($[0, 1]$; $\% \times 0.01$) | `chromophore_smiles`, `solvent_smiles` | 96 (21) · Default leaderboard |
| `A_HV` | Alloys | Bulk Vickers hardness / microhardness | Room temperature, bulk specimen | `HV` ($> 0$) | `basis` (`at`\|`wt`), `composition` | 146 (34) · Default leaderboard |
| `A_YS` | Alloys | Uniaxial tensile yield / $0.2\%$ proof strength | Room temperature, tension only | `MPa` ($\text{GPa} \times 10^3$) | `basis` (`at`\|`wt`), `composition` | 72 (34) · Default leaderboard |
| `A_UTS` | Alloys | Uniaxial ultimate tensile strength | Room temperature, tension only | `MPa` ($\text{GPa} \times 10^3$) | `basis` (`at`\|`wt`), `composition` | 67 (37) · Default leaderboard |
| `A_Elongation` | Alloys | Uniaxial tensile fracture / total elongation | Room temperature, tension only | `%` ($\ge 0$) | `basis` (`at`\|`wt`), `composition` | 41 (17) · Default leaderboard |
| `G_Density_exp` | Inorganic glasses | Bulk experimental density (Archimedes / pycnometry) | Room temperature, bulk glass | `g/cm³` ($\text{kg/m}^3 \times 10^{-3}$) | `basis` (`mol`), `composition_kind`, `composition` | 51 (14) · Default leaderboard |
| `G_Tg` | Inorganic glasses | Glass transition temperature (DSC / DTA / TMA) | Confirmed amorphous glass | `K` ($^{\circ}\text{C} + 273.15$) | `basis` (`mol`), `composition_kind`, `composition` | 39 (8) · Default leaderboard |
| `P_Tg` | Homopolymers | Glass transition temperature (DSC) | Linear homopolymer (no DMA $\tan\delta$) | `K` ($^{\circ}\text{C} + 273.15$) | `smiles` (2-star repeat unit) | 24 (4) · Archived |
| `P_Tm` | Homopolymers | Melting peak temperature (DSC) | Linear homopolymer | `K` ($^{\circ}\text{C} + 273.15$) | `smiles` (2-star repeat unit) | 10 (3) · Archived |
| `G_Young` | Inorganic glasses | Experimental specimen Young's modulus (ultrasonic / mechanical) | Excludes theoretical & indentation $E_r$ | `GPa` ($> 0$) | `basis` (`mol`), `composition_kind`, `composition` | 13 (2) · Archived |
| `G_HV` | Inorganic glasses | Bulk Vickers microhardness | Room temperature, experimental indentation | `GPa` ($> 0$) | `basis` (`mol`), `composition_kind`, `composition` | 3 (1) · Archived |
| `P_Density_exp` | Homopolymers | Bulk experimental density (pycnometry / Archimedes / column) | Linear homopolymer (excludes MD) | `g/cm³` | `smiles` (2-star repeat unit) | 0 (0) · Zero coverage |
| `P_nD_exp` | Homopolymers | Experimental refractive index | Sodium D line ($\approx 589.3\text{ nm}$), homopolymer | `1` ($> 0$) | `smiles` (2-star repeat unit) | 0 (0) · Zero coverage |
| `G_nD_exp` | Inorganic glasses | Experimental refractive index | Sodium D line ($\approx 589.3\text{ nm}$), bulk glass | `1` ($> 0$) | `basis` (`mol`), `composition_kind`, `composition` | 0 (0) · Zero coverage |

### Pre-prediction task coverage filter (Step 5)

Let study $j \in \{1, \dots, D\}$ contribute $n_j$ deduplicated observations to an endpoint, with $N = \sum_{j=1}^D n_j$ and effective source count $\text{EffDOI} = N^2 / \sum_{j=1}^D n_j^2$. Prior to any `v2.1.0` model prediction, endpoints were required to satisfy four joint criteria in exact integer arithmetic: $N \ge 30$, $D \ge 7$, $N^2 \ge 5 \sum_{j=1}^D n_j^2$ ($\text{EffDOI} \ge 5$), and $2 \max_j n_j < N$ (largest single-DOI share $< 50\%$). Nine tasks across three material systems met all four criteria ($\text{EffDOI}$ from $7.49$ to $26.25$; largest single-DOI share $< 20\%$), yielding the 797-observation default leaderboard. Four tasks (`P_Tg`, `P_Tm`, `G_Young`, and `G_HV`, totaling 50 observations across 8 DOIs) had $\text{EffDOI} \le 1.88$ and single-study shares of $70.0\%$ to $100.0\%$ and were placed in the archive outside default rankings; three tasks (`P_Density_exp`, `P_nD_exp`, and `G_nD_exp`) had zero eligible observations.

---

## Data Records

Each `v2.1.0` record represents one primary experimental measurement on a post-cutoff specimen paired with its standardized static input, partitioned across three physically separate JSON Lines files linked by an `HMAC-SHA256` identifier (`OOD21-<32-hex>`) alongside a project-wide material exclusion key file and two public CSV registries (Table 4).

**Table 4 | Structure of `v2.1.0` data records and public provenance registries.**

| File / registry | Access tier | Contents & fields |
| --- | --- | --- |
| `QUERIES.jsonl` & `anonymous_inputs/<task>.jsonl` (plus `underpowered_archive/`) | Model-facing input | `797` default leaderboard records (`50` archived), containing strictly four keys: `query_id`, `target`, `unit`, and `input` (Table 3), with zero DOIs, sample names, or processing notes. |
| `evaluation_only/TRUTH.jsonl` & `EXCLUDED_UNDERPOWERED_TRUTH.jsonl` | Scoring package (embargoed during blind evaluation) | Aligned 1:1 with `query_id`: `value`, `reported_value`, `reported_unit`, `doi`, `first_public_date`, `material_first_public`, `answer_first_public`, `public_source`, and `locator`. |
| `evaluation_only/BLIND_AUDIT_INDEX.jsonl` & `blind_audit_only/` (`800` files) | Post-scoring attribution only | Physical audit files storing non-input experimental context (`processing_and_protocol_notes`, `characterization_evidence`, `author_mechanism_attribution`, `protocol_or_data_anomaly_flags`). |
| `TRAINING_EXCLUSION_KEYS.v2.1.0.jsonl` | Training / retrieval filter | `299` material-group records covering all `847` observations, listing canonical identities and verified aliases excluded from training, validation, and ICL retrieval pools. |
| [`data/journal_disposition_1102.csv`](../data/journal_disposition_1102.csv) | Public in repository | `1,102` audited DOAJ journals (`ISSN-L` / OpenAlex source IDs, full-text verification rates, and $\ge 50\%$ eligibility decisions for the `925` admitted journals). |
| [`data/pinned_training_and_reference_assets_55.csv`](../data/pinned_training_and_reference_assets_55.csv) | Public in repository | `55` pinned training, validation, and reference datasets (`52` alloy/polymer benchmark files plus `SciGlass v2.0` and `Deep4Chem v2/v3`) with SHA-256 digests. |

An illustrative model-facing query record (shown using a pre-cutoff reference pair, benzene in cyclohexane, to illustrate the JSON schema without exposing held-out `v2.1.0` structures) has the form:

```json
{
  "query_id": "OOD21-00000000000000000000000000000000",
  "target": "O_Lambda_abs",
  "unit": "nm",
  "input": {
    "chromophore_smiles": "c1ccccc1",
    "solvent_smiles": "C1CCCCC1"
  }
}
```

---

## Technical Validation

Automated release verification (`build_release_v2_1.py --verify`) confirmed 1:1 key alignment across all 847 records, zero duplicate observations, physical value bounds ($\Phi_{\text{QY}} \in [0, 1]$, elongation $\ge 0$, wavelengths, strengths, hardnesses, densities, moduli, and Kelvin temperatures $> 0$), zero exact and zero near-neighbor overlaps against all 55 pinned reference files, SHA-256 integrity across all 800 `blind_audit_only/` files (0 missing), and 100% rejection across 6,776 automated blind-field schema-injection probes.

Because distinct experimental states sharing a static input are preserved rather than collapsed, the 797-record default leaderboard also provides two internal identifiability checks (Table 5): within-article multi-solvent chromophore pairs where the state variable (`solvent_smiles`) is visible to models, and repeated static alloy compositions across unrecorded thermomechanical states, which define exact finite-sample lower bounds on RMSE and MAE for any deterministic static-composition predictor.

**Table 5 | Multi-solvent organic groups and repeated-composition alloy static-input error bounds in the default leaderboard.**

| Subset & task | Multi-state groups | Records in multi-state groups (of total $N$) | Distinct within-study pairs / states | Empirical static-input minimum RMSE | Empirical static-input minimum MAE |
| --- | ---: | ---: | ---: | ---: | ---: |
| `O_Lambda_em` (`nm`) | 31 | 133 / 170 | 303 solvent pairs (36 single-solvent groups) | Not applicable (solvent in input) | Not applicable |
| `O_Lambda_abs` (`nm`) | 18 | 79 / 115 | 190 solvent pairs (36 single-solvent groups) | Not applicable (solvent in input) | Not applicable |
| `O_PLQY` (`1`) | 15 | 64 / 96 | 122 solvent pairs (31 single-solvent groups) | Not applicable (solvent in input) | Not applicable |
| `A_HV` (`HV`) | 21 | 91 / 146 | Unrecorded processing / heat-treatment states | 37.660 HV | 13.312 HV |
| `A_YS` (`MPa`) | 12 | 34 / 72 | Unrecorded processing / heat-treatment states | 119.852 MPa | 51.374 MPa |
| `A_UTS` (`MPa`) | 12 | 34 / 67 | Unrecorded processing / heat-treatment states | 81.633 MPa | 39.901 MPa |
| `A_Elongation` (`%`) | 6 | 20 / 41 | Unrecorded processing / heat-treatment states | 6.843 % | 3.121 % |

---

## Usage Notes and Data Availability

All evaluated language models and domain-specialized baselines must consume identical per-task `QUERIES.jsonl` shards, exclude all 299 material groups in `TRAINING_EXCLUSION_KEYS.v2.1.0.jsonl` from training and retrieval pools, and report DOI-clustered confidence intervals where multiple observations originate from the same study (in particular `G_Tg` with $D = 8$ DOIs and `A_HV` where one study contributes 28 of 146 records). While blind evaluations on `v2.1.0` are in progress, sample-level DOIs, structures, compositions, and measured labels are withheld from public web indexing and locked via the SHA-256 digests in Table 6.

**Table 6 | SHA-256 pre-commitment digests of the sealed `v2.1.0` benchmark files (`2026-12-11`).**

| Registered artifact | Scope | SHA-256 digest |
| --- | --- | --- |
| `MANIFEST.json` | Complete `v2.1.0` release file manifest | `6786c10f192c156d5c5bb20c356a376a5b28aea35853d2722a50da499aa790cb` |
| `ENDPOINT_GOVERNANCE.json` | Pre-prediction task coverage rules & member hashes | `f1baa0af6a03d41716f73caea36f7ca758bb9570b0fb1d2d67b6771d95fb0032` |
| `QUERIES.jsonl` | Default leaderboard anonymous static inputs (`797` records, `9` tasks) | `02da6ce0da5c720d8aa23bf96f2e56f887d811b6fc2772c4d5ada11e39753c3d` |
| `TRUTH.jsonl` | Default leaderboard ground-truth values & locators (`797` records) | `b8b37dd0ec399e65cb84ee79e3fb77a3011a2436647b8c218bcbcb91d77a06ff` |
| `underpowered_archive/QUERIES.jsonl` | Archived low-coverage anonymous inputs (`50` records, `4` tasks) | `659f3604308bc6b43ddf2b12085ccf5e931ee3a2d191406141d9840f03bf29bf` |
| `EXCLUDED_UNDERPOWERED_TRUTH.jsonl` | Archived low-coverage ground-truth values & locators (`50` records) | `b0e72a1ca31995229edb48310a02d82cd2de2e1e14260656e52ed3c0fc7075a4` |
| `TRAINING_EXCLUSION_KEYS.v2.1.0.jsonl` | Canonical material isolation keys (`299` material groups, `847` records) | `093383111d083a9687af1903f81b6c64a4ec40525d517bc0a54819ba77d2dc71` |
| `v2.0.0.json` | Sealed predecessor release registry (`525` records, `37` files) | `f317a80db0f77535c3b7de8f48d67f400c8b764933ef23dc5d55483eacde429b` |

---

## References

1. Dunn, A., Wang, Q., Ganose, A., Dopp, D. & Jain, A. Benchmarking materials property prediction methods: the Matbench test set and Automatminer reference algorithm. *npj Comput. Mater.* **6**, 138 (2020).
2. Borg, C. K. H. et al. Expanded dataset of mechanical properties and observed phases of multi-principal element alloys. *Sci. Data* **7**, 430 (2020).
3. Joung, J. F., Han, M., Jeong, M. & Park, S. Experimental database of optical properties of organic compounds. *Sci. Data* **7**, 295 (2020).
4. Cassar, D. R. GlassNet: a multitask deep neural network for predicting many glass properties. *Ceram. Int.* **49**, 36013–36024 (2023).
5. Polak, M. P. & Morgan, D. Extracting accurate materials data from research papers with conversational language models and prompt engineering. *Nat. Commun.* **15**, 1569 (2024).
