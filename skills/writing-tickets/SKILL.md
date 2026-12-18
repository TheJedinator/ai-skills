---
name: writing-tickets
description: Writes and reviews software tickets that a human or an AI coding agent can pick up with no other context — right-sized, testable, complete. Use when the user asks to write, draft, file, tighten, fix, or review a ticket, issue, user story, bug report, or task; when turning a rough request or conversation into a tracker issue; or when making an existing ticket clearer for an implementer or agent.
---

# Writing Tickets

A ticket is a handoff artifact. The implementer — a person or a coding agent — was not in the conversation that produced it. It must state the problem, the outcome, how to verify it, and what to leave alone, in as few words as carry that. Size it so the work lands as one reviewable change.

## Writing a ticket

### 1. Gather the facts

Read the conversation, spec, linked issues and relevant code first. Ask the user only about facts that change the scope or a pass/fail criterion. Record non-blocking gaps as explicit **Open questions** or **Assumptions** in the ticket; do not fill them with guesses.

When the approach is already decided, record it under Constraints. Otherwise state the problem and leave the approach to the implementer — a pre-decided solution hides the requirement it is meant to satisfy.

### 2. Size it

One ticket is one reviewable change: one PR, one focused session, roughly 100–400 changed lines. If the expected change is bigger, split before writing:

- **Vertical slices**: each split cuts a narrow, complete path through the layers (schema, API, UI, tests) that is demoable or verifiable on its own. Horizontal tickets (a UI ticket, an API ticket, a migration ticket) cannot be accepted until the others land.
- **Wide mechanical refactors**: expand (add the new form beside the old), migrate in batches, contract (remove the old form). Each step is its own ticket.
- **Spikes**: time-boxed research to answer a question. The acceptance criteria are the questions to answer, not shipped behaviour.

Record each ticket's **blocked by** edges — the tickets that must land first. Prefer the tracker's native blocking links or parent/sub-issue hierarchy over prose that goes stale. Unblocked slices can run in parallel.

### 3. Write the ticket

Use this template, omitting sections that would be empty:

```markdown
# <Title: the observable problem or outcome, ~10 words>

## Why

<Current behaviour and why it fails, and the expected behaviour.>

## What to build

<The end-to-end behaviour this ticket delivers, from the user's perspective — not a layer-by-layer plan.>

## Acceptance criteria

- [ ] <Observable, pass/fail condition>
- [ ] <Edge case or threshold>

## Constraints

<Patterns to reuse, "do not change" boundaries, and pointers to the likely entry point, symbol or canonical example when known.>

## Verification

<Command(s) or check to run and the expected result. Ask the implementer to report the output.>

## Out of scope

<What this ticket will not do.>

## Blocked by

<Links to the blocking tickets. Omit if none.>
```

For a **bug**, `Why` carries the evidence: steps to reproduce, expected vs actual, environment and version, logs or a minimal example. A failing test is the strongest form of the report.

Write the title, problem and acceptance criteria so they read without the conversation. Use concrete verbs and thresholds: "improve", "support" and "handle" cannot pass or fail.

### 4. Check readiness

Confirm before handing over:

- **Valuable** — someone benefits from the change.
- **Small** — fits one PR and one session.
- **Testable** — every acceptance criterion is pass/fail, including the edge cases that matter.
- **Complete** — no blocking question is left open; assumptions and open questions are marked as such.
- **Ordered** — blocking edges are recorded.

Keep **acceptance criteria** (per ticket) separate from the **Definition of Done** (the team's standing quality bar: tests pass, reviewed, deployable). The DoD usually lives in repo or team docs; repeat only the non-obvious parts in the ticket. A **Definition of Ready** is the same checklist above used as a start gate — if the ticket fails it, refine or split it before assigning.

## Reviewing an existing ticket

Read it as the implementer would, with no conversation history. Check it against the template and sizing above, then return the rewritten ticket plus a short list of what was missing or ambiguous. If a gap needs a human decision (scope, priority, a product trade-off), ask or list it as an open question instead of inventing an answer.

## Agent-ready tickets

Agent tickets need the same content as human tickets, with less left implicit:

- **Self-contained** — the agent was not in the room. State context, versions and links, not "as discussed".
- **Runnable verification** — give a command or check that comes back pass or fail, and require the command and its output (or a screenshot) in the result.
- **Explicit boundaries** — state what must not change, and which existing pattern to reuse.
- **Pointers that do not rot** — name the likely entry point, symbol or canonical example. Avoid line numbers and pasted code; copies go stale and irrelevant files mislead.
- **Durable conventions live outside the ticket** — build/test commands, style, and repo rules belong in `AGENTS.md`, `CLAUDE.md` or `.github/copilot-instructions.md`. Link to them instead of repeating them in every ticket.
- **Autonomy bounds** — say what the implementer may decide alone and what needs a question.

## Anti-patterns

- **Solution in disguise**: no stated problem, so no one can test fitness. State the problem; put a decided approach under Constraints.
- **Horizontal layers**: nothing verifiable until several tickets land. Slice vertically.
- **Vague acceptance**: "works well", "handles errors". Replace with observable outcomes and thresholds.
- **Bug with no repro**: the implementer cannot watch it fail. Add steps, expected vs actual, environment.
- **Oversized epic as one ticket**: too large to review or finish in one session. Split it.
- **Bundled unrelated changes**: a cleanup riding along with behaviour. One concern per ticket.
- **Missing out-of-scope**: "while we're here" creep. List the no-gos.
- **Over-prescriptive recipe**: file-by-file steps and copied snippets tied to line numbers. Name the outcome and a pointer.
- **Stale backlog**: unattended tickets rot. Re-triage, re-pitch or close tickets that no longer matter.

## Example

```markdown
# New users with expired invite links see a blank signup page

## Why

Opening an invite link older than 7 days renders an empty `/signup` page instead of an error. Repro: create an invite, wait past expiry, open the link. Expected: an "invite expired" message with a way to request a new invite. Actual: blank page, console error `GET /api/invites/<id> 410`.

## What to build

An expired invite link shows an expired-invite state and lets the visitor request a fresh invite by email.

## Acceptance criteria

- [ ] Opening an expired invite renders the expired state with a "request a new invite" action.
- [ ] Submitting the form sends one email and shows a confirmation message.
- [ ] A revoked invite shows the same expired state.
- [ ] A valid invite still opens the signup form unchanged.

## Constraints

Reuse the existing `ErrorPanel` and `useInvite` hook. Do not modify invite creation or acceptance logic.

## Verification

`pnpm test signup` and `pnpm test:e2e invite-expiry` pass; report both outputs.

## Out of scope

Changing invite expiry duration; admin UI for revoking invites.
```
