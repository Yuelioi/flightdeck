# Writing a Flightdeck handoff

[中文指南](format.zh.md) · [Example workspace](../examples/deck/README.md)

Use ordinary Markdown. A useful handoff lets the next session identify the intended result,
see what is already true and take one concrete action. Leave short, self-contained tasks
outside the desk.

## Deck and shared overview

For the first durable goal, create `flightdeck/deck.md`, `flightdeck/work/index.md` and
one record. Keep `/flightdeck/` ignored at repository root. Verify that the desk is untracked.
Preserve existing project instructions. When a pointer is useful, see the
[repository entry guidance](../plugins/flightdeck/skills/flightdeck/references/navigation.md).

```markdown
# Flightdeck

Flightdeck version: 3.1.0

## Focus

- [Release notes](work/release-notes/work.md)

## Project links

- [Work overview](work/index.md)
```

Use the loaded plugin's full version including build metadata, or the standalone skill's
`metadata.version`. Preserve it during ordinary work. Only a [verified upgrade](upgrade.md)
refreshes it.

In `work/index.md`, link each record by purpose, as in the
[example overview](../examples/deck/flightdeck/work/index.md).
Keep all Work discoverable here, including finished and unfocused records. Existing useful
folder overviews can still link to the record. Add other indexes when they help readers
choose among several paths. Give each entry a stable purpose. Keep status, evidence and
dates in the record. Check actual incoming and outgoing links on moves.

## A simple record

The [full example](../examples/deck/flightdeck/work/release-notes/work.md) fits in
`work/release-notes/work.md`. Write just enough for these four questions.

| Heading | What the reader needs |
| --- | --- |
| Goal | Which outcome is intended? How can we verify it? Link to acceptance if it lives elsewhere. |
| Status | Is the Work `Open`, `Finished` or `Stopped`? |
| Current | What is already true? Include relevant evidence, constraints or the specific blocker. |
| Next | Where should execution resume? Give one concrete action with essential links. Use `None` for terminal records. |

Keep background links in References. When multiple sessions actually work in parallel, add
Scope where boundaries need clarification. Check the other operator's overlapping responsibilities
without executing their Next. Reread shared files before changing them and preserve unrelated edits.

## When to split a record

| Need | Where it goes |
| --- | --- |
| Extensive stable constraints or decisions | `context.md`, linked from the record. Keep urgent constraints visible in the record. |
| Ordered stages, dependencies or substantial acceptance criteria | `plan.md`. Update it when the intended route changes. Keep actual results in Work or a Slice. |
| A stage needs a separate handoff | Link a Slice from the Work or Plan. Write its Outcome, Current and Next. Link to the active stage in the Work's Next. |
| Uncertain approach | Record the question, evidence needed and next investigation. A design decision alone cannot complete implementation. |
| Goal-specific supporting output | Link the specification, review or research from the Work. Use a local `references/` folder when useful. |

For example, the [CSV export record](../examples/deck/flightdeck/work/add-csv-export/work.md)
links to acceptance in its Plan and a handler Slice with its own output contract. Read the
parts needed to implement or verify the current action.

## Recovery and completion

Prefer an explicit goal, then the established session assignment. With neither, follow a sole
Focus. Use purpose summaries to resolve other requests. Ask once when several choices still fit.
Inspect the selected record, applicable constraints and live changes. Respect work already done
after the last save. On resuming an unfocused Open Work, restore its shortcut. A list, history
request or read-only review leaves the desk untouched. For a progress inquiry, distinguish
what is visible in the files from what a test has proved. Leave pending checks for execution
unless the user asks to run them. When the next action depends on exact wording or values,
point to the Goal or link to the original source. Keep one authoritative copy.

Start at Next and continue to the authorized outcome, respecting any narrower stopping point.
If one route fails, try another within scope. Keep the goal fixed unless the user approves a
change. Finish independent work while a decision is pending. When a retry would waste effort,
note the failed approach, the evidence and what would make another attempt worthwhile in
Current. Check that condition on recovery.

For example, an export test may need a sample only the customer can supply. Verify the
independent header checks now. Record which test still needs the sample and how to rerun it.
Keep the Work open until the required check passes.

Save a changed handoff at a milestone or before switching sessions. A request to save only
or end the day preserves Focus and stops execution. Putting a Work aside removes only that
shortcut and keeps it open.

During delivery, compare the entire goal with actual results. Missing evidence, failed checks,
unresolved decisions or an explicit pending review keep it `Open` with an actionable Next.
When all requirements hold, record the evidence and mark it `Finished` without a routine
sign-off. Use `Stopped` only for deliberate cancellation or supersession of an unmet goal.
For either terminal state, keep the files and overview entry, set Next to `None` and remove
only this Work from Focus. No save or status change authorizes Git writes or publication.

## Project material

Read relevant guidance through a direct link or matching summary. Create a library when it
has a useful first entry. Keep each conclusion in one place.

- `knowledge/` holds verified reusable practices. Preserve useful versions with their applicable
  scope. Optional verification dates and Git baselines reflect actual checks. Disclose uncommitted
  differences. See [Knowledge](../plugins/flightdeck/skills/flightdeck/references/knowledge.md).
- `troubleshooting/` records symptoms, conditions, cause, remedy, evidence and limits. Check
  a matching fix against the current environment before applying it.
- Root `references/` holds shared evidence with provenance. Keep unresolved work in its record.
  Link code, project documentation and external records at their existing locations. Preserve
  the contents of archived sources.
