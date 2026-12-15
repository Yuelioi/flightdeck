# Folder indexes enable bounded Knowledge discovery

Date: 2026-10-01

## Decision

The workspace root uses `deck.md`; document subfolders have `index.md` anchors. Its overview states
scope and when to enter; its entries summarize immediate children and link child folders through
their indexes. Detailed Knowledge remains in leaf documents. Root `flightdeck/deck.md` is Deck,
which links the Knowledge overview and Work index. All indexes retain only scope and links. Work state lives in work.md, Plan and Slice detail
in their own pages; Deck holds only Focus and stable links.

On start/recovery, read deck and the Knowledge overview, then descend only relevant branches.
Precise Work links may go directly to topics. Missing older indexes permit scoped path/heading
fallback; reading the overview never authorizes loading the entire library.

The plugin requires selective loading, Knowledge references when creating Work, and updating
containing indexes and actual inbound links for additions, removals, moves or renames.
Repository instructions keep only a short skill pointer and workspace location.
Summaries are stateless: purpose, scope and when to read, not current conclusions, progress,
verification, dates or counts. Change them only when their own described scope changes;
ordinary child content updates do not cascade upward. Omit Knowledge references
when nothing applies. Keep standalone topics flat until grouping helps retrieval.

## Reason

Names alone do not explain applicability when Knowledge grows unevenly. A small summary per
level lets a fresh session choose relevant guidance without reading every topic. Explicit update
rules prevent newly saved guidance from being stranded in completed Work or missing from navigation.

## Consequences

Indexes require maintenance but hold no full-body copies, version registry, consultation log,
or duplicate status authority. Existing paths and useful older guidance remain stable. This
supersedes ADR-0027's prohibition on indexes and preserves ADR-0019's minimal AGENTS pointer;
bounded discovery and lazy topic loading remain in force. Templates, example navigation, and
English/Chinese public docs describe the same contract.

[ADR-0032](0032-optional-libraries-separate-evidence-and-guidance.md) adds optional
Troubleshooting and root References while preserving Knowledge's existing behavior.
