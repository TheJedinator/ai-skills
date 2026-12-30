---
name: red-team-review
description: "Adversarial review of a change by a fresh reviewer on a different model than the one that wrote it. Use before pushing PR-bound work in a project repo, when asked for a red-team review, or /red-team-review. Skip for a one-line change, a strict refactor, or solo repos such as dotfiles, ai-skills and herdr-mods."
---

# Red-team review

A second agent tries to break the change before a human sees it. It runs in a fresh session on a model other than the one that wrote the code, so shared blind spots do not pass. It reports findings; it does not edit code.

## Skip when

- The change is one line.
- It is a strict refactor: no behaviour change, no new code.
- The repo is solo work (dotfiles, ai-skills, herdr-mods) unless the user asks.

Otherwise run it before `git push` in a project repo, and before saying a ticket is done.

## 1. Fix the scope

- Default range: commits ahead of the default branch plus uncommitted changes. Run `git fetch`, get the base with `git merge-base origin/HEAD HEAD` (if `origin/HEAD` is missing, run `git remote set-head origin -a` or use `origin/main`), diff against it, and list untracked files with `git status`. If the user names a commit, branch, or PR, use that instead.
- Write down the intent in two or three sentences: the ticket or user request, plus decisions the user made that the diff does not show. The reviewer needs this to tell a deliberate choice from a mistake.
- If the diff is empty, stop.

## 2. Pick a model that did not write it

Use the strongest available model that is not the model that wrote the change. If the strongest model wrote the change, use the next strongest model from a different provider or family. Do not fall back to the writer's model. If no other model is reachable, say so and run the review anyway on the writer's model, marked as not independent.

## 3. Start a fresh reviewer

Never review the change inline, and never pass this session's history. The reviewer gets the scope and intent from step 1, the repo path, and the brief in `reviewer.md` beside this file. Read `reviewer.md` and paste its text into the prompt, or give the reviewer its path.

Dispatch by what the harness offers:

- Model-selectable subagent (for example the Yukon `subagent` tool with its `model` field): use it with the model from step 2.
- Herdr (`$HC_TERMINAL_ID` is set): read the `herdr` skill and start a worker on the model from step 2. Leave the user's window focus alone.
- Otherwise start a headless session with an explicit model and a short prompt that points at the brief, for example `opencode run -m <provider/model> "Read <skill-path>/reviewer.md and follow it. Repo: <repo>. Scope: <range>. Intent: <intent>."` or the same prompt with `claude -p --model <model>`. Do not paste the brief into a double-quoted shell argument; it contains backticks and quotes. Point at the file or use a quoted heredoc.

Tell the user which model and session ran the review.

## 4. Decide on the findings

- Fix every Must fix.
- Fix every Should fix, or give the user a one-line reason for each one you leave.
- Leave Nice to have unless the fix is trivial.
- If a fix changes logic, rerun the review once on the updated diff.
- Push, or report the ticket done, only after the Must fix findings are settled.

Report in the final reply: the reviewer model, the verdict, what you fixed, and what you deferred.
