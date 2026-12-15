# Navigation

`flightdeck/deck.md` is the single landing page. Focus links directly to the records most likely to be resumed. Keep it short. The shared [Work overview](../assets/work-index.md) provides a durable route to all Work, including those no longer in Focus. It links directly to `<id>/work.md`. Keep existing useful overview paths; never rewrite the whole catalog to change one entry.

## Keep only useful links

- A record can link straight to a Plan, Context, Slice or document. A small library can be a single linked page. A folder does not require an index.
- Add a [folder overview](../assets/folder-index.md) when readers would benefit from choosing among several topics or branches. Link it from a reachable parent. Use a purpose and a short description of when to follow each link.
- Keep mutable state, dates and outcomes in the owning record. Edits to evidence or progress do not cascade into parent summaries. Add or change a link for a new target, move or changed scope. Preserve unrelated entries.
- Use relative file links. For a move, check inbound links and fragments. A user-supplied archive or snapshot retains its original contents. Link the evidence from the owning document instead of adding navigation inside it.
- Never create empty shelves or placeholder entries. Do not delete populated records, real plans or old links solely to simplify layout.

## Repository entry

On authorized initialization or maintenance, keep `/flightdeck/` ignored at repository root. Respect existing ignore patterns and verify the private desk is untracked. Never untrack files without authorization. Do not replace a package-local or project-specific pointer with a second copy.

If no inherited or local instruction already covers recovery and an instruction edit is in scope, a short pointer is enough:

> Use the installed Flightdeck skill for long-running repository tasks, project knowledge, and requests to resume, save or wrap up work across sessions. Start recovery at `flightdeck/deck.md`. Skip standalone short tasks.
> Keep the desk local and ignored.

A read-only request never changes repository files.
