# Flightdeck

[中文说明](README.zh.md)

Flightdeck saves a project's goals, progress and next steps in local Markdown files.
Open a new session and ask to continue a task by name. The agent checks the files against
the saved goal and picks up where you left off. Codex and Claude Code share the same skill.

## Flightdeck 3.1 with GPT-6.3 Astra

Tested with **GPT-6.3 Astra** in Codex CLI 0.178.0. After [installing Flightdeck](#local-use)
and adding the repository pointer, run `codex --model gpt-6.3-astra` in your project.
Try these requests in separate sessions.

1. **Save a goal.** “Use Flightdeck to remember the CSV export task. Export only orders
   visible after filtering. Save for today without changing the code.”
2. **Check progress.** “Where does CSV export stand? Read only.” Codex checks the recorded
   evidence and current files. It leaves tests, files and Focus untouched.
3. **Resume.** “Continue CSV export.” Codex checks the original filter requirement,
   finishes the work within your scope and runs the required checks.

**Next** tells Codex where to resume. To stop earlier, say “Only check the CSV headers
and stop.” If one part needs your input, Codex can finish independent work and record
what is missing. On the next run it checks whether the input has arrived.

## Start small

Handle short tasks directly. When a goal needs to survive a session, ask Flightdeck to
remember it. The first handoff creates three files in the local, Git-ignored workspace.

```text
flightdeck/
  deck.md                   # Focus shortcuts and project links
  work/
    index.md                # all Work by purpose
    release-notes/work.md   # one record for this goal
```

Each additional simple goal needs just one `work.md`. Record the outcome and how to check
it in **Goal**, the state in **Status**, evidence or blockers in **Current** and one
action in **Next**. Compare the [single record](examples/deck/flightdeck/work/release-notes/work.md)
with the [CSV export](examples/deck/flightdeck/work/add-csv-export/work.md) in the same
[example workspace](examples/deck/README.md).

## What to ask

| Prompt | What happens |
| --- | --- |
| “Use Flightdeck to start CSV export. Downloads must respect the visible filters.” | Reuse a matching Work or record the new goal, add it to Focus and the overview, then begin. |
| “What’s still open?” | List unfinished work from the shared overview and records, including tasks outside Focus. |
| “Save for today.” | Record progress and the next action, keep Focus and stop. |
| “Put export aside and continue release notes.” | Remove just the export shortcut and resume release notes in Focus. Export stays open. |
| “Let me review the final copy before closing.” | Keep the Work open for that decision even after other checks pass. |
| “Cancel export because the endpoint is being retired.” | Record the reason and retain the files for future reference. |

A new session follows a named goal or the sole Focus. If several choices fit, it asks once.
Focus can include several Work. When sessions actually run in parallel, give each one a clear
scope. Each operator checks overlapping responsibilities and preserves others' edits.

Delivery becomes `Finished` once the whole goal and required checks are verified. A failed
check, missing evidence or pending required review keeps it `Open`. Deliberate cancellation
or replacement of an unmet goal yields `Stopped`. Both terminal states keep the outcome in
the record, set Next to `None` and remove just that shortcut. Saving and finishing leave
Git operations and publication under your control. Changing the requested outcome
requires your agreement.

## When the task grows

- In Codex, optional [Persistent mode](https://learn.chatgpt.com/docs/long-running-work)
  lets a session work through multiple stages or wait for input. Flightdeck keeps the
  handoff for another session. Saving a Work never starts a background job or enables a mode.
- Link a `plan.md` for meaningful ordering, dependencies and acceptance. Put extensive stable
  background in `context.md`. A stage with its own handoff can have a Slice. When the route is
  unclear, record the decision to investigate and what evidence would settle it.
- Use `knowledge/` for verified practices, `troubleshooting/` for resolved failures and
  `references/` for shared evidence. Check old remedies against the current environment.
  Link relevant pages directly. Add a folder overview when readers need help choosing.
- Keep project docs, code and external records at their authoritative locations. Link them
  from Work. Publish only synthetic examples outside the private workspace.

## Local use

**Updating an older clone of this repository?** Back up any personal records in its
root `flightdeck/` directory before pulling 3.1. Git removes the previously tracked
workspace files during the update. Installing the plugin leaves desks in other projects alone.

With this repository registered as the Codex marketplace `flightdeck-local`, run

```text
codex plugin add flightdeck@flightdeck-local
```

For Claude Code development, load the same package from the repository root.

```text
claude --plugin-dir plugins/flightdeck
```

Start a new session after installation. Existing desks change only on request. The version
below the Deck title records creation or the last verified upgrade. Normal recovery and
saves leave it alone.

To use short requests like “save for today”, include the [project pointer](plugins/flightdeck/skills/flightdeck/references/navigation.md#repository-entry)
in your repository instructions if it isn't already covered. Without a pointer, name Flightdeck
in the request. In Codex CLI you can select it with `$flightdeck`.

## Further reading

- [Format and writing guide](docs/format.md)
- [Review or upgrade a workspace](docs/upgrade.md)
- [Architecture decisions](docs/adr/)
- [Contributing](.github/CONTRIBUTING.md) and [security](.github/SECURITY.md)
- [MIT license](LICENSE)
