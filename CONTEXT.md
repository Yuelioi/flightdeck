# Flightdeck repository context

Flightdeck lets an AI session resume a repository goal using ordinary Markdown that people can
inspect and correct. The product is the self-contained `plugins/flightdeck/` directory. Codex
and Claude Code use their own manifests and the same `skills/flightdeck/` source. There is no
payload build, workflow runtime, generated index or separate state store.

## Working vocabulary

- **Deck** is `flightdeck/deck.md`, the workspace entry. **Focus** provides shortcuts for
  continuation. The shared **Work overview** at `work/index.md` lists all Work by purpose.
  A shortcut says nothing about terminal ownership or activity.
- **Work** is a goal worth handing off. The **Work record** at `work/<id>/work.md` owns Goal,
  Status, Current and Next. It states how to judge the outcome or links to those criteria.
  **Scope** clarifies boundaries when the goal alone leaves them unclear.
- **Open** covers ongoing work, blockers, missing checks and pending required reviews.
  **Finished** means the whole outcome and required checks are verified, including any explicit
  approval. **Stopped** records deliberate cancellation or replacement of an unmet goal.
  Terminal records retain their evidence and a Next of `None` at the same path.
- **Context** holds lengthy stable facts, constraints and decisions. **Plan** describes intended
  order, dependencies and acceptance. **Slice** holds the outcome, evidence and next action
  of a stage needing its own handoff. A step has no independent handoff value. All three
  documents are optional. Progress belongs in the record or its active Slice.
- **Wayfinding** investigates what would change the approach. A decision may settle a research
  question. An implementation goal still needs delivery and verification.
- **Recovery** selects the requested Work and checks its handoff against live evidence.
  Next marks the starting action. The user's scope and the goal determine when to stop.
  **Save** keeps material changes, including useful evidence about failed attempts. Saving for
  the day preserves Focus and ends execution. Explicitly putting a Work aside removes its
  shortcut. Resuming execution restores it.
- **Knowledge** preserves verified reusable practices and useful version differences.
  **Troubleshooting** holds resolved failure clues to check against current conditions.
  **References** preserve evidence and provenance. A page can be linked directly. Add an
  overview when it helps choose among paths. Summaries describe stable scope and purpose.
- The **Work Output Contract** keeps selectable goal-specific documents with their Work and
  shared supporting sources in project References. Code, repository documentation, ADRs and
  external records keep their authoritative paths.

## Boundaries

One operator consolidates each Work. Concurrent sessions respect responsibilities, check
shared files before editing and preserve other entries. Markdown provides no atomic locks.
Flightdeck grants no Git, publication or deployment authority.

The root `flightdeck/` is private and Git-ignored. Public templates and synthetic examples stay
outside it. A fresh checkout needs no desk until the first durable handoff. Workspace upgrades
are requested separately from installation. The Deck version records creation or the last
verified upgrade, including host build metadata.

English and Chinese public guides describe the same behavior. See the [format guide](docs/format.md),
[upgrade guide](docs/upgrade.md) and [decision on single-record recovery](docs/adr/0033-resume-from-one-work-record.md).
Earlier decisions retain their historical context.
