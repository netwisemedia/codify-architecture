# codify-architecture — portable agent skill

Turns deep codebase knowledge into a mandatory, enforced, progressive-disclosure
architecture-orientation system for AI agents. Project-independent: the skill
first adapts to the host project's stack, conventions, and existing tooling.

This folder is the distributable source; it has no project-specific
dependencies.

## Install

- **One project (Claude Code):** copy this folder to
  `<project>/.claude/skills/codify-architecture/`.
- **All projects (personal):** copy it to `~/.claude/skills/codify-architecture/`.
- **Other agent runtimes:** any runtime that reads `SKILL.md` + YAML
  frontmatter (Agent Skills format) can load it unchanged; otherwise paste
  `SKILL.md` as the task instruction and keep `resources/` alongside.

## Use

Ask the agent, in any project: "create an architecture orientation for agents"
/ "turn this architecture review into agent instructions" / "stop agents from
breaking our invariants" — or invoke `codify-architecture` directly. The skill
produces five artifacts: a dated evidence analysis, the orientation skill with
per-subsystem resources, a quarantined awareness-only risk file, entry-point
wiring, and a structural check inside the project's existing verification gate.

## Contents

- `SKILL.md` — principles, workflow, hard rules (the router).
- `resources/analysis-method.md` — producing/re-verifying the evidence document.
- `resources/skill-blueprint.md` — templates for the map, resources, invariants,
  and the feature-change playbook.
- `resources/quarantine-and-enforcement.md` — awareness-only quarantine,
  entry-point wiring, VCS-travel trap, the mechanical gate check.
- `resources/maintenance.md` — validation, recording, drift policy, growth
  discipline.
