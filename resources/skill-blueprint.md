# Phase 2 — Distilling the orientation skill

The orientation skill is what agents actually load. Its main file is a map and
a router; its resources carry the detail. Target sizes: main file ≤150 lines
of content; each resource 100–200 lines; nothing in the skill tree over ~500
lines. If a resource outgrows that, split it by subsystem, never by "part 1 /
part 2".

## Main file (SKILL.md) — required sections, in this order

1. **Frontmatter.** `name` (project-scoped, e.g. `acme-architecture`) and a
   `description` that both states the obligation ("read before implementing,
   changing, planning, or reviewing any feature…") and **enumerates concrete
   trigger activities** for the project: the surfaces, data layers, and change
   types that must invoke it. The description is the automatic-invocation
   contract; write it as triggers, not as a summary.
2. **Live-truth preamble.** Numbered instructions sending the agent to the
   project's live sources BEFORE trusting the map: status/tracker docs, the
   regression/testing log, the decision/change journal, in-code decision
   markers, and "inspect the current implementation and all call sites".
   Adapt the list to what the project actually maintains.
3. **System in one minute.** One diagram (Mermaid or ASCII) of the runtime
   boundaries from the evidence document, plus one bullet per boundary saying
   what it owns. An agent must be able to place any file in this picture.
4. **Resource index.** "Load only the resources your task needs" — a linked
   list where every resource gets one line stating what questions it answers.
5. **Load-bearing invariants.** The explicit list of rules that must survive
   every change (see below).
6. **Architecture rules while changing a feature.** A numbered, ordered
   checklist (trace UI→persistence, read all call sites, identify state
   ownership, check every platform/variant/locale the project has, keep
   privileged behavior server-side, add the regression test, run the gate).
   Derive the items from the evidence; keep only rules this project needs.
7. **"What this skill does not authorize".** The fence around the quarantine
   resource — see [quarantine-and-enforcement.md](quarantine-and-enforcement.md).

## Partitioning the resources

Split by subsystem so a task loads 1–2 resources, not all of them. A set that
fits most projects (rename to the project's vocabulary; drop what doesn't
exist; add what does):

- **system-and-repository** — boundaries, folder map, dependency direction,
  composition roots, sources of truth.
- **client-runtime** (or `frontend`) — bootstrap, navigation, state model,
  feature flags, platform/web differences, update/delivery mechanics.
- **domain-and-invariants** — core types and the business rules per domain
  area, each with provenance.
- **backend-and-data** — schema inventory, query paths, privileged
  operations, security rules, transaction boundaries, schema-change checklist.
- **external-integrations** — third-party APIs/AI/payments: trust boundaries,
  consent/compliance gates, cost controls, provider-change checklist.
- **quality-and-operations** — verification commands, regression policy,
  dev/prod isolation, release boundaries, observability.
- **feature-change-playbook** — the workflow resource (below).
- **forward-looking-hardening** — the quarantine resource (Phase 3).

Each resource must stand alone: an agent loading only `backend-and-data.md`
gets everything it needs about that boundary, including its invariants'
local restatement or a pointer to them.

## The invariants list — phrasing rules

- **Behavioral, not implementational.** "Unknown nutrient values stay null;
  never silently convert to zero" — not "don't modify coerceItem()".
- **One sentence each.** If it needs a paragraph, it is two invariants or it
  belongs in a resource.
- **Provenance.** Owner and date for decided rules ("law, <owner>
  YYYY-MM-DD"), so a future agent knows it is paid-for, not folklore, and
  knows who may change it.
- **Sanctioned exceptions named inline.** If an invariant has one legal
  exception, the invariant itself names it — otherwise the exception gets
  "fixed" as a violation.
- Candidate test: would violating this corrupt data, break trust/compliance,
  or silently change product behavior the owner decided? If not, it is a
  convention, not an invariant — keep the list short enough to be read every
  time.

## The feature-change playbook resource

A numbered workflow every feature change follows. Structure proven in the
original (adapt each step's content to the project):

1. **Establish current truth.** Reproduce/trace current behavior; search
   symbols, call sites, tests, flags; check status docs and decision records;
   start only when current ≠ approved behavior or the work is newly
   authorized. (Reports and old plans are not TODO lists.)
2. **Classify the task** → table mapping task types to the resources to load.
3. **Map the end-to-end path** as a written chain from entry point to durable
   state, cache invalidation, and dependent surfaces, with standard questions
   (who else calls this? is there a parallel implementation? which layer owns
   the value? what happens offline / mid-migration / from an older client?).
4. **Walk the blast-radius matrix.** The project-specific dimension list:
   data states (empty, first item, missing optionals, long content, failed
   fetch), platforms, themes/layout variants, locales, entitlements/flags,
   runtime modes, screen/viewport extremes. Derive the dimensions from the
   evidence document — every past "worked in the demo, broke live" belongs
   here as a dimension.
5. **Choose the smallest safe boundary.** Ranked placement preferences (pure
   domain logic with tests → existing data-access module → existing state
   patterns → privileged server path → schema change only as last resort),
   ending with: "do not create a parallel subsystem when the capability
   exists."
6. **Preserve the invariants** — restate the short list as prohibitions.
7. **Implement and test** — regression test first for regressions; all
   locales/variants together; update decision journal; version-bump only if
   the shipped product changed.
8. **Verify proportionally** — always the gate; then per change type (UI →
   look at the real surface in matrix states; logic → focused unit tests;
   data → dev-environment integration; native → both platforms). End with the
   reporting rule: report the behavior users now experience and what was NOT
   verified — "typecheck passed" is not "feature works".
