---
name: flightdeck
metadata:
  version: "3.1.0"
description: Resume, save or finish repository work across sessions. Use for durable tasks, handoffs, Work lists, project knowledge and Flightdeck upgrades. Skip standalone short tasks.
---

# Flightdeck

Use the repository's ignored `flightdeck/` for handoffs that need to survive a new session. Use ordinary files, existing project tools and the user's authorization. A short task needs no setup.

## Resume with the smallest useful read

Start at `flightdeck/deck.md`. Follow the named or clearly matching Work, or the sole Focus for a general continuation. Read `work/<id>/work.md` for its goal, status, evidence, constraints and next action. Open only links needed for the decision, including applicable acceptance or scope. For multiple candidates, missing shortcuts, interrupted work or listing, follow [recovery](references/continue.md).

For status, lists and history, inspect existing evidence only. Report pending checks without running them or changing files. A request to run a check authorizes that check within the stated limits.

For execution, check live files and Git changes first. Next tells you where to resume. Continue toward the whole goal within the user's scope, including verification. Respect narrower requests and explicit stopping points.

If an approach fails, try another within scope. If one part needs a decision or permission, finish independent authorized work and keep the unresolved part visible. Ask before substituting a different outcome. [Save](references/save.md) material progress before handoff.

A simple Work has one record. The [template](assets/work.md) keeps acceptance with the goal and records the outcome in Current. Deck **Focus** contains shortcuts. The shared `work/index.md` links all Work by purpose. Change navigation only when its targets or scope change.

- [Start](references/start.md) a durable goal or initialize a workspace.
- [Save](references/save.md) a changed handoff. Save-only and end-of-day requests preserve Focus and stop execution.
- [Finish](references/finish.md) when the whole goal and required checks are satisfied. Record the evidence, set `Finished`, set Next to `None` and remove only this Work from Focus. Do not add a routine sign-off. An explicit review requirement, missing decision or failed check keeps it `Open`. Use `Stopped` only for deliberate cancellation or supersession.
- Saving or finishing grants no Git, deployment or external authority.

## When more detail helps

Use the relevant guide for the task. Existing files alone do not require reading or rewriting them.

- [Navigation](references/navigation.md) for links, optional indexes and repository pointers. [Maintenance](references/upgrade.md) for requested upgrades or structural repairs. Do not compare versions during normal work.
- [Parallel work](references/parallel.md) for concurrent owners. Several Focus entries alone do not imply concurrency.
- [Wayfinding](references/wayfinding.md) for an uncertain approach. [Outputs](references/route-output.md) for specialist deliverables.
- [Libraries](references/libraries.md) when a project rule, prior failure or reference is relevant. Follow a precise link directly or use the matching overview to find a topic. [Knowledge](references/knowledge.md) covers capture and version-sensitive advice. Leave unrelated material unopened.
