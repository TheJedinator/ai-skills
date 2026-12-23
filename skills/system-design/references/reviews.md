# Review briefs

Fill in the paths and write the brief to `reviews/`. Give the reviewer the files, not your opinion of them: a reviewer told what you expect tends to confirm it.

Every brief includes:

- Read-only, except its one report file. No other agents or outside services.
- Do not read superseded designs. List what is tabled and which decisions are settled. Report a contradiction or a safety problem with one, but do not reopen the choice.
- The stakes for this design, so the reviewer knows which failures matter most.
- Severity: `blocker` (built as written, it causes one of the harms named in the stakes, breaks existing behaviour or cannot work), `gap` (the builder would have to guess), `minor`.
- Each finding: section and short quote, a concrete failing example, evidence as `path:line`, the smallest fix, and whether it needs a decision or is a fact.
- "No findings" is a valid result. End with what was not checked.

## Design, first round

1. **Cold read, document only.** As the person building each item and writing each test, list every guess. Look for places that disagree, rules that cannot all hold, races, states with no way in or out, undefined terms, and parts that no requirement needs. Recompute every example. Save these findings before opening the code.
2. **Against the code.** Check every claim about how things work today. Find existing code that would break and is not mentioned.
3. **Verdict:** can tickets be written from this today?

## Design, later rounds

Each earlier finding: `fixed`, `partly fixed` with what is left, or `not fixed`. Test the claim that it is fixed. Name the ones the author rejected and why, so the reviewer can object. Then new problems caused by the changes. Narrow the scope each round to what changed.

## Tickets

The builder will have the ticket and the code, **not** the design. For each ticket:

1. Plan the change from the ticket and the code alone. List every guess, and every name that does not exist or work as described.
2. Compare with the design: contradictions, and requirements that no ticket covers.
3. Does it fit one reviewable pull request, or the ones it lists?
4. Do the tickets it is blocked by deliver what it needs? Does any test need a later ticket?

Verdict for each: `ready`, `ready after small fixes` or `not ready`.
