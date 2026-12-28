# Graphiti Temporal-Memory Pattern: Candidate Crate for CUP Review

- **Crate ID:** `graphiti-temporal-memory-pattern`
- **Version:** `0.2-PROPOSED-2026-12-28`
- **Category:** Design and Architecture / Memory and Provenance
- **Status:** PROPOSED — OPEN FOR OWNER REVIEW; not adopted, not implemented, not sealed
- **Proposed by:** Cue collaboration session
- **Proposed at:** 2026-12-28
- **Sealed by owner:** null
- **Sealed at:** null
**Location:** `open/` (proposal; no existing artifact is amended)

**Revision note (2026-12-28):** Adds proposed CUP questions about later assessment, evidence/source status, and distinctions between source basis, claim assessment, and event occurrence; none are adopted policy or Graphiti fields.

## Question for review

Is there a useful, limited pattern in Graphiti for distinguishing when a claim was true from when the system recorded or retired it, and for linking a recalled claim back to its source episode? This note proposes studying those ideas for Time Loom/CUP. It does not propose importing Graphiti wholesale, adding it as a dependency, or adopting its behavior as CUP policy.

## Upstream provenance

- **Project:** [getzep/graphiti](https://github.com/getzep/graphiti)
- **Graphiti Core release examined:** [v1.0.1](https://github.com/getzep/graphiti/releases/tag/v1.0.1), published 2026-12-17. The repository also has separately versioned MCP-server releases, including [mcp-v2.0.0](https://github.com/getzep/graphiti/releases/tag/mcp-v2.0.0), published 2026-12-27; this note pins the core-library release relevant to the inspected `graphiti_core` models, not the repository's newest release overall.
- **Release commit:** [`946db6bd543ae45aa657bf855afd8d8a64ef1e16`](https://github.com/getzep/graphiti/commit/946db6bd543ae45aa657bf855afd8d8a64ef1e16)
- **Relevant pinned source:** [`graphiti_core/edges.py`](https://github.com/getzep/graphiti/blob/v1.0.1/graphiti_core/edges.py) and [`graphiti_core/nodes.py`](https://github.com/getzep/graphiti/blob/v1.0.1/graphiti_core/nodes.py)
- **Temporal-design explanation:** Zep, [“Beyond Static Graphs: Engineering Evolving Relationships”](https://www.getzep.com/blog/beyond-static-knowledge-graphs/) (2024-10-02)
- **License:** the upstream [`LICENSE` at v1.0.1](https://github.com/getzep/graphiti/blob/v1.0.1/LICENSE) identifies the Apache License, Version 2.0.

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

A small CUP claim record could be explored without adopting Graphiti’s graph framework. Illustrative fields—not a schema decision—might include:

- `claim_id` and the claim as stated;
- `valid_from` / `valid_until` for the interval the claim reports, allowing unknown or open bounds;
- `recorded_at` and, if needed, `record_superseded_at` for the system’s record history;
- `source_episode_id` plus a durable source-artifact identifier and locator (for example, turn ID or file-and-span), with the source’s own report / creation / observation time distinguished from system ingestion time;
- a separate source-access/check state (for example, reported as located, retrieved, inspected, independently checked, or unavailable), distinct from source/evidence basis and claim assessment;
- source/evidence basis (for example, reported, directly observed, document-derived, or inferred), distinct from an assessment state/history (for example, unassessed, supported, contested, or corrected); these dimensions could coexist and change independently rather than overwrite one another;
- `source_hash` as an integrity aid, not as a substitute for source access and not by itself evidence of authorship, capture history, authorization, or claim truth;
- `supersedes_claim_id` or an equivalent correction link;
- an optional linked assessment event (for example, `assessed_at`, assessor or method, evidence-source IDs, outcome/status, and uncertainty) for when later evidence changes the current evaluation. Whether this is a separate record, a revision, or a derived view remains open.

**Illustrative case, not repository evidence:** suppose a witness report written in June says a bridge reopened in May. The report remains a June source with its original wording; a dated July maintenance record may later corroborate the May event. May is the reported event time, June is the witness-source time (which may differ from when the system ingests it), and July is when later evidence and assessment enter the record. A current summary could be rewritten or replaced, while provenance still shows what was reported when and what later evidence changed the assessment, if preserving that history is useful. This example does not establish a universal preservation rule.

A related distinction to test: a promise, plan, or manifest for a future event is not evidence that the event occurred. If it later happens, the execution and its evidence could be linked as a separate observation rather than silently converting the plan into an occurrence claim. This is a candidate modeling question, not an adopted rule.

A candidate handling pattern to evaluate, not a universal no-overwrite rule: if historical fidelity is useful, update the current interpretation or summary as warranted and link a new assessment or revision; keep earlier wording/source available when useful to show what was stated then. The owner may instead amend, replace, or delete a particular record. A correction to a record, a change in the world, and an unresolved contradiction are different events and should not be collapsed into one “invalidated” state. A recall result could return the selected claim with its temporal status, source pointer(s), and uncertainty.

These are questions to evaluate, not adopted rules. In particular, CUP should decide what counts as a source episode, how sensitive source material is retained or referenced, how uncertain dates are represented, and whether source links must resolve to preserved snapshots rather than only hashes or mutable URLs. Temporal extraction itself is an interpretation of source material, not proof that the extracted date is correct.

## Existing-project evidence and limits

- The inspected public [`hex-loom-cup` Time Loom engine](https://github.com/lovejohnlove/hex-loom-cup/blob/4af9959f2a8c52ea5c54608b5fc4ef70c626c5/public/time-loom-lab/engine.mjs) stores session turns and recurring word counts; its inspected logic does not define fact-validity intervals or source-linked claim recall. The [app](https://github.com/lovejohnlove/hex-loom-cup/blob/4af9959f2a8c52ea5c54608b5fc4ef70c626c5/public/time-loom-lab/app.mjs) keeps local session turns and offers transcript export, not a claim/source retrieval model.
- The [`cup-crate-ledger2` README](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/README.md) labels the repository DRAFT / PROPOSED and not SEALED. Its [`ledger.md`](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/ledger.md) describes artifact-level records and corrections, not an implemented temporal fact store.
- The [missing Dropbox receipt note](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/open/dropbox-receipt-missing-note.md#L15-L23) keeps a missing receipt explicitly missing and its entries `PRESERVED_REPORTED`, not `VERIFIED`, pending source read-back or receipt; this is an artifact-transfer example of separating a report from source access/check status.
- The [final pass-around protocol, §8](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/protocol/CRATE_PROTOCOL_v0_1_FINAL_PASSAROUND_PROPOSED_2026-11-10.md#L125-L136) distinguishes `PRESERVED_REPORTED`, `INSPECTED`, `VERIFIED`, and `BENCHED`, and says agreement alone does not promote a report to `VERIFIED`; these are repository-specific evidence labels, not a claim-truth scale.
- Amendment 2 separates content integrity, attribution, authorization, and execution provenance ([§4.2](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/protocol/CRATE_PROTOCOL_v0_1_AMENDMENT_2_VALVE_CUT_MANIFEST_HASHING_AUTHENTICITY_PRIOR_ART_PROPOSED_2026-11-10.md#L53-L61)); it motivates keeping a hash from standing in for those other questions, but is not a claim-memory rule.
- The [promise directory README](https://github.com/lovejohnlove/cup-crate-ledger2/blob/bdb6ee4de0942d43f372fa2aa42c0e9351b8a4e9/promise/README.md#L3-L5) labels manifests and claims about unexecuted runs as `PROMISE`, with a move to `EXPERIMENT` when a run happens; this supports the limited plan-versus-observed-event question above.
- The inaccessible or unlocated process/execution source remains an evidence gap. The statements above are limited to the public artifacts inspected in the earlier comparison; they are not claims about the full private project.

## Owner-review questions

1. How should CUP distinguish a claim’s reported event time, source/report time, system record time, and a later assessment or corroboration time—and what terms best express those differences?
2. Should a correction generally create a linked new claim, or should the owner choose amendment, replacement, or deletion case by case—and what earlier wording or evidence is useful to preserve?
3. What source object should a claim point to—conversation turn, document snapshot, observation, or another unit—and what is needed to retrieve it later?
4. Should source-access/check state, source/evidence basis, and claim-assessment state/history be represented separately, and if so, which distinctions are useful without implying a truth rating or forcing one to overwrite another?
5. Should a planned or promised event be distinguished from an observed occurrence, and what source/provenance would support a later execution record?
6. How should the record distinguish a corrected report, a change in the world, conflicting sources, and an uncertain or inferred claim?
7. Should this remain a research note, become a CUP-specific schema proposal, or be set aside after review?

## Status statement

This crate records a candidate pattern for owner review only. It makes no implementation, dependency, or governance decision; it does not seal or promote a claim to fact. Graphiti’s time fields and episode links are attributed to the pinned upstream release. The adaptation sketch and cautions above are Cue’s analysis for CUP.
