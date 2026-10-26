# Events Application

A Laravel and Inertia React events application for discovering events, registering attendees, and managing events and registrants. Development follows a human-governed multi-agent workflow.

## Documentation

All paths below are relative to the repository root.

| Document | Location | Purpose |
| --- | --- | --- |
| Product specification | [EVENT_SPEC.md](EVENT_SPEC.md) | Scope, requirements, and acceptance criteria. |
| Workflow design | [WORKFLOW_DESIGN.md](WORKFLOW_DESIGN.md) | Execution phases, permissions, handoffs, and recovery. |
| Workflow diagram | [WORKFLOW_DIAGRAM.md](WORKFLOW_DIAGRAM.md) | One-page delivery sequence and approval gates. |
| Agent guidelines | [AGENTS.md](AGENTS.md) | Shared engineering and collaboration rules. |
| Agent definitions | [.agents/](.agents/) | Orchestrator, architect, backend, frontend, and QA role charters. |
| Skill definitions | `.junie/skills/<skill-name>/SKILL.md` | Local domain-specific instructions; see the note below. |
| Human gates | [HUMAN_GATES_AND_GUARDRAILS.md](HUMAN_GATES_AND_GUARDRAILS.md) | Approval boundaries and stop conditions. |
| Run log | [RUN_TRACE.json](RUN_TRACE.json) | Structured run and agent activity, verification, errors, and usage availability. |
| Run log schema | [RUN_TRACE.schema.json](RUN_TRACE.schema.json) | Structure and validation contract for the run log. |
| Workflow artifacts | [artifacts/README.md](artifacts/README.md) | Index of plans, handoffs, QA evidence, decisions, and checkpoints. |

Skill definitions currently live in `.junie/skills/`, which is ignored by Git and is not included in a fresh clone. Available local skills cover Laravel, Inertia React, Tailwind CSS, Wayfinder, Fortify, testing, conventions, and Laravel Cloud deployment.

Implementation plans, merges, and deployments require human approval at the gates defined in the workflow documents.
