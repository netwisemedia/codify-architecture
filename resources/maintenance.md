# Phase 5 — Validation, recording, and keeping the system alive

## Validation checklist (run before claiming done)

1. The project's verification gate passes **with** the new contract check in
   it — and fails when you temporarily break the contract (rename a resource,
   run, restore). Test the alarm once.
2. Every link in the skill tree resolves (main file → resources, skill →
   evidence document, evidence document → skill).
3. The frontmatter parses and the description names the trigger activities.
4. Line budgets hold: main file ≤150 content lines, no file over ~500.
5. Someone who has never seen the project can answer, from the skill alone:
   what are the runtime boundaries, where does a feature's code belong, what
   must never break, and what do I run before saying "done".

## Record the change

Add an entry to the project's decision/change journal (or create the habit
with this entry) answering three questions: **why** this system exists, **what**
was built (the five artifacts and their paths), and **where to start if it's
wrong** — e.g. "for an orientation gap, start from the skill's resource
index; for an agent treating hardening as work, start from the quarantine
header". Sign it with author and date if the project signs documentation.

## Drift policy — write this INTO the generated skill

- **Code outranks the map.** When the map and the code disagree, the code is
  the truth and the map is a bug: fix the map in the same session you notice
  the disagreement, or at minimum mark the section stale with a date. Never
  "fix" code to match the map.
- **Update triggers.** The map must be updated in the same change that:
  adds/removes a runtime boundary or external service, adds an invariant
  (owner decision), moves a subsystem's home, changes the verification gate's
  commands, or changes state ownership of existing data. Routine feature work
  inside existing boundaries does not touch the map — that is what keeps it
  stable enough to trust.
- **Invariant changes need the owner.** An invariant carries provenance; only
  the person who owns the product decision retires or amends it, and the edit
  updates the provenance (who, when) rather than deleting the history.

## Periodic re-verification

On a significant milestone (major version, large migration, provider change)
or roughly twice a year, spot-check the skill against the code the way
Phase 1 re-verifies an old analysis: pick the load-bearing claims and confirm
each. If more than a handful fail, the evidence document is due for a fresh
dated revision — produce a new one and re-distill; do not patch a map whose
foundation moved.

## Growth discipline

- New knowledge goes into the **existing** resource for that subsystem; a new
  resource file is justified only by a genuinely new subsystem, and it must be
  added to the index AND the contract check in the same change.
- Resist turning the skill into a policy dump. Process rules (commit style,
  review etiquette) belong in the entry-point document; the skill stays an
  architecture map. The moment loading it feels expensive, agents will skim
  it, and a skimmed map is a dead map.
- When a replaced subsystem is kept for rollback, the map records BOTH paths
  and which switch selects them — archived-alive code that the map forgets is
  the first thing a future agent deletes as "dead code".
