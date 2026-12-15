# Route specialist outputs

Use the owning Work as the document boundary for specialist methods that Flightdeck supports and
invokes. Do not create a second task store or handoff protocol.

- Keep stable constraints and decisions in the Work. Split out `context.md` if they need space.
- Put durable research and reference material useful across Work in root `references/`, linking
  it from the owning Work. Work-specific research, specifications, reviews and similar outputs
  may stay under optional `work/<id>/references/` with descriptive names. Keep either directory
  flat until real volume makes a subject subdirectory clearer.
- Capture the intended order and acceptance in the Work, or in `plan.md` for a larger effort. Link a Slice only when a stage needs its own recovery detail.
- Replace a separate handoff document with an ordinary Flightdeck save.
- Let execution skills modify source and any active Slice. Keep prototypes and required assets
  near their owning code when that is their authoritative location, and link them from the Work.
- Keep project-wide vocabulary in root `CONTEXT.md` and architectural decisions in `docs/adr/`.

Source changes, temporary files, external-system records, and outputs governed by an unsupported
third-party contract remain at their natural location and are linked without copying. When the
producer allows the caller to choose and the output is Work-scoped, route it into the owning Work.

After the specialist method returns, consolidate its durable result into the Work, Plan, current
Slice, context, or the appropriate References location according to those ownership rules, then apply save semantics.
Link the result once from the owning record. See [navigation](navigation.md) for substantial collections.
