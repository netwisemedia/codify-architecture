# Phases 3–4 — Quarantining aspirations, wiring, and mechanical enforcement

## Phase 3 — The quarantine resource

Every architecture review produces recommendations. Left next to the facts,
they become the most dangerous text in the repository: a future agent reads
"the data layer should be centralized" as a work order and starts an unasked
migration inside an unrelated task. The quarantine pattern defuses this
without losing the knowledge.

**One resource holds ALL aspirational content** (e.g.
`forward-looking-hardening.md`), structured as:

1. **A status header, first thing in the file:**

   ```markdown
   ## Status: awareness only

   This document summarizes risks found in the architecture review. It is **not**:
   - an approved roadmap;
   - a refactor plan;
   - scheduled work;
   - permission to create backlog items;
   - permission to restructure adjacent code during feature work.

   Use it only to avoid making these risks worse and to choose clean local
   seams inside already-authorized work. Plan or implement hardening only
   when the owner explicitly asks.
   ```

2. **Per risk, two parts:** a short factual description of the risk, then a
   **"While doing normal feature work:"** list of concrete do/don't guidance —
   how to avoid worsening it and what NOT to launch ("extract only the
   smallest cohesive piece the feature needs; do not start a file-splitting
   campaign because a file is large"). This converts each temptation into a
   contained behavior.

3. **An exit clause at the end:** if hardening is explicitly requested later,
   re-read the full evidence document, re-verify each finding against current
   code, and plan in small behavior-preserving phases. The report is evidence
   to re-check, not a standing backlog.

**And the main skill file gets the matching fence** — a
"What this skill does not authorize" section listing the concrete prohibited
moves (start a broad migration, split large files for size alone, create
backlog items from the risk list, replace working subsystems, deploy/push).

## Phase 4a — Entry-point wiring

The skill is mandatory only if the file every agent already reads says so.
In the project's entry document (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`
— whatever the project's agents actually load), add near the top:

```markdown
> **MUST-READ before any feature work:** <path to SKILL.md>.
> It is the progressive-disclosure architecture map: read the short skill,
> then only the focused resources relevant to the feature. Its
> forward-looking hardening notes are awareness, not approved or scheduled work.
```

The caveat about hardening is repeated here deliberately — the fence must be
visible before the agent has loaded anything else.

## Phase 4b — The skill must travel with the repository

If agent-instruction folders are ignored by version control, the system
protects one machine and vanishes on a fresh clone. Check the ignore file.
A known trap: ignoring the directory itself (`.claude/`) makes re-include
rules useless — you must ignore its *children* so negations can work:

```gitignore
# ignore children by default so the exceptions below can be re-included
# (ignoring `.claude/` itself prevents negation from working)
.claude/*
!.claude/skills/
```

Verify with `git check-ignore -v <skill path>` (or the VCS equivalent) that
the skill files are actually tracked.

## Phase 4c — The mechanical contract check

Add one check to the project's **existing** verification gate (test suite,
`make check`, CI job, pre-commit hook — whatever already runs on every
change). Do not invent a new gate for this. The check asserts the structural
contract, not the prose:

- every resource file referenced by the skill's index **exists**;
- every existing resource is **linked** from the index (no orphans);
- the entry-point file still contains the MUST-READ wiring;
- the skill's main file still contains its mandatory-read instruction and the
  "does not authorize" section;
- the quarantine resource still contains its "Status: awareness only" marker.

Reference shape (adapt to the project's test framework — this is a plain
script; a Jest/pytest/Go test asserting the same reads is equally valid):

```js
const root = '<skill directory>';
const skill = read(`${root}/SKILL.md`);
const resources = [/* the resource filenames */];
const allExist  = resources.every((n) => exists(`${root}/resources/${n}`));
const allLinked = resources.every((n) => skill.includes(`resources/${n}`));
const mandatory = read('<entry-point file>').includes('MUST-READ before any feature work')
  && skill.includes('Read this skill before feature work');
const fenced    = skill.includes('What this skill does not authorize')
  && read(`${root}/resources/<quarantine file>`).includes('Status: awareness only');
assert(allExist && allLinked && mandatory && fenced);
```

On failure, the message must say **which** condition failed
(`resources:${allExist} links:${allLinked} …`) — a bare red X teaches nothing.

**Test the alarm:** after adding the check, temporarily rename one resource
and confirm the gate fails, then restore it. A check that has never failed is
unverified code.

## Phase 4d — Classify the change correctly

Creating or updating the orientation system is a repository-only change:
skills, rules, docs, analysis reports, and guard tooling cannot change the
shipped software. Therefore:

- **No product version bump.** If the project bumps a version per batch,
  state explicitly that this batch is repo-only and the version is unchanged
  — otherwise the owner reads the stale version as "nothing happened" or the
  bumped version as "the app changed".
- Commit it as its own logical unit (`docs(architecture): …`), never mixed
  into a feature commit.
- Follow the project's rules for pushing/deploying — building the system
  never itself authorizes publishing it.
