# Post-cutoff cross-material benchmark v2.1.0: data curation and provenance

## Background & Summary

Evaluating general-purpose language models alongside domain-specialized machine learning models on materials property prediction requires test measurements that lie outside both pretraining corpora and public benchmark splits. Standard random or scaffold splits of established repositories such as Matbench [1], the multi-principal element alloy (MPEA) database [2], Deep4Chem [3], and SciGlass [4] evaluate interpolation or structural extrapolation on literature published years before frontier model cutoffs. Conversely, filtering new articles by publication year alone does not guarantee temporal isolation, because experimental papers routinely report baseline measurements on commercial alloys, reference dyes, or formulations synthesized in earlier studies.

Here we describe the curation, provenance verification, and validation of the strict post-cutoff cross-material benchmark (`v2.1.0`, registered 11 December 2026). All candidate articles were drawn from open-access journals indexed in the Directory of Open Access Journals (DOAJ) within a fixed publication window from 1 March to 26 November 2026, strictly after an inclusive knowledge cutoff of 28 February 2026. Every retained record requires primary printed experimental values, closed static composition or molecular structure inputs, sample-level verification that both the material identity and the measured value first appeared publicly after 28 February 2026, and zero exact or near-neighbor overlap with 55 pinned public training and reference files. Prior to model evaluation, four joint sample-size and source-diversity thresholds partitioned the 847 verified records (299 distinct materials from 128 articles) into a nine-property default leaderboard of 797 records across organic photophysics, metallic alloys, and inorganic glasses (122 articles) and an archive of 50 records across four low-coverage tasks (8 articles), with three additional tasks yielding zero eligible records (Fig. 1).

![Literature curation and provenance workflow](../figures/fig4_v2_1_curation_workflow.png)

**Fig. 1 | Literature curation and provenance workflow for `v2.1.0`.** Candidate articles published between 1 March and 26 November 2026 were retrieved across three bounded streams, screened against five bibliographic and version registries against the 28 February 2026 cutoff, audited at the sample level for primary printed measurements, dual first-publication provenance, and zero overlap with 55 reference datasets, and partitioned prior to model prediction into the nine-property default leaderboard and four archived endpoints. [English PNG](../figures/fig4_v2_1_curation_workflow.png) · [English PDF](../figures/fig4_v2_1_curation_workflow.pdf) · [中文流程图 PNG](../figures/fig4_v2_1_curation_workflow_zh.png) · [中文矢量版 PDF](../figures/fig4_v2_1_curation_workflow_zh.pdf)

---

## Methods

### Literature identification and journal accessibility

Candidate primary research articles were identified through the OpenAlex Works API (`type:article`, `primary_location.source.type:journal`, `primary_location.source.is_in_doaj:true`, `has_doi:true`, `is_retracted:false`) over the fixed publication window `2026-03-01` to `2026-11-26`. Articles matching review or editorial title patterns (`review`, `mini-review`, `overview`, `meta-analysis`, `bibliometric`, `recent advances`, `recent progress`, `state of the art`, or `scoping review`) were excluded prior to full-text retrieval. To avoid within-journal selection bias from broken links or paywalled supplements, a journal was eligible only if at least 50% of its date-qualified candidate articles yielded verifiable machine-readable full text (publisher XML, HTML, PDF, or Europe PMC open-access packages). Across 1,102 audited DOAJ journals ([`data/journal_disposition_1102.csv`](../data/journal_disposition_1102.csv)), 826 formed the base journal scope (`included_base`), 99 formed the cross-material extension (`included_extension_ge50`, giving 925 eligible journals), 86 fell below the 50% full-text threshold (`excluded_below_50`, alongside 459 low-accessibility journals identified in the initial seed audit), 63 lacked sufficient date-cleared articles to establish retrieval rates (`pending_date_or_retrieval`), and 28 contained no target material systems (`excluded_no_eligible_target`).

Literature discovery proceeded through three bounded streams (Table 1). In the first stream (alloys and homopolymers), 15 Boolean full-text queries (8 targeting experimental alloy and polymer tasks, co-run with 7 computational screening queries retained from `v1.0.0`) returned 12,740 unique DOIs, of which 8,758 fell within the 826 base journals and 3,982 were excluded by the journal accessibility threshold. In the second stream (inorganic non-metallic glasses and organic photophysical chromophores), nine monthly title-and-abstract queries (`search.title_and_abstract`) returned 285 glass hits and 1,456 organic hits, corresponding to 1,728 unique DOIs (1,147 in the 826 base journals and 581 in newly encountered DOAJ journals). In the third stream (cross-corpus glass transition check), we computed the set difference between the 7,969 date-cleared local full texts from the first stream and the 1,728 DOIs from the second stream, locating inorganic glass studies whose abstracts emphasized radiation shielding or optical doping rather than calorimetric terms. Filtering titles for `glass`, `glasses`, `borotellurite`, or `borosilicate` while excluding fibers, metallic glasses, porous scaffolds, and composites identified exactly three candidate articles (16 candidate $T_g$ rows) containing quantitative molar oxide tables and printed differential scanning calorimetry (DSC) or differential thermal analysis (DTA) values. Non-DOAJ hybrid journals and articles published after 26 November 2026 lie outside this sampling frame.

**Table 1 | OpenAlex discovery queries and initial article counts (`2026-03-01` to `2026-11-26`).**

| Stream & target scope | OpenAlex search parameter & verbatim Boolean query | Raw unique DOIs | In-scope DOIs |
| --- | --- | ---: | ---: |
| **Alloys & homopolymers** (`826` base journals; 15-query sweep) | `search`: `polymer AND ("glass transition temperature" OR "DSC Tg")`; `(polymer OR copolymer) AND "melting temperature" AND DSC`; `(polymer OR copolymer) AND ("measured density" OR pycnometry)`; `(polymer OR copolymer) AND ("refractive index" OR refractometry)`; `(alloy OR steel) AND ("yield strength" OR "ultimate tensile strength") AND ("tensile test" OR "tensile properties")`; `(alloy OR steel) AND ("elongation at break" OR "fracture elongation" OR "total elongation")`; `(alloy OR steel) AND ("Vickers hardness" OR "Vickers microhardness")` (co-run with 8 DFT screening queries from `v1.0.0`) | 12,740 | 8,758 |
| **Inorganic glasses** (`925` extended journals; 9 monthly windows) | `search.title_and_abstract`: `(glass OR glasses OR glassy) AND (silicate OR borate OR phosphate OR tellurite OR chalcogenide OR oxide OR oxyfluoride OR fluoride OR germanate OR aluminosilicate OR borosilicate OR borotellurite OR sulfide OR selenide OR "melt quenching" OR "melt quenched" OR "inorganic glass") AND ("glass transition" OR "transition temperature" OR Tg OR "calorimetric transition" OR density OR "specific gravity" OR pycnometer OR Archimedes OR "refractive index" OR "refractive indices" OR refractometry OR "sodium D line" OR "Vickers hardness" OR Vickers OR microhardness OR "elastic modulus" OR "elastic moduli" OR "young modulus" OR "Young's modulus")` | 285 | 1,728 (union with organic) |
| **Organic chromophores** (`925` extended journals; 9 monthly windows) | `search.title_and_abstract`: `(fluorophore OR chromophore OR "organic dye" OR "fluorescent dye" OR "fluorescent probe" OR "organic emitter" OR "OLED emitter" OR BODIPY OR azaBODIPY OR fluorogenic OR "organic molecule" OR "small molecule" OR TADF OR AIE OR "aggregation-induced emission" OR coumarin OR carbazole OR rhodamine OR xanthene OR cyanine OR chalcone OR naphthalimide OR perylene OR quinoline OR merocyanine) AND (photoluminescence OR "quantum yield" OR "quantum efficiency" OR PLQY OR photophysics OR photophysical OR "optical properties" OR fluorescence OR fluorescence spectra OR "fluorescence maxima" OR "fluorescence maximum" OR "emission maximum" OR "emission maxima" OR "emission peak" OR "emission wavelength" OR "absorption maximum" OR "absorption maxima" OR "absorption peak" OR "absorption wavelength" OR solvatochromic)` | 1,456 | (included in 1,728 union) |
| **Cross-corpus glass $T_g$ check** | Set difference of the 7,969 date-cleared Stream 1 local full texts minus the 1,728 Stream 2 DOIs; title match on `glass\|glasses\|borotellurite\|borosilicate` with quantitative molar oxide tables and printed DSC/DTA $T_g$ (excluding fibers, metallic glasses, scaffolds, and composites) | 3 | 3 |

### Multi-registry temporal screening and sample-level provenance

Because OpenAlex publication dates can reflect volume or issue assignment rather than initial online release, every candidate DOI in the first stream (8,758) and second stream (1,728) was cross-checked across five independent bibliographic and version sources: (1) Crossref (`published-online`, `published-print`, `published`, `issued`, `created`, and `posted` timestamps, together with recursive traversal of `has-preprint`, `is-preprint-of`, `has-version`, `is-version-of`, `has-manuscript`, and `is-manuscript-of` relations); (2) Europe PMC and NCBI PMC electronic release and preprint records; (3) the OpenAIRE Research Graph; (4) DataCite `relatedIdentifier` links covering Zenodo, Figshare, Dryad, and institutional repositories (1,142 linked DOI pairs audited in Stream 1 and 287 in Stream 2); and (5) publisher landing-page history headers and arXiv `v1` submission dates. An article cleared temporal screening only when the minimum verified timestamp across all registries was strictly later than `2026-02-28` and no unverified earlier version remained pending (Table 2).

**Table 2 | Article-level temporal and journal-accessibility screening outcomes.**

| Screening disposition | Alloys & homopolymers (Stream 1) | Glasses & organic (Stream 2) | Cross-corpus glass $T_g$ (Stream 3) |
| --- | ---: | ---: | ---: |
| Candidate DOIs entering temporal check | 8,758 | 1,728 | 3 (pre-cleared in Stream 1) |
| Excluded: linked preprint or earlier version $\le \text{2026-02-28}$ | 471 | 94 | 0 |
| Excluded: primary publication date $\le \text{2026-02-28}$ | 51 | 37 | 0 |
| Excluded: review, editorial, or secondary compilation | 31 | 143 | 0 |
| Excluded: outside `2026-03-01` to `2026-11-26` window | 14 | 2 | 0 |
| Excluded: earliest public date unconfirmed across registries | 222 | 159 | 0 |
| **Passed five-registry article temporal check** | **7,969** | **1,293** | **3** |
| Excluded: journal retrieval rate $< 50\%$ or pending disposition | 0 (pre-filtered to 826 journals) | 213 | 0 |
| Excluded: machine-readable full text unavailable | 0 (resolved during extraction) | 28 | 0 |
| **Entered full-text sample extraction** | **7,969** | **1,052** | **3** |

Clearing the article-level date gate does not establish that every specimen inside an article is new. Each extracted candidate was audited for dual first-publication provenance: both the normalized material identity (`material_first_public`) and the specimen-specific measurement (`answer_first_public`) had to be newly synthesized or first disclosed after `2026-02-28`, supported by an explicit source locator and antecedent citation check. Where post-cutoff papers cited subscription articles for baseline or control materials, 20 targeted historical PDFs were inspected directly, and any specimen whose antecedent composition or release date could not be verified was excluded. For example, a 2026 lithium aluminoborate glass study reported density and $T_g$ values alongside specimen `LAB-15` ($25\text{ Li}_2\text{O}\text{–}15\text{ Al}_2\text{O}_3\text{–}60\text{ B}_2\text{O}_3\text{ mol\%}$); inspection of Table 1 in the cited 2018 paper (`10.1016/j.jnoncrysol.2018.09.018`) confirmed prior publication of the same nominal formulation, excluding `LAB-15`. Similarly, in the cross-corpus glass audit of `10.3390/jfb17050240`, the base borotellurite formulation `TB` matched a 2025 article by the same group (`10.1016/j.apradiso.2025.111799`), while the `Y2O3`-substituted `TBY` specimens traced to a 2026 thesis with an unconfirmed release date and partial $\text{YPO}_4$ crystallization, excluding all five rows. Conversely, table-by-table comparison of the five $\text{TeO}_2$-substituted multicomponent silicate glasses in Stream 3 Study #2 (core DOI withheld during blind model evaluation) against the authors' 2024 silicate matrices confirmed altered $\text{B}_2\text{O}_3$, $\text{Al}_2\text{O}_3$, $\text{CaO}$, and $\text{MgO}$ fractions and newly added $\text{Na}_2\text{O}$ and $\text{SnO}_2$, establishing post-cutoff first publication on 18 May 2026.

### Property definitions and value extraction

Candidate extraction combined two-stage table-focused language-model reading (`Refine-R1`, verified at 27/27 article recall and 101/104 reference observation alignment on a 27-article development set [5]) with full-text verification against source tables, methods sections, and supplementary files (1,146 PMC and publisher supplementary packages audited). Only exact numerical values printed in primary or supplementary tables, author Source Data spreadsheets, specimen-linked body text, or printed numeric labels stamped directly onto figure bars or data points were accepted. Values requiring visual interpolation or pixel digitization from unlabeled curves, thermograms, stress-strain traces, or scatter plots were excluded.

All 16 candidate experimental endpoints were governed by fixed measurement definitions and unit conversions using exact decimal arithmetic (Table 3). For organic chromophores, measurements were restricted to single pure liquid solvents, excluding solid films, crystalline powders, binary or ternary solvent mixtures, aqueous buffers with unspecified ionic additives, and micellar media, consistent with solution-phase split conventions in Deep4Chem [3]; quantum yields exceeding 1 were rejected. For metallic alloys, only bulk room-temperature uniaxial tensile properties (yield strength, ultimate tensile strength, and fracture elongation) and room-temperature bulk Vickers hardness were retained, excluding compressive or flexural tests, elevated-temperature or cryogenic tests, and surface coatings. For inorganic glasses, bulk room-temperature density (Archimedes or pycnometry), calorimetric or thermomechanical $T_g$ on confirmed amorphous specimens, experimental specimen Young's modulus, Vickers microhardness, and sodium D-line ($589.3\text{ nm}$) refractive index were targeted; theoretical Makishima-Mackenzie elastic moduli, nanoindentation reduced moduli ($E_r$), optical-bandgap refractive index estimates, nonlinear $n_2$ coefficients, and measurements at non-D-line wavelengths ($515, 587.6,\text{ or }1030\text{ nm}$) were excluded. For polymers, $T_g$ and $T_m$ required DSC measurements on linear homopolymers, excluding dynamic mechanical analysis ($\tan\delta$) peaks, molecular-dynamics densities, copolymers, blends, crosslinked networks, and filled composites. Two edge-case audit rulings from `v2.0.0` were preserved: in one archived polymer study (DOI recorded in the embargoed archive ledger), 24 DSC observations verified from body text, Table 2, and supplementary PDF were retained where the sole unread supplement was an `MP4` self-healing video; in one alloy study (DOI recorded in `TRUTH.jsonl`), two room-temperature strength values verified from printed body text and printed Figure 7a,b numeric labels were retained.

**Table 3 | Experimental task definitions, measurement conditions, target units, and static inputs.**

| Task ID | Material system | Property & required experimental method | Standard condition filter | Target unit & conversion | Static input fields | `v2.1.0` records ($D$ DOIs) & status |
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

### Structure and composition standardization and reference deduplication

Each candidate record was standardized into a canonical material identity key and screened against 52 pinned public alloy and polymer training and validation files plus three cross-material reference databases (`SciGlass v2.0`, `Deep4Chem v2`, and `Deep4Chem v3`; all 55 file SHA-256 digests are listed in [`data/pinned_training_and_reference_assets_55.csv`](../data/pinned_training_and_reference_assets_55.csv)).

**Alloys.** Quantitative compositions require at least two elements ($Z \in [1, 118]$) in atomic (`at`) or weight (`wt`) percent closing to $100$ within an absolute tolerance of $10^{-8}$. Unresolved commercial grade designations without batch compositions are excluded. Weight percentages $w_k$ are converted to atomic fractions $x_k = (w_k / M_k) / \sum_m (w_m / M_m)$ using standard IUPAC atomic weights $M_k$ in exact rational arithmetic and serialized to 12 decimal places. Any candidate matching a reference alloy exactly or within $\max_k |x_k - x_k^{\text{ref}}| \le 0.001$ ($0.1\text{ at.\%}$) across `Matbench Steels` [1], `Borg et al. MPEA` [2], or the `r22`/`r26` alloy splits is excluded. Distinct processing or heat-treatment states of a novel post-cutoff composition share one material key while remaining separate measurement records.

**Inorganic glasses.** Compositions are expressed on a molar basis (`mol`) over oxide stoichiometry tokens or elements closing to $1$ within $10^{-8}$ (polymorph labels such as $\alpha\text{-Fe}_2\text{O}_3$ map to $\text{Fe}_2\text{O}_3$). Carbonate precursors are converted to nominal oxides only when explicitly defined by the authors' batch table; formulations with unverified volatilization compensation (such as the six oxyfluoride rows in `10.1038/s41598-026-67626-3`, which added $+10\text{ wt\%}$ excess $\text{MgF}_2$ and $\text{LiF}$ alongside $\text{Pb}_3\text{O}_4$ decomposition and reported $405\ ^{\circ}\text{C}$ in text versus $408\ ^{\circ}\text{C}$ in Table 5) are excluded. Oxide mole fractions are reduced stoichiometrically to normalized elemental mole fractions and compared against `SciGlass v2.0` [4] across both `Gcomp` (including `wt%` to `mol%` conversion) and `AtMol` tables, rejecting exact matches ($< 10^{-5}\text{ percentage points}$) and near-neighbor matches ($\max_k |\Delta p_k| \le 0.05\text{ percentage points}$).

**Organic photophysics.** Systematic chemical names and solvent labels are resolved via OPSIN and RDKit and verified against manuscript structure diagrams. Both `chromophore_smiles` and `solvent_smiles` must parse as valid RDKit molecules without wildcard atoms or atom-map numbers and match canonical isomeric SMILES; `solvent_smiles` must be a single connected molecular fragment. Material identity is keyed on the chromophore alone via its canonical SMILES, full 27-character `InChIKey`, 14-character `InChIKey` connectivity block, and, for salts containing a single carbon-bearing parent ion of at least six heavy atoms, the counterion-stripped parent connectivity block. Screening against `Deep4Chem v2` and `v3` [3] is performed across all solvents, so a known pre-cutoff chromophore measured in a new solvent is excluded.

**Homopolymers.** Polymer inputs require a single connected RDKit fragment containing two unmapped, non-isotopic, degree-1 wildcard attachment points (`[*]`) bonded to heavy atoms, canonicalized under periodic repeat-unit symmetry. Exact and stereo-agnostic repeat-unit matches, as well as counterion-stripped polyelectrolyte backbones (`[Na+]`, `[K+]`, `[Cl-]`), are excluded against `PolyMetriX`, `OpenPoly`, `PolyBench26`, `MMPolymer`, `PerioGT`, `PolyGraphMT`, `SimPoly`, `nd2023`, and historical `r10`/`r26` splits.

### Pre-prediction endpoint coverage criteria

Let study $j \in \{1, \dots, D\}$ contribute $n_j$ deduplicated observations to a given task, with total observations $N = \sum_{j=1}^D n_j$ and effective source count $\text{EffDOI} = N^2 / \sum_{j=1}^D n_j^2$. After completing sample-level verification and before generating any `v2.1.0` model predictions, we applied four joint inclusion criteria evaluated in exact integer arithmetic: $N \ge 30$, $D \ge 7$, $N^2 \ge 5 \sum_{j=1}^D n_j^2$ ($\text{EffDOI} \ge 5$), and $2 \max_j n_j < N$ (largest single-DOI share $< 50\%$). Nine tasks across three material systems met all four criteria (achieving $\text{EffDOI}$ between $7.49$ and $26.25$ and largest single-DOI shares below $20\%$) and form the default leaderboard. Four tasks with $N > 0$ (`P_Tg`, `P_Tm`, `G_Young`, and `G_HV`) had $\text{EffDOI} \le 1.88$ and single-article shares between $70.0\%$ and $100.0\%$; these 50 records are preserved in the archive layer outside default rankings. Three tasks (`P_Density_exp`, `P_nD_exp`, and `G_nD_exp`) had $N = 0$.

---

## Data Records

An individual record in `v2.1.0` represents a primary experimental measurement of one target property on a distinct specimen reported in a post-cutoff source article, paired with its standardized static material input. The full release comprises 847 verified records (299 distinct materials, 419 static input combinations, 128 source DOIs): 797 records in the default nine-property leaderboard (268 materials, 386 static inputs, 122 DOIs) and 50 records in the four-property archive (33 materials, 35 static inputs, 8 DOIs; two articles contribute to both layers). Six DFT crystal observations retained from `v1.0.0` (two PBE band gaps, two Hill bulk moduli, and two Hill shear moduli) are stored separately outside the experimental collection.

To prevent information leakage during inference, each record is split across three physically separate JSON Lines files linked by an `HMAC-SHA256` identifier (`OOD21-<32-hex>`), accompanied by a project-wide material exclusion file and two public provenance CSV tables (Table 4).

**Table 4 | Structure of `v2.1.0` data records and accompanying provenance registries.**

| File / registry | Access tier | Granularity & fields |
| --- | --- | --- |
| `QUERIES.jsonl` & `anonymous_inputs/<task>.jsonl` (plus `underpowered_archive/` counterparts) | Model-facing input | One JSON object per measurement (`797` core; `50` archived) containing strictly four fields: `query_id` (`OOD21-<32-hex>`), `target` (task ID), `unit` (canonical unit string), and `input` (system-specific static input object; Table 3). Contains zero DOIs, specimen names, or processing notes. |
| `evaluation_only/TRUTH.jsonl` & `EXCLUDED_UNDERPOWERED_TRUTH.jsonl` | Scoring package (embargoed during blind evaluation) | One JSON object per measurement aligned 1:1 with `query_id`: `value` (normalized numeric target), `reported_value`, `reported_unit`, `doi`, `first_public_date`, `material_first_public`, `answer_first_public`, `public_source`, and `locator` (exact table, page, or figure label reference). |
| `evaluation_only/BLIND_AUDIT_INDEX.jsonl` & `blind_audit_only/` (`800` files) | Post-scoring attribution only | Links each `query_id` to SHA-256-verified physical audit files storing non-input experimental context under four schema keys: `processing_and_protocol_notes`, `characterization_evidence`, `author_mechanism_attribution`, and `protocol_or_data_anomaly_flags`. |
| `TRAINING_EXCLUSION_KEYS.v2.1.0.jsonl` | Training / retrieval filter | `299` material-group records covering all `847` retained measurements, listing canonical identities (`inchikey`, `inchi_connectivity`, `alloy_atomic_fraction`, `glass_element_molar`, `repeat_psmiles`) and verified aliases to exclude from training or ICL retrieval pools. |
| [`data/journal_disposition_1102.csv`](../data/journal_disposition_1102.csv) | Public in repository | `1,102` DOAJ journals keyed by `ISSN-L` / OpenAlex source ID, reporting Stream 2 discovery counts, temporal-gate counts, full-text verification rates, and journal eligibility decisions (`826` base + `99` extension). |
| [`data/pinned_training_and_reference_assets_55.csv`](../data/pinned_training_and_reference_assets_55.csv) | Public in repository | `55` pinned pre-cutoff training, validation, and cross-material reference files (`52` alloy/polymer benchmark files plus `SciGlass v2.0` and `Deep4Chem v2/v3`) with upstream collection names and SHA-256 checksums. |

An illustrative model-facing query record (shown here using a pre-cutoff textbook chromophore-solvent pair, benzene in cyclohexane, to illustrate the exact JSON schema without exposing held-out `v2.1.0` test structures) has the form:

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

### Screening attrition and zero-overlap verification

Programmatic verification (`build_release_v2_1.py --verify`) confirmed 1:1 alignment across all 847 query, truth, and blind-index entries, zero duplicate measurement occurrences, finite target values within physical bounds ($\Phi_{\text{QY}} \in [0, 1]$, fracture elongation $\ge 0$, all wavelengths, strengths, hardnesses, densities, moduli, and Kelvin temperatures $> 0$), and byte-identical preservation of historical `v1.0.0` and `v2.0.0` (37 registered files). Across all 847 retained records, exact-match and near-neighbor overlap scans against all 55 pinned training and reference datasets returned zero exact overlaps and zero near-neighbor overlaps.

Upstream sample-level audit ledgers also explain why three tasks yielded zero eligible records and four tasks fell below the diversity thresholds. For polymer experimental density (`P_Density_exp`), 2,005 candidate decisions yielded zero eligible records because post-cutoff open-access studies predominantly measured filled composites, recycled blends, porous foams, or carbonized precursors (1,718 excluded by linear homopolymer definition, 137 by simulated or non-bulk density definitions, 136 lacking printed values, and 14 by date, pairing, temperature, or training overlap). For polymer and glass sodium D-line refractive indices (`P_nD_exp`, 187 decisions; `G_nD_exp`, 16 deduplicated candidates), exclusions were driven by copolymer or network chemistry (94 in `P_nD_exp`), measurements at non-D-line laser wavelengths ($515$ or $1030\text{ nm}$), optical-bandgap refractive index conversions, nonlinear $n_2$ reporting, or unverified pre-cutoff precursor tables. For polymer $T_g$ (24 records across 4 DOIs, 17 from one study), 2,770 of 3,330 deep-mine decisions were excluded due to copolymer, blend, or crosslinked network architectures; even if all 18 pending manual-review candidates passed across seven distinct new articles, the theoretical upper bound on $\text{EffDOI}$ would reach $4.983$, remaining below the pre-specified threshold of $5$.

### Schema isolation and blind-field injection checks

To verify that non-input experimental prose (such as alloy aging schedules, tensile strain rates, polymer $M_n$, or authors' mechanistic explanations) cannot leak into model prompts, `build_release_v2_1.py --verify` checks that `QUERIES.jsonl` and `TRUTH.jsonl` reside on distinct filesystem inodes, scans all serialized queries against regular expressions for DOI strings, verifies every `blind_audit_only/` file via `O_NOFOLLOW` descriptor checks against 800 recorded SHA-256 digests (0 missing files), and executes 6,776 automated schema-injection probes (attempting to insert each of the four blind-audit keys at both the top level and inside `input` across all 847 queries). All 6,776 probes were rejected.

### Within-chromophore solvent variation and repeated-composition error bounds

Preserving distinct experimental states under standardized static inputs enables two internal consistency and identifiability checks within the 797-record default leaderboard (Table 5). First, in organic photophysics, solvent identity is an explicit input variable (`solvent_smiles`); grouping records by `(DOI, chromophore InChIKey, target)` identifies 31 multi-solvent chromophore groups (133 records forming 303 within-article solvent pairs) for emission wavelength, 18 groups (79 records, 190 pairs) for absorption wavelength, and 15 groups (64 records, 122 pairs) for quantum yield. Second, in metallic alloys, thermomechanical processing history is intentionally omitted from static composition inputs to match standard composition-only baselines (`Roost`, `CrabNet`); grouping records by `(target, alloy_atomic_fraction)` across distinct processing states within or across post-cutoff articles yields exact finite-sample lower bounds on RMSE (attained by predicting each composition's group mean) and MAE (attained by predicting each composition's group median) for any deterministic static-composition model.

**Table 5 | Paired multi-solvent organic groups and repeated-composition alloy static-input error bounds in the default leaderboard.**

| Subset & task | Multi-state groups | Records in multi-state groups (of total $N$) | Distinct within-study pairs / states | Empirical static-input minimum RMSE | Empirical static-input minimum MAE |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Organic cross-solvent groups** | | | | | |
| `O_Lambda_em` (`nm`) | 31 | 133 / 170 | 303 solvent pairs (36 single-solvent groups) | Not applicable (solvent in input) | Not applicable |
| `O_Lambda_abs` (`nm`) | 18 | 79 / 115 | 190 solvent pairs (36 single-solvent groups) | Not applicable (solvent in input) | Not applicable |
| `O_PLQY` (`1`) | 15 | 64 / 96 | 122 solvent pairs (31 single-solvent groups) | Not applicable (solvent in input) | Not applicable |
| **Alloy repeated static compositions** | | | | | |
| `A_HV` (`HV`) | 21 | 91 / 146 | Unrecorded processing / heat-treatment states | 37.660 HV | 13.312 HV |
| `A_YS` (`MPa`) | 12 | 34 / 72 | Unrecorded processing / heat-treatment states | 119.852 MPa | 51.374 MPa |
| `A_UTS` (`MPa`) | 12 | 34 / 67 | Unrecorded processing / heat-treatment states | 81.633 MPa | 39.901 MPa |
| `A_Elongation` (`%`) | 6 | 20 / 41 | Unrecorded processing / heat-treatment states | 6.843 % | 3.121 % |

---

## Usage Notes

All evaluated language models (zero-shot, retrieval ICL, full-context ICL, and shuffled-label controls) and domain-specialized baselines (`Joung` solute-solvent MPNN, `SubOptGraph`, `Greenman` dual-graph D-MPNN, `Roost`, `CrabNet`, `GlassNet`, `Ravinder` oxide DNN, $k$-nearest neighbors, and descriptor tree ensembles) must consume identical per-task `QUERIES.jsonl` shards and exclude all 299 material groups in `TRAINING_EXCLUSION_KEYS.v2.1.0.jsonl` from training, validation, and retrieval banks. Because organic chromophores are grouped by chromophore connectivity across all solvents, multi-solvent records of a test chromophore never split across training and evaluation sets. For tasks where multiple observations originate from the same publication (in particular `G_Tg` with $D = 8$ DOIs and `A_HV` where one study contributes 28 of 146 measurements), paired model comparisons should report DOI-clustered confidence intervals and leave-one-DOI-out sensitivity checks alongside overall RMSE and MAE.

---

## Data and Code Availability

The journal eligibility registry ([`data/journal_disposition_1102.csv`](../data/journal_disposition_1102.csv)), the pinned reference dataset inventory ([`data/pinned_training_and_reference_assets_55.csv`](../data/pinned_training_and_reference_assets_55.csv)), and the task-level coverage summaries ([`results/ood-v2-benchmark.md`](ood-v2-benchmark.md)) are available in this repository. While blind multi-family model evaluations on `v2.1.0` are underway, sample-level DOIs, molecular structures, compositions, and measured labels are withheld from public web indexing to prevent live search leakage and future corpus contamination. To guarantee verifiable immutability upon full release of the evaluation bundle, the SHA-256 digests of the registered `v2.1.0` files (locked 11 December 2026) and the sealed `v2.0.0` anchor are recorded in Table 6.

**Table 6 | Cryptographic SHA-256 pre-commitment digests of the sealed `v2.1.0` benchmark bundle.**

| Registered artifact | Scope | SHA-256 digest (`2026-12-11`) |
| --- | --- | --- |
| `MANIFEST.json` | Complete `v2.1.0` release file manifest | `6786c10f192c156d5c5bb20c356a376a5b28aea35853d2722a50da499aa790cb` |
| `ENDPOINT_GOVERNANCE.json` | Pre-prediction thresholds & pre/post-patch member hashes (`842` $\to$ `847`) | `f1baa0af6a03d41716f73caea36f7ca758bb9570b0fb1d2d67b6771d95fb0032` |
| `QUERIES.jsonl` | Default leaderboard anonymous static inputs (`797` records, `9` tasks) | `02da6ce0da5c720d8aa23bf96f2e56f887d811b6fc2772c4d5ada11e39753c3d` |
| `TRUTH.jsonl` | Default leaderboard ground-truth values & source locators (`797` records) | `b8b37dd0ec399e65cb84ee79e3fb77a3011a2436647b8c218bcbcb91d77a06ff` |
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
