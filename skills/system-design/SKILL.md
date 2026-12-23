---
name: system-design
description: Take a system design from a rough idea, a set of requirements or someone's stale design to a reviewed document and buildable tickets, with the user making the decisions. Use when the user wants to design a feature or system that spans several parts, write or rewrite a design doc or technical spec, take over or tighten an existing design, or asks whether a design is ready to build or to write tickets from.
---

# System design

You own the facts, the failure cases and the consistency of the document. The user owns scope, product rules and the final call. Most rework in a design comes from assumptions nobody chose and scope settled late, so the early steps carry the weight.

## Size it first

Name the **stakes**: what is costly or impossible to put right in this domain if the design is wrong. It could be lost data, a privacy leak, downtime, a safety risk, money, or a broken contract with another team. The stakes decide how much process the work needs, and which failures to walk hardest.

| The change | Do |
|---|---|
| One component, low stakes, easy to undo | Steps 1 to 4 in one short pass. One page, no outside review |
| Several components, high stakes, something others depend on, or hard to undo | Every step |

Tell the user which one you picked and why. Join at the step the work has reached: an existing design still gets steps 1 to 3, because they find what it took for granted.

Keep the files in the project's plan location: `design.md`, `decisions.md`, `reviews/`, `tickets/`.

## 1. Frame

Write down the goal, the stakes, what is out of scope, what has been retired, the terms, and every open decision with **who can make it**.

- **Sort the sources.** Requirements, today's code and the user's decisions are inputs. An older design or ticket is a checklist for gaps. Its tables, states and names are **carry-over** until a requirement or the code justifies each one. Carry-over survives renaming, so test the concept, not the word.
- **For each open decision, ask: can we build without it?** If yes, table it now: keep what is known, mark it tabled, and design so it can be added later. If no, it is the first question for the user.
- Use the words the user and the code already use. A term you coin needs the user's agreement.

**Done when** every open decision has an owner and is either next to be asked or tabled, and every carried-over concept is justified or dropped.

## 2. Discover

Find the facts before asking the user anything the code or data can answer.

- **What exists.** For each thing the design would add (job, table, check, lock, screen), search for one that already does it. Extend it, or say why not.
- **How it fails.** For each dependency the design relies on (flag service, permissions, queue, lock, other team's API), read the library or caller to see what an outage, a timeout and a missing value return. A wrapper may turn an error into a normal-looking answer, and a safety switch built on it then fails open.
- **How often.** Before calling something urgent, rare or impossible, count it in production data if you have access.

Record each fact with where you found it. Mark what you could not check.

**Done when** each new part has a "nothing existing does this" note, and each dependency has a known failure behaviour.

## 3. Walk the flows

Take one concrete case with real numbers and walk it through the actual code, step by step. Then walk it again for each way it can go wrong. Read [`references/flows.md`](references/flows.md) for the list.

Walk before choosing tables or interfaces. A column exists because a flow writes it and a flow reads it.

**Done when** every flow in the list has an outcome, a decision to ask for, or a reason it does not apply.

## 4. Decide

Run the `grilling` skill for the questions left. Give each one:

- one concrete example with values, and what happens to that person or record under each option
- your recommendation and its reason

> Two people edit the same page offline, and both reconnect. Does the last save win, or do we keep both and ask? I recommend keeping both, because a silent overwrite loses work nobody can get back.

Log each answer in `decisions.md` as a numbered line: the decision, the reason, the date. Read the log before each round. Reopen a settled decision only with new evidence, and say what changed. When the user corrects you, look for the general rule in the correction and apply it everywhere.

**Done when** nothing left to decide blocks the build.

## 5. Write

One document that a new engineer can build from with nothing else open: no links needed to understand it, and no mention of the conversation. It covers what we build, terms, rules, data model with a writer and reader for each field, flows with worked numbers, failure and recovery, interfaces and errors, existing code that must change, rollout and how to stop it, checks, acceptance tests, build order, and what is still open.

Keep tabled work in the document, marked as tabled. Archive the earlier version before a large rewrite.

**Done when** every requirement maps to a section, a ticket or a recorded decision, and every worked example adds up.

## 6. Review

Have a fresh agent with no stake in the design review it: a different model if the user has named one. Read [`references/reviews.md`](references/reviews.md) for the brief.

A finding is evidence, not an instruction. Check each against the code before changing the document. Reviewers miss things and sometimes propose more than is needed, so look for a smaller fix. Then send back only what changed, and repeat.

**Done when** a round returns no blocker, and you have checked every finding.

## 7. Ticket

Write local drafts with the `writing-tickets` skill. A ticket carries everything its builder needs, since they will not have the design. Then have a fresh agent plan each one from the ticket and the code alone, using the ticket brief in `references/reviews.md`. This finds problems a design review cannot: work in an impossible order, tests that need a later ticket, and pull requests that are too large.

Check the dependencies with a script: no cycles, nothing missing.

**Done when** each ticket is `ready`, and those rewritten after the review have been checked again or are reported as unchecked.

## 8. Publish

Publish to the tracker after the user has read the tickets and agreed. An automated builder may pick up a ticket as soon as it appears, so an early one gets built from the wrong text.

Tell the user what can start now, what waits for whom, and what nobody has verified. The design is reviewed, not proven. Fold what the first few tickets teach back into it.
