---
name: self-review
description: Author's own check of the change you just wrote, before committing it — line-by-line re-read plus three tables (data from outside and nullability, error paths, weakened checks). Use before saying "done" or committing a nontrivial change, or when the user asks to "self review" / "re-check your diff". Not for reviewing a branch, a PR, or someone else's code — use the code-review skill for that.
---

# Self-review before shipping

Dumb mistakes come from writing off memory and never re-reading. A change you have not re-read is
not finished. Before committing nontrivial code, do a line-by-line pass of your own diff, then write
the three tables below (in the commit body or DEVLOG).

## Line-by-line pass
- Does every token do real work? (no no-ops, redundant wrapping/casts, leftover copy-paste)
- Does anything lose data, swallow an error, or change behavior beyond what was asked?
- Would I approve this diff in someone else's PR?

## Three tables

**A. Data from outside** — every value the diff reads from outside the process (DB, queue/event,
HTTP/API, config, user input, file):
- Real nullability/optionality from the source (schema/DTO/response), not "never null in practice".
- An explicit decision for null / empty / duplicate / out-of-range.
- A test that exercises the risky case.

**B. Error paths** — every new or changed error, traced to the **outermost boundary** that handles it
(global handler, consumer, job, request boundary):
- Exactly one log per path, with the exception/cause attached.
- No sensitive or personal data in any new/changed log line (check log-prefix helpers and free-text fields).

**C. Weakened checks** — every widened type, unverified cast, or removed/loosened validation:
- Name which check is lost.
- Name where it is re-established (or flag that it isn't).

## Rules
- Open the declaration before writing a line that touches something you didn't just read: confirm
  real type, nullability, and units (currency, seconds vs millis).
- Moved or inherited code in the diff counts as new code — review it too. Same for a reviewer's
  suggested fix before applying it.
- A row that breaks a rule on purpose is a **question for the user before committing**, not a decision
  silently written into the commit body.
- Language-agnostic: adapt A/B/C to the stack, keep the intent.
