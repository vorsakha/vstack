---
name: self-check
description: Use when checking a code change for unneeded complexity, readability, or the user's coding rules.
disable-model-invocation: true
---

# Self-check

Check the full diff, including untracked files, against what was asked and the
user's and project's written rules. Report only, unless fixes are authorized.

Binding means the user's words and a ticket's expected behavior and acceptance
criteria. Suggested solutions and care notes are not requirements, even when
they name a design.

## Simplicity

Each addition needs a requirement or evidence: real data, an existing caller, a
written contract or a measurement. Flag:

- guards for input the system can't produce today;
- infrastructure nobody asked for or measured, such as queues, tables, polling,
  caches, locks, retries or flags;
- single-use helpers, wrappers and interfaces, unused options, seams for later;
- extras no requirement asks for, and new code duplicating existing code.

## Readability

- A blank line between functions and between logical phases, none inside one
  tight operation.
- No `if`/`else if` chains or long chained conditions: use early returns, a
  `match` or named conditions.
- No nested ternaries or dense one-liners, braces always, no `else` after a
  `return`.
- Clear names, and no comments that restate the code.

The formatter and project conventions win. Fix with the smallest edit, never a
new abstraction. Check added tests with the `test-audit` authoring gate.

## Report

List findings with `file:line`, the missing evidence or broken rule, and the
smallest fix, tagged `remove`, `simplify`, `extra`, `readability` or `test`.
End with **lean**, **mostly lean** or **overbuilt**. If the change is clean, say
so; don't invent findings.
