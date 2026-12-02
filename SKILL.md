---
name: codify-architecture
description: Turn deep codebase knowledge into a mandatory, progressive-disclosure architecture-orientation system that AI agents must read before touching feature code. Use when asked to create an architecture map or onboarding for AI agents, convert an architecture review/audit/analysis into agent instructions, document system boundaries and invariants so agents stop breaking them, quarantine refactor recommendations so agents don't treat them as a roadmap, or set up and maintain a project's "read this before coding" system. Technology-agnostic — works in any language, framework, or repository.
---

# Codify architecture — build an agent orientation system

You are building a system with five artifacts, each with one job:

| # | Artifact | Job | Lives where |
|---|----------|-----|-------------|
| 1 | **Evidence document** | The full, dated architecture analysis. Proof, not reading material. | `docs/` (or the project's doc folder) |
| 2 | **Orientation skill** | Short map + focused per-subsystem resources, loaded selectively. | `.claude/skills/<project>-architecture/` (or the agent-instruction location the project uses) |
| 3 | **Quarantine resource** | Risks and recommendations, explicitly marked *awareness only*. | inside the skill's `resources/` |
| 4 | **Entry-point wiring** | The always-read file demands the skill before feature work. | `CLAUDE.md` / `AGENTS.md` / the project's entry doc |
| 5 | **Mechanical contract check** | The project's verification gate fails if the system rots. | existing test/CI/gate infrastructure |

A document alone is not the deliverable. The deliverable is the document **plus
the wiring that makes agents read it plus the check that keeps it honest.**

## Core principles (non-negotiable)

1. **Two artifacts, two jobs.** The full analysis is evidence — dated, archived,
   linked. The skill is the operational map — short enough to always load.
   Never ask agents to load the full analysis; never let the map replace the
   proof. The map links down to the evidence, the evidence links up to the map.
2. **Progressive disclosure.** The skill's main file stays under ~150 lines of
   content: a one-minute system overview, the invariants, a resource index, and
   the rules. Detail is split into focused resources (one per subsystem,
   ~100–200 lines each), and the skill tells agents to **load only the
   resources their task needs**, with an explicit task-type → resource table.
3. **Live truth outranks the map.** The skill's first instruction sends the
   agent to the project's live sources — status/tracker docs, test logs,
   decision journals, and the current code with all call sites. The map
   orients; it never answers "what is the current status" questions.
4. **Facts and aspirations never share a page.** Everything observed goes in
   the map. Everything *recommended* (refactors, hardening, debt) goes in ONE
   quarantined resource with an explicit "Status: awareness only" header, a
   list of what it is NOT (not a roadmap, not scheduled, not permission), and a
   "What this skill does not authorize" section in the main file. An agent that
   reads a risk list without this fence will treat it as a TODO list.
5. **Invariants are behavioral and owned.** Each load-bearing rule is phrased
   as observable behavior ("unknown values stay null; never silently become
   zero"), not as implementation ("don't change the parser"), and carries
   provenance — who decided it and when, and who may change it.
6. **Enforcement is code, not prose.** A rule that only lives in a document
   decays. The skill's structural contract (files exist, resources linked,
   entry point wired, quarantine marked) is asserted by a check inside the
   project's existing verification gate, so drift fails the build.
7. **This work is tooling, not product.** Creating or updating the orientation
   system does not change the shipped software: do not bump the product
   version, and keep it out of release notes aimed at users.

## Workflow

Run the phases in order. Each phase has a focused resource — load it when you
reach the phase, not before.

**Phase 0 — Adapt to the project (always first).** Discover the project's own
conventions before creating anything: where agent instructions live (`.claude/
skills/`, `AGENTS.md`, a rules folder), where docs live, what the verification
gate is (`npm test`, `make check`, CI config), what the entry-point file is,
and whether an orientation system **already exists** — if one does, your job is
updating it, not building a parallel one. Never assume a stack; read the
repository first.

**Phase 1 — Produce or locate the evidence.** If a recent architecture
review/audit exists, read it fully and verify its claims still match the code.
If none exists, perform the analysis. Either way the result is a dated
evidence document. → [resources/analysis-method.md](resources/analysis-method.md)

**Phase 2 — Distill the orientation skill.** Build the short map and the
per-subsystem resources from the evidence, including the feature-change
playbook and the invariants list. → [resources/skill-blueprint.md](resources/skill-blueprint.md)

**Phase 3 — Quarantine the aspirations.** Move every recommendation into the
awareness-only resource with per-risk "while doing normal work" guidance.
→ [resources/quarantine-and-enforcement.md](resources/quarantine-and-enforcement.md)

**Phase 4 — Wire the entry point and the gate.** Make the always-read file
demand the skill before feature work; add the structural check to the
verification gate; make sure the skill travels with the repository (watch for
ignore-file traps). → [resources/quarantine-and-enforcement.md](resources/quarantine-and-enforcement.md)

**Phase 5 — Validate and record.** Run the gate, confirm the check passes AND
that it fails when a resource is removed (test the alarm, not just the happy
path). Record the change in the project's decision/change journal with: why,
what was built, and where to start if it's wrong.
→ [resources/maintenance.md](resources/maintenance.md) for the ongoing drift policy.

## Hard rules

- **Verify before building:** if the project already has any form of agent
  orientation, read it and extend it. A second parallel system is the defect
  this skill exists to prevent.
- Every claim in the map must be verifiable in the current code. Write what IS,
  with file paths; never copy stale claims from old READMEs or summaries.
- The main skill file must contain a **"What this skill does not authorize"**
  section whenever the quarantine resource exists.
- Resource names describe subsystems, not file types (`backend-and-data.md`,
  not `misc.md`).
- The skill's frontmatter description must enumerate concrete trigger
  activities (implementing, changing, reviewing, migrating, …) so automatic
  invocation works — a vague description silently disables the whole system.
- Date the evidence document in its filename or title; undated analysis cannot
  be judged for staleness.

## What this skill does not authorize

Building the orientation system is documentation and tooling work. It does not
authorize: refactoring code you analyzed, "fixing" risks you found (report
them), restructuring the project's docs beyond the five artifacts, adding
process the team didn't ask for, or deploying/pushing anything. Findings that
need action go to the project owner as findings.
