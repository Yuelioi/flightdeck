# Two ways to resume from the same Deck

Open the [Deck](flightdeck/deck.md). These are synthetic handoffs. The application and release
draft are outside this example.

- **“Continue release notes.”** Follow the [Work overview](flightdeck/work/index.md) directly
  to the [record](flightdeck/work/release-notes/work.md). It includes the acceptance check
  and next action. Resume execution by restoring its shortcut alongside CSV export. A read-only
  question about the draft leaves Focus unchanged.
- **“Continue from Focus.”** The sole shortcut selects [CSV export](flightdeck/work/add-csv-export/work.md).
  The [Plan](flightdeck/work/add-csv-export/plan.md) owns acceptance and the
  [Context](flightdeck/work/add-csv-export/context.md) explains authorization and memory limits.
  The [handler Slice](flightdeck/work/add-csv-export/slices/03-add-streaming-handler.md) links
  the response contract. The Work links the applicable CSV safety topic directly. Check the
  actual implementation and tests before repeating any step. After the handler, continue
  with integration coverage and documentation unless the user limited the request.

If the large export fixture is unavailable, finish the independent checks and documentation.
Record the missing fixture, the command that failed and when to retry it in Current. Keep
the streaming requirement open. A smaller test alone cannot establish memory usage at scale.

Once the full goal is verified, record the evidence, set Status to `Finished` and Next to
`None`, and remove only its Focus shortcut. A passing handler test alone leaves the rest of
the CSV plan outstanding. Neither change affects the purpose summaries.
