# Confluence BST → TIVERIT BIM Standards — end-to-end migration completion roadmap
Date: 2026-12-07
Status: PROPOSED EXECUTION ROADMAP — curator-authored, not a normative standard or Owner approval of cutover
Owner outcome: retain all applicable meaning from the authorized BST Confluence corpus in coherent, machine-readable, source-traceable GitHub structures; prove page/object reconciliation and validation; obtain distinct authorized acceptance of migration and formal source-authority cutover.
Execution owners: STANDARDS CURATOR (A2, source and normalization), PM (priorities, cross-seat coordination, gates), OBSERVER independent review, domain owners where applicable, Owner (policy/authority/cutover/release decisions).
Evaluated against: gschmidtke/TIVERIT-BIM-STANDARDS/main@7628d282fb30e780051adafe936539832a7ae000; BPL/main@73f9428486eddfc8c1ade49d24530b9a47131e9b (at planning start).
Confluence evidence: BST CQL `space = "BST" AND type = page`, totalSize **306 pages**, queried 2026-12-07. This denominator is a discovery snapshot, not a frozen source population or number of normative requirements. Draft, duplicate, retired, attachment, database, folder, and permission-visibility questions are explicitly reserved.
Existing authoritative tracking home: `migration/MIGRATION-RECONCILIATION-REGISTER-001.json`; keep current domain decisions, existing inventories/reviews and source IDs. Do NOT build an unrelated parallel authoritative register.
Source of authority: Confluence remains authoritative until separately governed, Owner-approved cutover. GitHub `migration_candidate` is NOT a deployed client policy. Publication/tag and cutover are distinct.
Scope exclusions: no unrestricted copying of protected ISO text, employer/client private data, or attachments to a public repository; no client project approval, ISO certification, ZEN release or forced merge.

## Success contract and reporting metrics
**End state:** All in-scope *unique source meanings* have a reviewed target mapping or defensible explicit non-migration disposition. Every inventoried Confluence page is accounted for, semantic changes are evidenced, machine-readable objects validate, and the proper authority accepts release/cutover separately. The process must be repeatable against source changes.
**Coverage denominator:** freeze a dated export of all source **page IDs** accessible in BST with title, URL, status, current revision/time, parent/space, restrictions/attachments markers and source hash when lawful; discover pages via cursor pagination and reconcile against count 306. Record page moves, duplicate pages, deletions and revisions without silently changing the baseline. Confluence attachments/raw templates and externally linked sources form a **separate dependency inventory**, not artificially counted as migrated pages.
**Page disposition coverage:** `(pages with reviewable evidence-backed final disposition) / (frozen in-scope pages)`; unfinished/unknown are not complete. An excluded page still requires reason and review.
**Meaning coverage:** source requirements/workflows/instructions/registries/decisions individually mapped to GitHub object IDs/clauses, source-only, duplicate, retained-in-Confluence or explicitly excluded with rationale; use unique source meaning/requirement unit as denominator, not word count.
**Governance readiness:** `migration_candidate` vs accepted/released status tracked separately; never report 100% adopted because 100% pages classified.
**Validation:** JSON/schema/ref/test status, rendered/readable review, traceability and qualified independent review per batch; report pass/fail/indeterminate counts and explicit exceptions.
**Counts today:** BST query = 306. The current domain register has 4 migrated, 4 partially migrated, 1 unresolved entries, which are domain-level statuses, **not percentages of 306 pages**. Existing Revit Appendix E review indicates 13/13 topic structures represented but residual value gaps remain. Current inventory contains 67 distinct Confluence IDs across 16 JSON source inventory files as an earlier sampled counting pass; these are **not** the complete source population or guaranteed migrated IDs. Recompute automatically before publishing metrics.

## Gate-by-gate implementation plan (sequence, owners, acceptance, estimates)
Estimates are **working effort ranges**, not elapsed calendar promises, contingent on source API, review capacity and approvals. PM sets actual schedule after capacity check. Parallelize only nonconflicting, independent reviewable batches.

### G0 — Baseline, access and scope freeze (1–2 working days; Curator / PM)
- Verify actual live Confluence read/list/search pagination, scope of BST and permission limitations; inspect repository HEAD, pending PRs, archive, migration reviews, current source inventories, status and source-use rights.
- Inventory all 9 open Standards PRs seen at 2026-12-07 (including #40 sheet-numbering, #36 ISO, #43–46 older Revit migration); deduplicate against main, do not equate open PRs with missing content. Identify owned/reviewed/blocked/stale PR state.
- Decide what constitutes a page and source-only asset; prevent upload of restricted texts/templates.
- **Pass:** pinned baseline, documented access and excluded/non-page scope, exact source-page export method, no unsupported completeness claims. **Block:** incomplete permissions or unresolvable baseline -> explicit UNVERIFIED; no blanket completion.
- **Output:** baseline summary attached to existing reconciliation register, links to source export evidence, open PR triage.

### G1 — Full 306-page inventory and current-main crosswalk (3–7 working days; Curator)
- Paginate all BST current page IDs, parent/URL/title/revision/status. Evaluate archived/trash/restricted pages separately as potentially excluded from the 306-query denominator. Include S1–S9, layers L1–L7, BEP, CDE, templates and workflows.
- Extract from current GitHub tree: provenance source-page IDs, legacy IDs, cross-reference and migration inventories, supersession, existing conformance coverage and decisions.
- For each page set `page_id`, `source_rev`, `source_access_status`, `domain`, `destination_ids[]`, `disposition`, `evidence_refs[]`, `curator_reviewer`, `review_state`, `reason`, `unresolved_dependency`. Reuse `allowed_dispositions` in the existing reconciliation register; any additional state is a review field, not silent new canonical semantics.
- Avoid public raw page dumps; store minimal source pointers/metadata and sanitized extracted meaning.
- **Pass:** all 306 pages accounted for in frozen inventory, page IDs unique, no unknown/unlisted page, repeat query detects drift; source access failures explicitly visible. **Not yet migration done.**
- **Output:** machine-readable per-page crosswalk/index in `migration/inventory/` with a reproducible coverage summary; existing register links it.

### G2 — Semantic reconciliation and gap triage (5–12 working days; Curator plus domain reviewers)
- Compare each source page's **unique meaning** with the correct current-main object and successors, keeping object class/authority (standard/workflow/instruction/registry/configuration/conformance) distinct.
- Classify migrated, partially_migrated, merged_into_other_object, superseded, source_evidence_only, intentionally_not_promoted, migration_missing, unresolved_source. Record why, source revision and current target commit/ID; preserve unapproved examples and TODO as explicitly unresolved.
- Prioritize material dependency chains: (a) S8 shared-parameter GUID/label/binding evidence (10 unresolved rows), (b) S7 sheets/titleblocks and approved template source (Nov24 verified extra Confluence pages), (c) BEP intake engine, source authority and maturation states, (d) S9 Inventor, (e) ACC/BIM360, (f) cross-domain edition and provenance. Reconfirm claimed 'migrated' domain completions using actual page crosswalk, not old domain-level summary alone.
- **Pass:** every in-scope source meaning has evidence-backed target/disposition; every absent value has named upstream source/decision owner; no inferred ISO/clause or client authority.
- **Output:** deduplicated bounded batch backlog with evidence, no duplicate missions/PRs.

### G3 — Curation batches and non-normative remediation (variable, suggested 2–6 weeks; Curator, independent reviewer)
- Batch by object owner and dependency, smallest coherent PR first; resolve existing PRs before duplicating; retain source provenance and migration status, stable IDs and migration notes.
- Use `CURATION.md` Freshness Gate: update current HEAD/renamed/legacy/superseded matches before declaring gaps. Create/repair structures, references, machine-readable fields and tests within A2. Any new normative meaning, authority precedence, source conflict or cutover question -> separate Owner/authorized decision; do not self-approve.
- For S7/S8 sheets use source-approved schema/template evidence (BIP vs GUID, binding, instance/type, fields). Draft syntax examples remain noncanonical until authorized. For BEP use current roles/required-data applicability, provenance, testable state and authorized acceptance; never claim standards completeness because an interface works.
- **Pass per batch:** evidence-linked diff, independent review when consequential, no duplicate IDs/authority elevation, result reconciled into existing register. **Output:** PRs with precise mapped source/page/target IDs, decisions and unresolved list.

### G4 — Structural, semantic and human validation (per batch, then 3–7 working days final pass; Curator / independent OBSERVER)
- Run repo-supported schema/reference validators and conformance checks, check duplicate IDs/invalid refs, source fidelity, readable rendering and restricted information leakage. Define reproducible run command, environment, SHA and outputs in each PR/return; do not claim tests on present evidence.
- Independently sample and review both source→target and target→source: high-risk S1 authority, S2 requirements, S6 link/coordinates, S7 delivery and S8 parameter semantics; include an independent qualified reviewer not same occupant.
- Re-run inventory against current Confluence and current main; classify changes since baseline; verify no regressions from outstanding PR merges. Set pass criteria: 100% page dispositions, 100% applicable unique meaning mapped/explicitly excluded, zero silent critical gaps, zero unexplained conflicting authority, zero broken required references, zero unreviewed restricted-content leaks. Acceptance of a gap as excluded/deferred requires named decision, not self-waiver.
- **Pass:** validation evidence attached and independent review recorded. Failing tests/blocking source disagreements do not get statistical clearance.
- **Output:** migration evidence pack and residual exception register (linked to existing record).

### G5 — Cutover decision preparation, separate approval and controlled release (1–3 working days after G4; Owner/authorized authority)
- Confirm what exact source authority is transferred and what remains project/client/Confluence source or retained evidence. Show side-by-side before/after effective rules, namespace changes, unresolved exceptions, rollback, communication and maintenance ownership.
- Obtain **explicit** Owner cutover approval and repository release authorization as separately recorded decisions; merging a PR, tagging a release or reaching 100% page coverage is insufficient.
- **Pass:** independent review evidence + written authority decision for defined scope, controlled immutable release/record, successful deployment/readback where applicable. If Owner declines, retain Confluence authority and report migration technically ready but cutover not authorized.
- **Output:** signed-off decision reference, release evidence, authoritative source declaration; no unilateral change to `GOVERNANCE.md`.

### G6 — Post-cutover verification and sustainable change flow (1–2 weeks observational window; Curator / PM)
- Verify real consumers can retrieve selected standards by ID, source, effective edition and intended use, and that the defined change intake/escalation works. Pilot representative BIM question/BEP/parameter and S7 sheet example without live-client model writes.
- Compare post-cutover Confluence changes with baseline and route all new content through ordinary governance; define archival or retained source-read path and change ownership.
- **Pass:** retrieval + round-trip traceability tests, a change controlled end-to-end, no silent authority drift or missing consumers. Record operational handoff and close migration parent only with evidence.
- **Output:** verified closure/acceptance report and residual *ordinary maintenance* backlog distinguished from unmigrated source.

## Proposed precedence and decision gates
- The Owner/authorized person owns: exact project/client authority choices, contentious source meaning, new policy, formal GitHub authority cutover, protected merges and release. PM owns sequencing, reviewer routing and scheduling. Curator may investigate/classify, maintain migration indexes and prepare PRs within A2. OBSERVER reviews consequential work independently; other curators own operational implementation. No other seat awakened by repository mail.
- Confluence BST may reflect historical TAIT/Thinkwell drafts; do not silently treat every page as a current TIVERIT business rule. Distinguish draft source provenance, approved TIVERIT policy and project/client precedence.
- Security/IP: private Confluence and client/project content stays within authorized surfaces; GitHub public metadata must be sanitized. No bulk uploading original pages, raw shared-parameter files, licensed ISO text or templates to public Standards.
- No fabricated completeness percentage or date. Work estimates exclude review waiting time, legal licensing and unavailable assets.

## PM-facing milestones / cadence
M0 = baseline and fixed denominator; M1 = 306/306 inventoried (not migrated); M2 = source meanings reconciled with target statuses; M3 = migration batches reviewed and integrated; M4 = final QA + independent review PASS; M5 = Owner-approved cutover/release; M6 = post-cutover operational acceptance and closure.
Update register after each material batch, plus a weekly PM status (not a scheduled automation): frozen denominator, discovered source drift, pages classified, semantic obligations verified, migrated/candidate/blocked, PRs, critical gaps, validators, Owner decisions and next 7-day objective. PM may compare equal progress windows; do not mix domain-level 'migrated' with page-level metrics.
**Early expected finding:** 4 migrated + 4 partial + 1 unresolved domain statuses are not 44% done; a page-source crosswalk is needed before credible percent complete.

## Amendment — cross-space discovery gate (2026-12-07; Owner scope insight)
**Status:** discovery-only scope extension to the proposed roadmap, not a new source-of-truth ruling or authorization to migrate everything. The 306-page BST baseline remains intact. Supplemental space discovery occurs **before G1 freezes its final source population**, and the added pages are shown as a separate denominator; do not silently turn 306 into 323 or double-count BST-derived BSA copies.

**Live evidence:** Atlassian site `tiveritllc.atlassian.net` CQL `type = space` returned BST (BIM STANDARDS TRANSFER), BSA (BIM Standards Automation), ZEN; `type = page AND space != "BST"` returned **17 pages total**, including **13 BSA and 4 ZEN** (including overview/template pages as searchable). Count is accessible indexed pages, not proof of whole-tenant or archived/restricted coverage. Other site and spaces not found by this search are NOT proven nonexistent.

**G0-A — Supplemental-space triage (insert immediately after G0; 0.5–2 workdays initial, plus evidence-dependent follow-up):**
1. Enumerate every visible Confluence space and current page IDs (same reproducible cursor/count method as BST); capture source space, title, content revision, owner/status, parent links, restrictions, attachments/linked repositories and URL. Include archived/restricted or inaccessible possibilities as explicit unknowns.
2. Prioritize **BSA**, not as automatic authority but as potential source of uniquely useful company-agnostic platform concepts and BEP implementation evidence. **ZEN** is mostly overview/template material on preliminary inspection; keep in cross-space register as low-priority, route product-only material to BAUMEISTER instead of absorbing it into Standards.
3. For each non-BST source, check whether it is a **derivative of BST**, a successor proposal, a live authoritative standard, a product design artifact, historical draft, or a unique source. Record original BST page IDs and traceable relationships. Source copied into BSA does not create a second independent origin or automatic precedence. The existing Standards `GOVERNANCE.md` remains authoritative for migration policy: Confluence source authority through formal cutover. Older BSA page proposals claiming BSA as sole source do **not** override current adopted repository governance.
4. Classify relevant novel meanings into existing S1–S9, BEP, schemas, instructions, migrations and conformance. Use `migration/MIGRATION-RECONCILIATION-REGISTER-001.json` and its linked inventory rather than a parallel authoritative register. Add a **space_key** and **origin/source_relation** to the page-level crosswalk in G1. Only add new unique source items to semantic reconciliation G2 when relevant and lawful to carry.
5. Cross-check BSA's own audit **page 39583745** (BEP kernel/module coverage, pipeline, retrieval index, ISO-edition tagging, provenance, W0–W8) against **current** GitHub objects before treating any historical BSA defect as a current gap. BSA's onboarding page **14843905** describes specific behavior including `module_last_wins`; investigate conflicts with governed provenance, respondent authority and explicit conflict resolution. Do not inherit this as a production rule.
6. Preserve distinct consent and IP boundaries for source content, especially historical former-employer references, ISO texts and product-specific implementation. Publish sanitized source pointers and candidate reasoning only.

**Already-read candidate BSA evidence (actual live page bodies):**
- `39583745` — BSA Space Audit Findings: useful *historical* gap hypotheses on BEP domain modules, retrieval indexing, provenance and ISO editions; verify freshness.
- `14843905` — Getting Started/Interview → Standards → BEP: candidate intake/conditional security, save-resume, cross-module conflict semantics; requires source and current object check.
- `14549001` — Core Assets: company profile, role template kit, standards templates, data paths, ISO trace concept. High-value design candidates; no independent verification of live engine.
- `13631512` — BST→BSA Migration Inventory (preview): existing **alternative reconciliation ledger**; source lineage evidence, not new migration authority. Avoid duplicate counts.
- `13565963` — BST→BSA Provenance Links: prior copy/neutralization records, use as secondary chain to original BST sources.
- `13631502` — Governance & Versioning: proposed BSA release process, with placeholders and apparent authority divergence from Standards `GOVERNANCE.md`; route actual conflict to Owner rather than silently adopting.
- `14680065` and `14548993` — vision and proposed neutralized productization, not proof of deployed multi-tenant capabilities or ISO certification.
- `14516227` — Quick-start claims under-60-minute onboarding; do not repeat as validated performance.
- ZEN overview `11960564` contained placeholder headings only; other ZEN pages are generic meeting/project/decision templates based on title search; no current reason to treat them as normative BIM Standards.

**G0-A pass:** all accessible spaces identified and pages accounted for by space; source duplication/derivation visible; candidates prioritized; legacy authority claims and source access uncertainties flagged. Missing permissions or archived pages remain separately unresolved, not silently omitted. **G1/G2 adjustment:** preserve BST 306-page denominator and use an *additional* non-BST denominator (currently indexed 17) and a separate **distinct source-meaning** count. Gate G4 samples BSA-derived candidates and provenance crosswalk in independent review; G5 explicitly resolves any true source-authority conflict before cutover.
