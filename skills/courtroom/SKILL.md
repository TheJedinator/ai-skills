---
name: courtroom
description: Run an adversarial decision review when the user asks for a courtroom, opposing advocates, or a neutral judge to hear competing options. Use a fresh hearing when an option or its evidence changes. An ordinary design comparison or code review does not need a court.
---

# Courtroom

Act as clerk. Two independent advocates argue the strongest case for their assigned option. A third worker judges the evidence. The human owns the decision; a verdict does not approve a rollout, supersede an ADR or authorize implementation.

## Seat the court

1. State the question narrowly: which options, which version of each, what decision is due, and what is out of scope? Give both sides the same requirements, source revisions, exhibits and standard of proof. Separate a hard requirement from a desirable property. If a preference could decide the case, let the judge give a conditional ruling rather than guessing it.
2. Create a new docket in the project’s plan location. Assign each filing one writer. For a rehearing, keep the old docket intact, pin the changed option or new exhibit, and seat fresh workers. The earlier ruling is not precedent.
3. Launch both advocates in parallel, plus a neutral judge instructed to prepare but not rule. Use the same model and reasoning effort for both advocates unless the user specifies otherwise. Respect the requested judge and fallback order. With Herdr, read the `herdr` skill for terminal operations; give the user the addresses without moving focus. Verify each worker actually responds on the intended model: a catalogue match, terminal ID or model label alone does not prove credentials work. Use only an authorised fallback; if a required seat cannot be filled, report it instead of playing that role yourself.

## Hear the case

| Round | Clerk releases | Each worker files |
|---|---|---|
| Openings | The common exhibits and each advocate’s assigned position. Do not serve an opponent’s opening until both have filed. | `a-opening.md`, `b-opening.md`: strongest difference that matters to the decision, evidence for it, a real cost of their own option, and one concrete cross-question. |
| Rebuttals | The opposing opening to each advocate, in parallel. | `a-rebuttal.md`, `b-rebuttal.md`: answer the question directly, address the opponent’s strongest point, narrow or withdraw an overclaim, and say what evidence would change the recommendation. “Not demonstrated” is a valid answer. |
| Judgment | All four final filings and the underlying exhibits to the judge. | `verdict.md`: a recommendation now or a precise reason to withhold one, the decisive trade-off, strongest surviving objection, and what would reverse the ruling. Separate choosing a direction from clearing it for use. |

Give comparable space to both sides. Ask for paths and exact references, not speeches. Prefer one counterexample with an observable outcome to a list of hypothetical risks. If a claim rests on a test, name what ran, what the test assumed and which real caller or failure it bypassed. A passing fixture and a proposed recovery procedure have different evidentiary weight. Apply that distinction equally to both sides.

A worker’s notification is not a filing. Open the file before serving it. If a final filing changes, identify the amendment to the judge; give the other side a chance to respond when it introduces a new material claim. Close the record only when both sides have had that opportunity. The clerk may verify a disputed fact against the pinned source, but must share any new decisive evidence with both sides, not brief the judge privately for one of them.

## Deliver the ruling

Read the written verdict. Check its decisive factual claim against the exhibit it cites. For an unresolved risk, require the smallest test that distinguishes the options, who owns it, an observable pass/fail result and the decision that follows. A tie is preferable to a winner based on unmeasured cost or an untested fallback.

Lead with the verdict and why the losing option lost. Link the docket and keep the minority case that could reverse the result. Identify what was actually tested and what was not. Preserve the filings; close only the worker terminals you started after accepting their work.
