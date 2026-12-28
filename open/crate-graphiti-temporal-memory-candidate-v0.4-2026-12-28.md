# Graphiti Temporal-Memory Pattern: Candidate Crate for CUP Review

- **Crate ID:** `graphiti-temporal-memory-pattern`
- **Version:** `0.4-PROPOSED-2026-12-28`
- **Category:** Design and Architecture / Memory and Provenance
- **Status:** PROPOSED — OPEN FOR OWNER REVIEW; not adopted, not implemented, not sealed
- **Proposed by:** Cue collaboration session
- **Proposed at:** 2026-12-28
- **Revision prepared:** 2026-12-28
- **Sealed by owner:** null
- **Sealed at:** null
- **Location:** `open/` (new proposed version; no existing artifact is amended)

**Revision basis and reconciliation:** The baseline is the public v0.2 file at [commit `3ebfaf4973ecf328d2fd196d7db94fe9e76d49bf`](https://github.com/lovejohnlove/cup-crate-ledger2/blob/3ebfaf4973ecf328d2fd196d7db94fe9e76d49bf/open/crate-graphiti-temporal-memory-candidate-2026-12-27.md). Fetching that commit-pinned raw file yielded 13,320 bytes with SHA-256 `5005353922102f14dcb8b60440415c0e20b4ea5398bcfc6a3748b710a76d0064`; the repository-local candidate was byte-identical. The separate local v0.2 proposal copy differs from that public baseline. This v0.4 uses the public file as its base and incorporates selected proposal-copy distinctions—claim versions, separately linked assessment events, and revision events—alongside the public file’s source-access/check, evidence-basis, and plan-versus-occurrence questions. The published v0.2 remains intact; this is a separate proposed version. The hash documents the bytes compared; it does not by itself establish native-source identity or completeness.

**Revision note (2026-12-28):** Carries forward v0.3’s open review distinctions, pins the Graphiti source-file links to the identified release commit, and clarifies a candidate separation between source-access states and checks of a named object. These are proposed distinctions, not adopted rules or findings that the source files were re-inspected in this revision.

## Question for review

Is there a useful, limited pattern in Graphiti for distinguishing when a claim was true from when the system recorded or retired it, and for linking a recalled claim back to its source episode? This note proposes studying those ideas for Time Loom/CUP. It does not propose importing Graphiti wholesale, adding it as a dependency, or adopting its behavior as CUP policy.

## Upstream provenance

- **Project:** [getzep/graphiti](https://github.com/getzep/graphiti)
- **Graphiti Core release examined:** [v1.0.1](https://github.com/getzep/graphiti/releases/tag/v1.0.1), published 2026-12-17. The repository also has separately versioned MCP-server releases, including [mcp-v2.0.0](https://github.com/getzep/graphiti/releases/tag/mcp-v2.0.0), published 2026-12-27; this note pins the core-library release relevant to the inspected `graphiti_core` models, not the repository's newest release overall.
- **Release commit:** [`946db6bd543ae45aa657bf855afd8d8a64ef1e16`](https://github.com/getzep/graphiti/commit/946db6bd543ae45aa657bf855afd8d8a64ef1e16); source-file links below use this commit rather than the movable release tag.
- **Relevant pinned source:** [`graphiti_core/edges.py`](https://github.com/getzep/graphiti/blob/946db6bd543ae45aa657bf855afd8d8a64ef1e16/graphiti_core/edges.py) and [`graphiti_core/nodes.py`](https://github.com/getzep/graphiti/blob/946db6bd543ae45aa657bf855afd8d8a64ef1e16/graphiti_core/nodes.py)
- **Temporal-design explanation:** Zep, [“Beyond Static Graphs: Engineering Evolving Relationships”](https://www.getzep.com/blog/beyond-static-knowledge-graphs/) (2024-10-02)
- **License:** the upstream [`LICENSE` at the release commit](https://github.com/getzep/graphiti/blob/946db6bd543ae45aa657bf855afd8d8a64ef1e16/LICENSE) identifies the Apache License, Version 2.0.

This proposal paraphrases the pattern and names its fields; it includes no copied Graphiti implementation code. Any later code import or adaptation would need its own attribution and license-notice review.

## What the pinned Graphiti model shows

Graphiti’s `EntityEdge` model carries two kinds of time:

| Field | Meaning in the pinned source | Time distinction |
|---|---|---|
| `created_at` | When the edge was created in the database | System/record time |
| `expired_at` | When Graphiti marked the edge as invalidated | System/record time; not the date the fact stopped being true |
| `valid_at` | When the represented fact became true in the world | Fact-validity time |
| `invalid_at` | When the represented fact stopped being true in the world | Fact-validity time |
| `reference_time` | The reference timestamp from the episode that produced the edge | Source-context time |

The edge’s `episodes` field contains IDs of episodes that reference it. The `EpisodicNode` model holds source type, source description, raw episode content, and IDs of entity edges referenced by that episode. Together, these provide a path from a graph fact to input material, rather than treating a recalled fact as an ungrounded string.

There is an important naming wrinkle in the source: `EpisodicNode.valid_at` describes when the original document was created, while `EntityEdge.valid_at` describes when the fact became true. If CUP borrows the distinction, its field names and definitions should make the object being timed explicit.

The Zep design article says Graphiti extracts optional temporal dates from episodes and describes corrections that can update an edge’s `valid_at`, invalidate conflicting edges, and rewrite the fact text. That is useful evidence for temporal extraction and graph maintenance, but it does **not** establish an append-only guarantee that every earlier claim and its evidence remain preserved as separate records.

The pinned `EntityEdge` and `EpisodicNode` models expose fact-time, record-time, and episode/source fields, but do not define a separate assessment or corroboration event with its own date and evidence basis. This is a gap in the inspected model fields, not a claim about every Graphiti component or configuration.

## CUP commentary and a narrow adaptation to consider

**This section is original project-facing analysis, not a statement from Graphiti.** The pattern seems worth examining because the earlier public-artifact audit found no fact-level validity intervals or source-linked factual recall in the visible Time Loom prototype. The public crate ledger documents artifact-level history and proposed correction practices; it is not itself a running claim-memory system. The current/private process and execution source files were not located in the accessible audit, so this comparison does not establish what every CUP component does.

A small CUP claim-memory design could keep several questions distinct: what was claimed and on what basis; what interval in the world the claim describes; which source object supports or reports it; when the system recorded a claim version; what exact object or byte-state a verification checked; and what a later assessment concluded about a particular claim version. The following are illustrative possibilities, not a schema decision.

- **Claim and version:** `claim_id`, `claim_version_id`, and the claim as stated; a basis/provenance label such as `reported`, `observed`, `document-derived`, or `inferred`; `valid_from` / `valid_until` for the world interval being described, allowing unknown or open bounds; and `recorded_at` plus an optional `record_superseded_at` for system record history.
- **Source reference:** `source_episode_id`, a durable source-artifact identifier and locator (for example, turn ID or file-and-span), the source’s own report / creation / observation time distinguished from system ingestion time, and—if useful, whether the referenced object is a native source, export, snapshot, or derived report.
- **Source access and object checks:** In this candidate vocabulary, `located`, `retrieved`, and `unavailable` describe source access: a source or locator was found, its content was obtained, or it was not available. `inspected` and `independently checked` describe checks of a named object, not access states. Any such check would need to identify its object and scope; `independently checked` would also need its method or independent basis stated. Access alone does not imply inspection, an independent check, or claim truth. These labels and their boundaries remain open for review.
- **Source and evidence basis:** Keep source-access state distinct from checks of a named object, source/evidence basis, and claim assessment. These dimensions could coexist and change independently rather than overwrite one another.
- **Artifact verification event:** A candidate verification event could identify the exact artifact/version and byte-state checked, such as a stable artifact/version identifier, hash algorithm and digest, byte length, and any relevant encoding or normalization rule. It could also record `checked_at`, assessor or method, environment, scope, evidence references, and result. The event should attach to that exact subject—not only to a related report or summary. A report may point to the verification event and subject, but a verification result about one object does not automatically verify a related object.
- **Claim assessment event:** A separate, optional assessment event could link to the exact `claim_version_id` it evaluates, with `assessed_at` (and a separate record time if needed), assessor or method, evidence/source IDs, scope, outcome/status (for example, supported, contested, or inconclusive), and uncertainty. This is an assessment of a claim version, not an artifact-byte verification and not the claim’s original provenance.
- **Revision event:** A separate optional link between a prior and resulting claim version could record event/record time and a change description such as amendment, rewrite, replacement, or retraction. A correction or rewrite is a revision event, not by itself a finding that the claim was false; a later assessment is not itself an edit.
- **Hash interpretation:** `source_hash` or an export hash may help identify or compare a particular byte sequence. By itself, it does not establish who created the source, that the object is the native source, how it was captured or exported, whether it is complete, whether the capture was authorized, or whether a claim in it is true. Native-source identity and completeness would need separate evidence and scope; what evidence is sufficient remains open.
- **Links and current view:** A `supersedes_claim_id` or equivalent link could connect revisions. A recall result might return a selected claim version with its world-valid interval, source pointers, relevant assessment and verification events, revision context as appropriate, and uncertainty. These are candidate fields and behaviors, not required fields or a schema decision.

The bounded verification distinction is about the object checked. For example, if a report says that a transcript export matches a source, the check result should identify the exact transcript-export version/bytes that were compared and the method and scope of the comparison. The report is evidence about the check; it is not a substitute for identifying the checked bytes. Even a matching digest establishes only the comparison of the specified byte sequences under the stated method. It does not, on its own, prove that the export is the complete or authoritative native source.

**Illustrative case, not repository evidence:** suppose a witness report written in June says a bridge reopened in May. The report remains a June source with its original wording; a dated July maintenance record may later corroborate the May event. May is the reported event time, June is the witness-source time (which may differ from when the system ingests it), and July is when later evidence and assessment enter the record. If a maintenance record is available only as an export, a byte-level check could attach to the exact export version checked; its relationship to a native system record and its completeness would be separate questions. A current summary could be rewritten or replaced, while provenance links show what was reported and what evidence later informed an assessment, if preserving that history is useful. This example does not establish a universal preservation rule.

A related distinction to test: a promise, plan, or manifest for a future event is not evidence that the event occurred. If it later happens, the execution and its evidence could be linked as a separate observation rather than silently converting the plan into an occurrence claim. This is a candidate modeling question, not an adopted rule.

A candidate handling pattern to evaluate, not a universal no-overwrite rule: if historical fidelity is useful, update the current interpretation or summary as warranted and link a new assessment or revision; keep earlier wording/source available when useful to show what was stated then. The owner may instead amend, replace, or delete a particular record. A correction to a record, a change in the world, a later assessment, and an unresolved contradiction are different events and should not be collapsed into one “invalidated” state. Temporal extraction itself is an interpretation of source material, not proof that the extracted date is correct.

If a pruning checklist is considered, it could serve only as an evaluation aid to surface complexity and maintenance cost; it would not be CUP policy or decide whether to retain, amend, replace, or delete a record.

These are questions to evaluate, not adopted rules. In particular, CUP could decide what counts as a source episode, how sensitive source material is retained or referenced, how uncertain dates are represented, how a native source is distinguished from an export or report, and whether source links should resolve to retrievable snapshots rather than only hashes or mutable URLs.

## Existing-project evidence and limits

The following comparisons and repository references are carried forward from public v0.2; this reconciliation did not re-audit the linked artifacts.

- The inspected public [`hex-loom-cup` Time Loom engine](https://github.com/lovejohnlove/hex-loom-cup/blob/4af9959f2a8c52ea5c54608b5fc4ef70c626c5/public/time-loom-lab/engine.mjs) stores session turns and recurring word counts; its inspected logic does not define fact-validity intervals or source-linked claim recall. The [app](https://github.com/lovejohnlove/hex-loom-cup/blob/4af9959f2a8c52ea5c54608b5fc4ef70c626c5/public/time-loom-lab/app.mjs) keeps local session turns and offers transcript export, not a claim/source retrieval model.
- The [`cup-crate-ledger2` README](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/README.md) labels the repository DRAFT / PROPOSED and not SEALED. Its [`ledger.md`](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/ledger.md) describes artifact-level records and corrections, not an implemented temporal fact store.
- The [missing Dropbox receipt note](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/open/dropbox-receipt-missing-note.md#L15-L23) keeps a missing receipt explicitly missing and its entries `PRESERVED_REPORTED`, not `VERIFIED`, pending source read-back or receipt; this is an artifact-transfer example of separating a report from source access/check status.
- The [final pass-around protocol, §8](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/protocol/CRATE_PROTOCOL_v0_1_FINAL_PASSAROUND_PROPOSED_2026-11-10.md#L125-L136) distinguishes `PRESERVED_REPORTED`, `INSPECTED`, `VERIFIED`, and `BENCHED`, and says agreement alone does not promote a report to `VERIFIED`; these are repository-specific evidence labels, not a claim-truth scale.
- Amendment 2 separates content integrity, attribution, authorization, and execution provenance ([§4.2](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/protocol/CRATE_PROTOCOL_v0_1_AMENDMENT_2_VALVE_CUT_MANIFEST_HASHING_AUTHENTICITY_PRIOR_ART_PROPOSED_2026-11-10.md#L53-L61)); it motivates keeping a hash from standing in for those other questions, but is not a claim-memory rule.
- The [promise directory README](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/promise/README.md#L3-L5) labels manifests and claims about unexecuted runs as `PROMISE`, with a move to `EXPERIMENT` when a run happens; this supports the limited plan-versus-observed-event question above.
- The inaccessible or unlocated process/execution source remains an evidence gap in the earlier comparison. The statements above are limited to those public artifacts and are not claims about the full private project.

## Owner-review questions

1. How should CUP distinguish a claim’s reported event time, source/report time, system record time, and a later assessment or corroboration time—and what terms best express those differences?
2. What should count as the exact subject of a verification result: an artifact, a version, a captured byte-state, or some combination; what method, scope, and environment should accompany it?
3. How should a verification event point to its checked subject so that a related report or summary cannot stand in for the checked version? What should a report’s relationship to the event be?
4. What evidence would distinguish a native source from an export or derived report, and what would support a bounded claim about completeness? Which parts, if any, can a hash establish?
5. Should source-access states (such as `located` or `retrieved`) be represented separately from checks of a named object (such as `inspected` or `independently checked`), source/evidence basis, claim-assessment state/history, artifact verification, and revision history? Which distinctions are useful without implying a truth rating or forcing one to overwrite another?
6. What source object should a claim point to—conversation turn, document snapshot, observation, native record, export, or another unit—and what is needed to retrieve it later?
7. Should a planned or promised event be distinguished from an observed occurrence, and what source/provenance would support a later execution record?
8. How should the record distinguish a corrected report, a change in the world, conflicting sources, and an uncertain or inferred claim?
9. When is it useful to retain earlier wording/source as a linked version, and when should amendment, replacement, or deletion be chosen instead?
10. Should this remain a research note, become a CUP-specific schema proposal, or be set aside after review?

## Status statement

This crate records a candidate pattern for owner review only. It makes no implementation, dependency, or governance decision; it does not seal or promote a claim to fact. Graphiti’s time fields and episode links are attributed to the pinned upstream release. The adaptation sketch and cautions above are Cue’s analysis for CUP. The reported review points and proposed distinctions among claim basis, source access, checks of named objects, assessment, artifact verification, source identity/completeness, and revision are not adopted policy.
