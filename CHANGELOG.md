# Changelog

Notable user-facing changes are recorded here.

## v3.1.0 — 2026-12-16

If you keep personal records in an older clone of this repository, back up the root
`flightdeck/` directory before updating. The update removes previously tracked workspace
files and keeps new records local. Other projects are unaffected.

### Changed

- Resume a task by name in a new Codex session with GPT-6.3 Astra. Work continues
  from Next through the requested outcome and its checks, or stops where you specify.
- Complete independent work when one part is blocked. Preserve useful failure evidence
  and retry conditions for the next session.
- Ask for progress without running pending checks. Save exact wording and values in
  one place so the next session can check them against the original source.
- Resume a simple task from one Work record. A shared overview keeps every goal discoverable
  after it leaves Focus. Add plans, context, stage details and folder overviews only as needed.
- Open the relevant evidence and project guidance on demand. Existing detailed Work and
  direct links can coexist in the same workspace.
- Finish once the full goal and required checks pass. Explicit review requirements, failed
  checks and unresolved decisions keep Work open.
- Save for the day without losing Focus. Put a task aside independently of other priorities.
  Parallel sessions can describe their responsibilities in the Work record.
- Reuse verified practices, version-specific guidance and past fixes. Keep shared sources in
  project References and goal-specific outputs with their Work.
- Keep the package version from workspace creation or the last verified upgrade. Ordinary
  sessions skip version comparisons and leave existing workspaces in place.

## v3.0.0-alpha.8 — 2026-08-02

### Changed

- Defined Knowledge as a demand-grown advisory project playbook with proactive bounded, link-first
  Work discovery, recovery-value links, verified promotion, and repair-or-remove maintenance.

## v3.0.0-alpha.7 — 2026-07-20

### Added

- Added Plan-linked Decision and Delivery Slices for durable execution detail.
- Added optional Wayfinding with one decision at a time and `Not yet specified` uncertainty.
- Added the Work Output Contract for supported specialist documents.
- Added AI-judged workspace upgrades and a short root `AGENTS.md` activation instruction.

### Changed

- Made the top-level AI session the primary operator while keeping Markdown human-auditable.
- Replaced Active/Paused with Open, Finished, and Stopped; Focus remains Deck navigation.
- Made the Work page authoritative for Goal, lifecycle, Current, Next, and the execution pointer,
  while the Plan owns ordered Slice completion.
- Moved immediate recovery links into Next and limited progressive recovery to one Work, its
  context and Plan, at most three Next links, and live Git state.
- Continued the published Version 3 alpha line instead of assigning release meaning to abandoned
  internal v4/v5 experiments.

### Removed

- Removed the separate `Read now` section, duplicate Slice maps, claims, blocker graphs, and
  workflow-style lifecycle metadata.
- Removed automatic Git checkpoints, migration compatibility promises, and multi-session
  coordination behavior.

## v3.0.0-alpha.6 — 2026-06-29

Released the previous AI-native protocol design. Alpha.7 replaces its runtime and protocol model
with the Markdown-only Flightdeck architecture; historical detail remains in Git.
