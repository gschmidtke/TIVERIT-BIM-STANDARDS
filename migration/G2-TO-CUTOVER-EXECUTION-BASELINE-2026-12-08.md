# Confluence migration — execution baseline and future-work control

**Status:** candidate operational plan, on Standards PR #53; **no normative promotion, cutover or authorization to merge**.  
**Established:** 2026-12-08; current main evidence baseline `gschmidtke/TIVERIT-BIM-STANDARDS/main@7628d282fb30e780051adafe936539832a7ae000`.  
**Owner outcome:** capture every applicable unique meaning from the accessible Confluence BST/BSA/ZEN source, retain traceable lineage without copying licensed/confidential material to public GitHub, test the resulting machine-readable Standards, and obtain separately authorized source-of-truth cutover.
**Existing authority and tracking:** `migration/MIGRATION-RECONCILIATION-REGISTER-001.json` remains the **domain disposition authority**; `migration/inventory/Confluence_cross_space_page_checkpoint_20261207.json` is its candidate **page-level execution and evidence crosswalk**, not a competing authoritative migration register. The original full G0–G6 plan is `migration/CONFLUENCE-MIGRATION-COMPLETION-ROADMAP-2026-12-07.md`. Changes are curated on PR #53 and subject to independent review.

## Measured starting position

| Measure | Verified or candidate state |
|---|---:|
| Accessible indexed BST pages | 306 |
| BSA pages | 13 |
| ZEN pages | 4 |
| Total unique page IDs | **323/323** inventoried |
| Referenced by current-main Markdown/JSON (292 files scanned) | **155/323** — ID occurrences, NOT migration progress |
| No page-ID mention on scanned main | **168/323** — NOT confirmed missing |
| Provisional semantic assessment | **21/323** (13 BSA, 8 BST) |
| Awaiting first semantic assessment | **302/323** |
| Independently accepted page dispositions | **0** |
| Final migration completion % | **not defensible yet** |

Candidate work queue: 21 P0 follow-up/review, 67 P1 source/value/authority and BEP/S7/S8, 81 P2 referenced-source review, 150 P2 unreferenced-source discovery, four P2 ZEN scope checks. These are **automated triage labels**, not editorial assessment of all 323 page bodies. Reprioritize as new material evidence arrives; do not silently infer 'missing'.

## Remaining-work plan / completion gates

| Gate | Required work / tangible evidence | Accountable routing | Exit condition |
|---|---|---|---|
| **G1+ (source completeness)** | Current page-ID census already captured; verify source revisions, archival/restriction visibility, attachments, link out to originals, file/parameter truth. Freeze source snapshot and keep post-freeze deltas separately. | Standards Curator; PM obtains access where needed | Every accessible page source revision known or explicitly UNKNOWN; inaccessible/archived dependencies separately enumerated and assigned |
| **G2-A (P0/lineage)** | Validate 21 provisional findings and BSA→BST lineage; resolve BSA template 404s, conflicting page ID in BEP kernel, deprecated authority claims and duplicate source derivatives. | Standards Curator; independent reviewer | Each P0 candidate independently accepted or blocked with named reason; no source concept double counted |
| **G2-B (P1)** | Process 67 auto-prioritized pages: BEP module and source output contracts, S7 sheet/titleblock + project naming authority, S8 first-citizen GUID identities and approved templates, ISO provenance/edition, CDE/ACC, S9. Check existing PRs #36, #40, #43–46 before coding. | Standards Curator; relevant domain owners via PM | Each page has source-revision, meaning, target object/legacy/PR relation and proposed disposition with evidence |
| **G2-C (remaining 235)** | Process 81 referenced-other, 150 unreferenced and 4 ZEN-scope pages. First identify duplicate, historical, source-only or unrelated material; check semantic meaning even when page ID is not cited in GitHub. | Standards Curator | Each page has assessed meaning; no “missing” conclusion derived solely from absent page ID |
| **G3 (bounded remediation)** | Compile actual missing unique meanings into nonduplicative curation PR batches; use existing S1–S9 objects and source metadata. Separate runtime/product gaps from standards-governance gaps; do not invent parameters, client approvals or protected ISO rules. | Curator A2; domain reviewers; Owner for new norm/authority | Approved change decisions and reviewable diffs, traceability links, unresolved register; no silent policy elevation |
| **G4 (machine and independent validation)** | Execute repository-supported validation (document commands, commit, environment, output), cross-object refs, provenance bidirectional sampling, privacy/licensing check, semantic review by genuinely independent reviewer. | Standards Curator prepares; independent reviewer accepts | All relevant validations pass or gated exceptions documented; no unexplained critical gaps |
| **G5 (cutover/release)** | Resolve legacy authority claims, approved source-of-truth boundary, cutover scope, release/vMAJOR.MINOR.PATCH gate, rollback and consumer notification separately. | Owner/reserved approval; PM coordinates | Recorded explicit release and separate cutover decisions; do not use merged PR as automatic cutover |
| **G6 (operational closure)** | Query by object ID/source/edition, test one BEP and one S7/S8 consumer path without live model writes, change-intake replay and source-drift check; publish closeout evidence. | Curator / PM, consumer and independent review | Real retrieval and change-control tests pass; migration parent closed only on evidence |

**Batch size:** 10–25 pages for initial semantic batches where practical; smaller for high-risk ISO/role/parameter/source-authority conflicts. Count validated dispositions only after independent acceptance, not after reading a page. PM sequences capacities; no deadline or fixed throughput is assumed.

## Single-row evidence contract (existing crosswalk)
For each `space_key:page_id`: source location and revision/access; source relationships (duplicates, BSA derivative, legacy IDs), unique meanings; current-main baseline SHA and successor governed object IDs; open PR overlaps; existing allowed `disposition` or **NULL** until evaluated; written rationale; project/configuration vs reusable canon; source rights; validation result/fixture/command when applicable; responsible curator; truly independent review; current next action; blocker and decision owner.

The crosswalk has `execution_tracking` on every page, with workstream/priority/stage/next step, candidate disposition, acceptance evidence and reviewer. No row is presently marked independently accepted. Any new row must follow the same contract; do not change the original 323 baseline by silently adding new source pages.

## Mandatory future-work check (for ANY proposed Standards, BEP, Revit, ACC, ISO, ZEN-bridge or migration contribution)
1. **Freshness:** query current canonical `main` HEAD, current PRs and this queue; never use only a stale branch or a previous conversation.
2. **Source link:** identify relevant Confluence pages and exact source versions, or explicitly mark new/source-unknown; add new source as a `source_delta` separately. Check BST→BSA derivation to avoid counting copies twice.
3. **Reuse:** search governed IDs/legacy IDs/supersession, domain register and open PRs; classify proposed work as `already_covered`, `source_only`, `project_config`, `true_structural_gap`, `runtime_product_work`, `new_normative_decision`, or `unresolved`.
4. **Authority and privacy:** confirm license, permissions, applicability, S1–S9 versus client/contract/ISO precedence. Unapproved TODO values and source-era runtime/marketing promises cannot become normative facts.
5. **Change impact:** state affected page queue rows, governed target IDs, requirement/ATS/ETS refs, exact expected output/evidence and blocking decisions. Update the existing crosswalk + register after the reviewed change, not a second project tracker.
6. **Verify and route:** run available validators and source-fidelity tests; record command, environment/commit, pass/fail/unrun, reviewer identity, PR and resolution. Route content or authority conflicts to proper decision maker; independent review is not satisfied by another role sharing the same occupant.
7. **Close only on evidence:** final row disposition, signed review and verified integration required. Accepted/remaining and unresolved counts must recompute directly from inventory state; no invented percentage.

**Gate on future work:** if a proposed addition cannot be traced through the above steps, it remains `candidate_pending_source_review`; do not claim it is governed, missing, approved or deployed.

## PM reporting — current and future
Report after each meaningful G2 batch, at least at milestone gates if work resumes: source baseline/deltas, rows inventoried, candidate-assessed, independently accepted, unresolved/blocked, source-only/excluded, actual unique meanings migrated, PR overlaps, validation failures, decisions required and next highest-value batch. Use separate counts for pages vs requirements vs operational readiness. A zero new PR count may still represent substantive reconciliation progress; a rising number of objects is not itself success.

## Next immediate batch
1. Confirm provenance and reattempt/route BSA two 404 reads; resolve embedded kernel page-ID mismatch.
2. Triangulate BEP kernel/delivery transforms with current schema/question/output contracts; avoid pretending runtime implementation exists.
3. Recover actual authorized S8 GUID source and template/binding evidence and S7 approval of sheet identity; hold promotion pending authority.
4. Process remaining P1 in bounded batches, then P2 clusters, recording normalized source IDs and successor relations each time.

**Current status:** An executable tracking and review protocol exists on the unmerged candidate branch. Completing this plan does not itself grant release or cutover authority.
