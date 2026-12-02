<div align="center">

# codify-architecture

**Stop AI agents from breaking your architecture.**

An Agent Skill that turns deep codebase knowledge into a mandatory, enforced,
read-before-you-code orientation system for AI coding agents.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-6b4fbb.svg)](#install)
[![Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-d97757.svg)](#install)
[![Made by Netwise Media](https://img.shields.io/badge/made%20by-Netwise%20Media-111827.svg)](https://netwisemedia.com)

</div>

---

## Why

AI agents are fast, confident and context-blind. Give one a feature to build and
it will happily cross a system boundary, break an invariant nobody wrote down,
or "helpfully" start the refactor it found in an old audit.

A long architecture document does not fix this: agents don't read it, it goes
stale, and its list of recommendations quietly becomes a to-do list.

**codify-architecture** builds the system that does fix it: a short map agents
must load before feature work, focused detail they load only when needed, a
fence around everything that is *advice* rather than *fact*, and a check in your
test gate that fails the build when the map rots.

## What you get

Running the skill in a repository produces five artifacts, each with one job:

| # | Artifact | Job |
|---|----------|-----|
| 1 | **Evidence document** | The full, dated architecture analysis. Proof, not reading material. |
| 2 | **Orientation skill** | A short map plus focused per-subsystem resources, loaded selectively. |
| 3 | **Quarantine resource** | Risks and recommendations, explicitly marked *awareness only*. |
| 4 | **Entry-point wiring** | `CLAUDE.md` / `AGENTS.md` demands the map before feature work. |
| 5 | **Mechanical contract check** | Your existing verification gate fails if the system drifts. |

> A document alone is not the deliverable. The deliverable is the document,
> **plus** the wiring that makes agents read it, **plus** the check that keeps it honest.

## How it works

```mermaid
flowchart LR
    A[0 · Adapt to the project] --> B[1 · Evidence analysis]
    B --> C[2 · Orientation skill]
    C --> D[3 · Quarantine the advice]
    D --> E[4 · Wire entry point + gate]
    E --> F[5 · Validate & record]
```

| Phase | What happens |
|-------|--------------|
| **0 · Adapt** | Reads your repo first: where agent instructions live, the docs folder, the test gate, the entry file, and whether an orientation system already exists (then it extends it instead of building a second one). |
| **1 · Evidence** | Produces or re-verifies a dated architecture analysis against the current code. |
| **2 · Distill** | Builds a map under ~150 lines (overview, invariants, resource index, rules) and one focused resource per subsystem, with a task → resource table. |
| **3 · Quarantine** | Moves every recommendation into one *awareness only* file, with "what this is NOT" and "while doing normal work" guidance. |
| **4 · Wire** | Makes the always-read file demand the skill and adds a structural check to your gate, avoiding the ignore-file traps that keep skills out of version control. |
| **5 · Validate** | Runs the gate, proves the check also *fails* when a resource is removed, and records the change. |

### Principles it enforces

- **Two artifacts, two jobs:** the evidence proves, the map orients.
- **Progressive disclosure:** a short map; agents load only the resources their task needs.
- **Live truth outranks the map:** status questions go to trackers, tests and code, never to the map.
- **Facts and aspirations never share a page:** recommendations live in quarantine.
- **Invariants are behavioral and owned:** observable rules with provenance (who decided, when).
- **Enforcement is code, not prose:** the gate fails when the system rots.

## Install

**Claude Code, for all your projects:**

```bash
git clone https://github.com/netwisemedia/codify-architecture.git ~/.claude/skills/codify-architecture
```

**Claude Code, for one project:**

```bash
git clone https://github.com/netwisemedia/codify-architecture.git .claude/skills/codify-architecture
```

**Other agent runtimes:** any runtime that reads `SKILL.md` with YAML
frontmatter (the Agent Skills format) loads it unchanged. Otherwise, paste
`SKILL.md` as the task instruction and keep `resources/` next to it.

## Use

In any repository, ask your agent:

- *"Create an architecture orientation for agents."*
- *"Turn this architecture review into agent instructions."*
- *"Stop agents from breaking our invariants."*

Or invoke the skill directly: `/codify-architecture`.

It is technology-agnostic: any language, framework or repository layout.

## Repository layout

```
codify-architecture/
├── SKILL.md                              # principles, workflow, hard rules (the router)
└── resources/
    ├── analysis-method.md                # producing / re-verifying the evidence document
    ├── skill-blueprint.md                # templates: map, resources, invariants, change playbook
    ├── quarantine-and-enforcement.md     # awareness-only fence, entry-point wiring, gate check
    └── maintenance.md                    # validation, recording, drift policy, growth discipline
```

## What it will not do

Building the orientation system is documentation and tooling work. The skill
does not refactor the code it analyzes, "fix" the risks it finds, restructure
your docs beyond the five artifacts, add process you didn't ask for, or deploy
anything. Findings go to the project owner, as findings.

## Created by

<a href="https://netwisemedia.com"><b>Netwise Media</b></a> is a software studio in Romania building custom
software, AI automation, mobile apps and websites since 2017. This skill came out of our own work
keeping AI agents on track in production codebases.

- Website: [netwisemedia.com](https://netwisemedia.com)
- Issues and ideas: [open an issue](https://github.com/netwisemedia/codify-architecture/issues)

## License

[MIT](LICENSE) © Netwise Media SRL
