# ADR-0004 — A general program model, with the plan and the log kept apart

**Status:** Accepted · 2026-12-14

## Context
The tracker began as one fixed five-week block in a spreadsheet. Version 1 includes a program builder, so the model cannot assume that block. Accessories could have been a checklist; they are logged per set instead, the same as main lifts.

## Decision
Programs, weeks, days, lifts and slots describe what is planned. Sessions and logged sets describe what was done, and point at the slot they fulfil. Target weights are computed from assumed maxes and the RPE chart, never stored. The current block ships as seed data built from the same model the builder writes. One logged-set shape serves every role.

## Consequences
More entities and more navigation than a hard-coded block would need, before the first set can be logged. Editing a program that already has sessions needs a rule (decided when the builder is built). Logging accessories per set makes a session longer to enter, so the entry screen has to be fast.
