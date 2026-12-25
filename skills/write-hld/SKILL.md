---
name: write-hld
description: Write a High-Level Design (HLD) a tech lead or PO can decide on in 5–10 minutes — what is broken, how it is fixed, what it costs, what is still theirs to decide — with implementation detail kept out. Use when the user asks for an HLD, high-level design, design doc, or "viết HLD".
---

# Writing an HLD — design for the reviewer, not the code reader

An HLD lets a tech lead or PO decide quickly. Implementation detail belongs in the PR, not here.

## Level
- Components (service, job, table, topic, vendor), data and states, behavior per case.
- **No** function/class/method names, no line numbers.
- Table, column, and config names are fine — they are data and contracts between teams.

## How to write
- **Start from what the user sees** ("B sees payment failed though the bill was paid"), not from code.
- **Diagrams show the system**: a component diagram (who calls whom, who writes where) or a state
  diagram (what event moves a row between states). Never a chain of method calls.
- **One idea per section, conclusion first.** Tables compare cases or options; they never list every
  column of a query.
- **Open questions get their own section.** Never bury a decision the reader must make in a footnote.

## Default outline (~2 pages)
1. Problem
2. Goals / out of scope
3. Solution (2–3 sentences + 1 diagram)
4. Behavior per case (before/after table)
5. Impact (data, external-call volume, DB load, operations)
6. Risks and trade-offs
7. Decisions needed (each option: pros, cons, does it touch money/critical flows)

"Alternatives considered" only when the user asks — written from the system's point of view.

## Keep out (put in the PR)
SQL text, column-by-column change lists, retry/config key tables, test names, file paths.
