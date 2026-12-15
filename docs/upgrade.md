# Review or upgrade a Flightdeck workspace

[中文指南](upgrade.zh.md) · [Format guide](format.md)

After installing the plugin, start a new host session in the intended project. Installation
does not edit project workspaces. Choose the scope in your request.

> Use Flightdeck to review this desk read-only. Can a new session resume the selected Work?
> Report broken links, missing evidence and the current package marker.

> Upgrade this project's Flightdeck workspace. Preserve goals, history, review requirements,
> evidence and existing paths. Repair only necessary navigation and ignore rules. Verify
> recovery and report the old and new versions. Leave Work actions and Git writes alone.

Ask separately to continue a Work if you also want execution.

## Inspect the current desk

1. Read the entry, relevant repository instructions and live Git state. Check that
   `/flightdeck/` is ignored and untracked. Preserve local files and seek authorization
   before changing tracked status.
2. During maintenance, compare the line under the Deck title with the loaded host manifest's
   full version, including build metadata. Standalone installs use `metadata.version`.
   A missing marker means unknown. A match does not prove the links still work.
3. Trace Focus and the shared Work overview to the actual records. Identify goals,
   constraints, decisions, acceptance and evidence from the contents. Keep uncertain
   material where it is. Resolve any consequential ambiguity before an irreversible edit.

## Repair only the gaps

- Use `flightdeck/deck.md` as the entry. Preserve Focus choices and stable links.
  Ensure `work/index.md` reaches each record by purpose. A direct link to `<id>/work.md`
  is sufficient. Keep existing useful overviews. A short repository pointer can link the
  installed skill and Deck while preserving project-specific instructions.
- If an old index holds execution state, preserve that content in the owning `work.md`
  when separating it from navigation. Fix affected relative links and heading fragments.
  Never infer an outcome, create missing plans from guesses or close historical records.
- Keep meaningful Context, Plan, Slices, knowledge and supporting material. Do not create
  a folder index for each directory. A single linked topic can stand alone. Keep existing
  review requirements and useful version-specific practices. An upgrade supplies no
  new verification date for earlier advice.
- Check the actual target of a stale citation. When the historical target is gone, preserve
  the original path and context in prose. Never redirect it to unrelated current code.
  Leave snapshots intact and link to them from the owning page.

## Verify before recording a version

From a fresh session, identify the selected Work, acceptance, actual progress and executable
Next from the entry and necessary links. Check changed navigation, overview coverage,
unrelated Focus entries and the privacy boundary. A read-only rehearsal can establish the
next step without executing it.

Only after a successful authorized upgrade, write `Flightdeck version: <full-version>`
below the Deck title. Report the old and new markers, repairs, checks and any remaining gaps.
Read-only reviews, incomplete upgrades, normal starts in existing desks, recovery and saves
leave the marker unchanged. Repeating a successful review should leave aligned files alone.
