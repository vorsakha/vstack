---
name: do
description: Use when the user asks to implement a task, feature, idea, or ticket end to end, such as `/do PROJ-123` or `/do add sidebar shortcuts`.
disable-model-invocation: true
---

# Do

Take a request from spec or idea to a verified, reviewed change the user can
ship without steering. Explicit requirements outrank existing patterns, which
outrank generic conventions.

When a skill this workflow tells you to run is unavailable, stop and tell the
user instead of substituting your own version of it.

## 1. Brief

Gather the spec and codebase context before coding:

- **When a ticket, issue, or doc exists:** finish this reading before planning
  or opening code. Keep issue trackers read-only.
  - **Ticket:** description, all comments, attachments, subtasks, and linked
    docs and PRs. Comments can amend the description.
  - **Parent and epic:** description and comments, up to the epic.
  - **Siblings:** the description and status of every ticket under the same
    parent. Read comments and PRs only for those touching the same behavior,
    data, or screens.
  - **Linked tickets:** description and comments, in any project.

  Stop there: do not follow links found in the epic, siblings, or linked
  tickets unless this ticket depends on them. In Jira, use the `evidence` view
  to get links, fetch comments separately, and list siblings with
  `parent = <KEY>`, following pagination. If the ticket, parent, or epic cannot
  be read, stop and tell the user.
- **Codebase context:** use `scan` when the area is unfamiliar to learn
  structure, callers, history, and expected checks.
- **When starting from an idea or prompt:** ground scope in the codebase. If
  the design itself is unsettled, suggest that the user run `/grill-me` first,
  or settle open decisions in step 2.

Write a short brief (for example `<slug>/brief.md` in scratch or thread storage
when available):

- **Context:** every ticket read, one line each: key, status, and what it
  changes for this work, or "no impact". Name anything missing or unreadable.
  Only this ticket sets Requirements; work owned by a sibling is a Non-goal.
- **Requirements:** numbered. Quote acceptance criteria verbatim when a written
  spec exists; otherwise state concrete, testable outcomes.
- **Non-goals:** what is explicitly left out or deferred.
- **Preserve:** existing behavior that must keep working. Remove behavior only
  when the request says so.
- **Decisions:** open details you settled, one line each, plus anything you,
  an advisor, or a reviewer added to the request. Name those additions as
  optional when the user approves the plan; never call them the user's.
- **Questions:** only those that pass step 2.

## 2. Ask once, only if needed

A question qualifies only when the spec, codebase, and history are silent (name
where you looked), the decision belongs to the user, and a wrong guess is
costly to undo. Send qualifying questions in one batch with a recommended
default before coding. Decide everything else, record it under Decisions, and
continue.

## 3. Implement

Limit the change to the requirements. Match nearby code for structure and
naming. When a local pattern conflicts with an explicit requirement, follow the
requirement.

Add guards only for inputs the contract or real data can produce, with evidence.
Add no hardening, locking, retries, or infrastructure the request does not ask
for unless correctness requires it.

Before verifying, run `self-check` on the full diff and apply its findings.
Keep an `extra` only with a reason, and list it under Extras in the report.

## 4. Verify

Get the project running. When a check needs sudo or local credentials, request
them through the host's secure secret prompt instead of skipping the check. Run
formatters, static analysis, and the tests required by the project or risk of
the change under enforced resource limits. Add tests for meaningful new
behavior following `test-audit`. Name anything that could not run and why, and
any result that rests on a stand-in for a real dependency, such as a mock or
emulator. For changes a user can see, capture before-and-after screenshots of
the affected flow with browser tools and include them in the report.

## 5. Review

Unless the user names others, spawn two independent read-only reviewers from
different model vendors using the host's delegation tools and routing guidance.
Give each the brief, the diff, the verification results, and the rule that
explicit requirements outrank local patterns. Ask each to tag every finding
with exactly one of:

- **spec:** misses, violates, or drifts from a Requirement or Preserve item;
  quote it.
- **bug:** fails on input this system can produce today; name that input and
  the evidence it occurs, such as real data, an existing caller, or a written
  contract.
- **preference:** breaks the user's or project's written rules; quote the rule.
- **speculative:** anything else, including races, hypothetical configurations,
  and future data without that evidence.

Also ask each for a verdict on three questions: Is the win meaningful? What is
the risk of shipping this exact diff now? Low risk means you would ship it with
no fix, extra test, or caveat; green checks alone do not make it low risk. Does
it add more complexity than it is worth?

Check every finding yourself. Apply `spec` and `preference` findings that quote
the item they break, and `bug` findings whose evidence you confirm; treat the
rest as `speculative`. Before editing, list each finding you will apply with
its tag, and leave out every finding that you or a reviewer tagged
`speculative` or called minor, harmless, or optional, even when the fix is
cheap. List those in one line as not applied. Ask the same reviewers to recheck
only when a fix changed behavior. Reviewers never edit.

## 6. Report

Follow the project's Git and PR instructions; do not stage, commit, push, or
open a PR unless asked. Keep the report short:

- A table mapping each requirement to files and tests.
- **Extras:** changes no requirement asks for, each with its reason. Aim for none.
- Each reviewer's win, risk, and complexity verdict.
- Decisions made, findings not applied, verification commands with real results,
  and anything still open.
