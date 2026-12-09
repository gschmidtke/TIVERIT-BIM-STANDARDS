# External learning candidate — buildingSMART IDS, bSDD and standards consumption

**Status:** SOURCE INTAKE / CURATOR CANDIDATE — no canonical or normative changes  
**Date:** 2026-12-08  
**Source:** Owner-provided Grok discussion, independently checked against selected official buildingSMART and current TIVERIT BIM Standards sources.  
**Evaluated against:** `gschmidtke/TIVERIT-BIM-STANDARDS/main@7628d282fb30e780051adafe936539832a7ae000`.  
**Existing mission interaction:** This is external learning and **not one of the 323 Confluence source pages**. Assess through the existing candidate/curation and future-work gate, not by increasing the frozen Confluence denominator or opening a duplicate migration mission. PR #53 is the pending migration execution roadmap; PR #46 is an existing candidate-intake architecture proposal.

## Reality and authority checks

- Grok's comparative claim that TIVERIT is "ahead of many organizations" is unmeasured and should not be promoted as a market claim.
- buildingSMART IDS **1.0** was approved 2024-06-01. buildingSMART's October 2026 user survey indicates IDS 1.0 adoption value but meaningful demand for improved interoperability and consistency, and proposals for IDS 1.1/software certification. Do not claim IDS 1.1 is an already-adopted official standard without checking its release state.
- IDS uses **applicability + requirements** for selected information checks on IFC data; its expressiveness does not cover arbitrary geometry, complex process/contractual acceptance or native Revit authority.
- bSDD provides versioned, URI-identifiable dictionaries/classes/properties accessible through documented interfaces. It does **not** automatically make an external dictionary applicable to a TIVERIT project or grant reuse rights beyond stated terms.
- TIVERIT canonical repo state during migration is `migration_candidate`; Confluence retains source authority until a **separate authorized cutover**. No one may imply repository JSON is presently the final governing source absent that decision.
- Source URLs: https://www.buildingsmart.org/standards/bsi-standards/information-delivery-specification-ids/ ; https://github.com/buildingSMART/IDS/blob/development/Documentation/UserManual/README.md ; https://technical.buildingsmart.org/services/bsdd/data-structure/ ; https://technical.buildingsmart.org/services/bsdd/using-the-bsdd-api/ ; https://www.buildingsmart.org/ids-survey-results-2026/ .

## Existing capability crosscheck (avoid duplication)

| Grok item | Observed current-main object | Candidate next action / do not do |
| --- | --- | --- |
| IDS projectable rules | `bridges/ids/TIVERIT-BRIDGE-IDS-S8-PARAM-004-001.json` exists; status `migration_candidate`, `generation_state=mapping_only`, `expressiveness=partial` and explicitly requires authorized IFC Pset/property mapping before generating IDS. | **Pilot validation**, not inventing IDS bridge. Identify one authorized, fully specified IFC property mapping; prove XML against IDS 1.0 XSD on synthetic IFC before producing real-client profile. Owner/project authority for applicability. |
| Shared vocabulary | `registries/classification/TIVERIT-S8-CLASSIFICATION-SYSTEM-FIELDS-001.json`, `registries/semantic-domains/TIVERIT-S8-SEMANTIC-DOMAINS-001.json`, governed S8 parameter/role registries and controlled IDs. | Candidate external reference resolution contract: store stable TIVERIT IDs + optional external URI, version, source, lifecycle and project applicability; do not mirror bSDD corpus or assert all registry entries are resolvable. |
| Author once/project many | `render/README.md`, `scripts/render_standards.py`; governed JSON→Markdown pilot already documented. | Run deterministic reproduction/diff checks on relevant selected standards before public generated-view guarantees; no second hand-edited normative text. HTML/PDF not implied implemented. |
| Thin project packs | `guides/bep/BEP-ASSEMBLY-MAP.md`, `guides/bep/BEP-INTERVIEW-PROTOCOL.md`, `templates/project/` exist. | Test one *read-only* minimal BEP or project QA starter for clarity, required source inputs, time-to-first-verified-result; productized pack optional only if observed user friction. |
| Human/testable boundary | `conformance/README.md`, ATS/ETS/FIX architecture and `conformance/coverage/TIVERIT-CONFORMANCE-COVERAGE-001.json`. Coverage report currently records 34 ATS, 8 ETS, 1 ETS in `verified` implementation state; report is an existing generated observation, not runtime evidence in this review. | Pilot actual callable test/evidence; categorize `automated`, `human`, `indeterminate/source-blocked`, `not-applicable` with distinctions from normative status. Re-run coverage generator for current report, do not turn missing ETS into compliance failure. |
| Feedback/versioned projections | `CURATION.md`, `GOVERNANCE.md`, `constitution/architecture/RELEASE-VERSION-GOVERNANCE.md`; preexisting PR #46 candidate intake. | Add one documented real-world anonymized implementation feedback loop if available and authorized; version projections with parent normative snapshot references. No new intake architecture while #46 open. |
| Dual readability | Current normative JSON objects have purposes and structured requirements; renderer generates readable Markdown. | Human comprehension/retrieval smoke test with one BEP and one S8 usage scenario; check trace to source requirement and reason. |

## Ranked bounded experiments (advisory to PM, separate from migration completion)

1. **P0 practical executable result:** choose one **approved sample source** with IFC mapping for a clear S8 requirement; map `REQ`→ATS→IDS bridge→XSD-valid XML→checker/evidence. Use only synthetic/deidentified IFC unless client rights established. Define pass/fail/indeterminate; compare checker output with actual governed intent. Stop if no approved IFC property mapping or test tool.
2. **P1 bSDD interoperability spike:** for one chosen classification/property with externally governed source and license, resolve a versioned URI via published interface, record source/edition, compare with TIVERIT stable ID and check update/deprecation behavior. No corpus copy and no implicit external default.
3. **P1 one thin starter pack:** use already present BEP guidance to deliver one 10-minute *read-only* walkthrough with all dependencies/deferred facts shown. Record actual time and user friction; no claim of usable full BEP generator without runtime proof.
4. **P2 visibility:** re-run and verify coverage report plus renderer with existing scripts; expose the difference between ATS specified, ETS described and actual callable verified test. Keep output states explicit and cross-check source hash.

## Success and stop gates

**Measure:** one honest end-to-end IFC rule check and evidence path, one URI resolver update/deprecation behavior demonstration, one observed project-consumption exercise, and validator/readback evidence. No invented time/cost savings, certification or customer adoption.  
**Stop/defer:** missing authorized source mapping, protected data, no executable checker/evidence, no user need or duplicate work covered by existing PR.  
**Reserved decisions:** new normative values, external standard adoption/edition, client/project policy, product engineering, public commercial claims and release remain under authorized owners. Same seat cannot self-perform independent review.

## Migration future-work link

This intake must pass the pending `migration/G2-TO-CUTOVER-EXECUTION-BASELINE-2026-12-08.md` proposed check: fresh main → source lineage → object/PR reuse → authority/privacy → relevant S8/BEP/interop references → validation/review → accepted disposition. As an **external new source**, do not label any of the 323 Confluence pages migrated/unmigrated because of this intake. Cross-reference `REQ-S8-004`, `TIVERIT-BRIDGE-IDS-S8-PARAM-004-001`, S8 registry objects and ATS/ETS. If approved, PM can authorize bounded independent-review spike after migration priority comparison.
