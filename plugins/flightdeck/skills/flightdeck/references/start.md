# Start durable work

Use Work for an independent outcome that needs a handoff, or when the user asks for a durable record. Check existing Focus or the Work overview for the same goal. A follow-up that belongs to an open Work stays there.

## First use

For a new workspace, create [deck.md](../assets/deck.md) and the [Work overview](../assets/work-index.md) together with the first Work. Use the loaded plugin manifest version, including build metadata, or the standalone skill's metadata version for a standalone install. Check the local ignore rule and [repository pointer](navigation.md). Respect write restrictions. Do not initialize an empty desk or change a marker in an existing desk during an ordinary start.

## One record first

Create `work/<stable-id>/work.md` from [the Work template](../assets/work.md). Name the outcome and observable acceptance, record constraints and current evidence, and give one executable next step. Use `Open`. Do not invent completed work or add a review gate. Link the record directly from Focus and `work/index.md`. Preserve other entries unless the user explicitly puts a Work aside.

Expand only what would otherwise make recovery harder.

- A significant sequence or dependency belongs in a [Plan](../assets/plan.md). Link it from the record and keep its acceptance conditions in one place.
- Lengthy stable background can live in [Context](../assets/context.md). Keep immediate constraints visible in the Work.
- A stage needing independent execution detail may use a [Slice](../assets/slice.md). Link it from the Work or Plan and point Next at the active stage. Put current evidence in the Slice, the overall outcome in the Work.
- Use [navigation](navigation.md) if branching needs an overview. Do not create empty folders or a duplicate index beside `work.md`.

Verify that the next operator can reach the record and identify what to do. Continue the authorized task.
