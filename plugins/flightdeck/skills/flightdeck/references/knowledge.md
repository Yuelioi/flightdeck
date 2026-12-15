# Capture and maintain Knowledge

Use this reference when the user asks to summarize reusable lessons, save project guidance, or
update an existing topic. Most Knowledge remains plain guidance without dates or versions;
the version and verification sections below apply only when those concerns affect the topic.

## Capture reusable guidance

Look for an existing entry on the same topic before creating one. Inspect the source
evidence and verify claims in proportion to their risk. Update an existing matching topic when
appropriate; otherwise write a self-contained practice with its scope and useful source links.
Keep unverified findings and task-specific progress in the owning Work. Follow
[navigation.md](navigation.md) to keep the topic reachable.

If a change affects an active handoff, [save](save.md) the remaining action. Knowledge maintenance alone does not close a Work, start another, or authorize execution of unrelated steps.

## Preserve useful versions

State which object and behavior a practice applies to, including node/API version when relevant.
A product version is not a Knowledge document revision. Match actual task data or implementation;
a blueprint may contain nodes of different versions. Never assume the highest documented version
matches the target or that guidance for v2 also works for v3.

Keep small differences in one topic's version sections. Split materially different, independently
useful practices into ordinary files only when needed, such as `request-node-v1.md` and
`request-node-v2.md`. An ordinary `request-node.md` topic can explain shared meaning and link
those versions with short differences. If separate pages need an overview, link them by applicability using [navigation](navigation.md).

Each version must explain its use without reconstructing a chain of Git diffs.

Preserve directly readable older guidance valuable for legacy use, migration, or explanation,
even if that version is no longer actively developed. New behavior does not disprove guidance
for a different scope. Correct false guidance within its own scope; do not delete useful versions
merely because newer ones exist. Git supplements rather than replaces knowledge retrieval.

## Optional verification anchor

For important or change-sensitive guidance, use a short prose line with:

- last actual verification date;
- applicability scope: object/version, behavior, and useful implementation paths;
- the Git commit of the implementation actually verified, with repository identity when ambiguous.

For example (replace placeholders with real evidence):

```text
Verified 2026-09-20 for Request node v2 parameter/error handling in src/nodes/request/;
baseline: <repository and verified commit>.
```

Use a resolvable commit/link, preferably the full SHA. A routine wording edit does not advance the
date. Do not stamp HEAD if validation included uncommitted behavior: identify HEAD only as the
base, disclose the relevant uncommitted changes, and do not claim a committed verified snapshot.
If no reliable commit exists, say so; do not fabricate a hash or create a commit for this field.
Anchors are optional prose, not mandatory frontmatter, revision records, or a check log.

## Reuse and refresh

After selecting relevant Knowledge, compare its scope with the actual target. For a relevant
anchor or signs of drift, inspect scoped changes from the baseline, including uncommitted changes
and relevant dependencies, rather than scanning thousands of unrelated commits. A date helps
prioritize inspection but is neither proof of expiry nor proof of correctness. Unchanged scoped
files alone are not proof if their dependencies or external contracts changed.

If applicability still holds, use the guidance. If changes affect it, verify and update the
affected material. If age, broad changes, or an unavailable baseline make incremental review
unreliable, re-derive and rewrite guidance from current evidence, preserving useful other versions.
An unavailable baseline does not invalidate the whole library or block unrelated work.

Ask about target version only when repository/task evidence cannot resolve a consequential
difference. Keep unresolved conclusions in Work; distinguish unverified assumptions from checked
guidance. Update anchor date/scope/baseline only after actual verification, not ordinary reading.
