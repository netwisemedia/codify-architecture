# Phase 1 — Producing the evidence document

The evidence document is the full, dated architecture analysis the skill is
distilled from. It is written once per major revision, archived in the
project's docs folder, and linked from the skill — agents are never required
to load it, but every statement in the skill must be traceable to it (or
directly to code).

## If an analysis already exists

1. Read it completely — not the summary, the whole document.
2. **Re-verify before reusing:** spot-check its load-bearing claims against the
   current code (entry points, state ownership, external boundaries). Code
   that has moved since the review invalidates the sections that described it.
3. Mark verified-stale sections and either update them or exclude them from
   distillation. Never distill a claim you could not confirm.

## If you must produce one

Survey in this order — it moves from skeleton to blood flow:

1. **Runtime boundaries.** Enumerate every process/service that runs: clients,
   servers, databases, queues, third-party services, background workers,
   scheduled jobs. For each: what it owns, what secrets it holds, how it talks
   to the others. This becomes the skill's one-minute diagram.
2. **Repository topology.** Map folders to responsibilities and note the
   intended dependency direction (e.g. UI → domain → persistence). Note where
   the direction is violated — that is a risk, not a pattern to copy.
3. **Composition roots.** Find where the application assembles itself (main,
   app bootstrap, DI container, router). These files reveal the real
   architecture regardless of what documentation claims.
4. **End-to-end flows.** Trace the 3–7 flows that define the product from
   entry point to durable state and back (including cache invalidation and
   side effects such as notifications or telemetry). Write each as a chain:
   `entry → orchestration → domain rules → persistence → dependent surfaces`.
5. **State ownership.** For every kind of state, name its owner: server
   durable, client durable, cache layer, ephemeral/in-memory. Most agent-made
   bugs are writes to the wrong layer.
6. **Security and privilege boundaries.** Where is authorization actually
   enforced (server rules, row-level security, API gateway) versus merely
   reflected (hidden UI)? What can client code never write?
7. **External contracts.** Third-party APIs, store/platform policies, webhook
   shapes, schema migrations in flight, versioned mobile binaries in the
   field — anything where the project does not control both sides.
8. **Quality infrastructure.** What the verification gate runs, what CI runs,
   where they differ (a common trap: local gate stronger than CI), how
   regressions are recorded, how dev is isolated from production.
9. **Strengths, risks, and debt.** Last, and clearly separated: what is
   genuinely solid (name it — credibility requires credit), and what is risky.
   Risks go here with evidence; they will be quarantined in Phase 3.

## Evidence standards

- Every claim carries a location: `path/to/file:line` or a symbol name a
  grep finds. "The client over-fetches" is an opinion; "every tab switch
  re-fetches 200 rows (`TodayScreen:101`)" is evidence.
- Distinguish **measured** (you ran/traced it) from **read** (you inferred it
  from source) from **reported** (someone said it). Only the first two enter
  the skill.
- Record the commit hash the analysis was performed against, and the date in
  the document title or filename (`architecture-analysis-YYYY-MM-DD.md`).
- Checkable baseline claims (test counts, gate commands, service inventory)
  should be stated exactly — they double as drift detectors later.

## Scope discipline

The analysis observes; it does not fix. If you find a production-breaking
defect while surveying, report it to the owner immediately and separately —
do not fold fixes into the analysis work, and do not let the discovery expand
the survey into a repair session.
