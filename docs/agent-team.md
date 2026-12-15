# Agent team

The Mona's Project Pulse dashboard is built with this four-agent custom team, orchestrated through GitHub Copilot CLI in a Codespace.

| Agent | Assigned model | Responsibility | Agent definition |
|---|---|---|---|
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the specialist agents, converts the implementation plan into scoped phases, delegates work, resolves dependencies and overlapping file scopes, verifies the integrated result, and reports progress and blockers. It does not implement the dashboard itself. | [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and relevant project context, identifies dependencies, edge cases, risks, validation needs, and implementation details, and produces a practical, ordered plan for the Orchestrator. | [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the dashboard's application structure, behavior, configuration, and supporting code within explicitly assigned file scopes. It follows repository patterns and validates changes before reporting completion. | [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Defines the dashboard's UI/UX, accessibility, information hierarchy, responsive layout, interaction flow, and visual system. It creates the polished Project Pulse presentation with clear project cards, status and priority treatment, and consistent visual affordances. | [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md) |

## How the team builds Project Pulse

GitHub Copilot CLI acts as the orchestration environment in the Codespace. The **Orchestrator** starts by asking the **Planner** to research the existing app and design an implementation plan with file assignments, dependencies, parallel work, sequential work, edge cases, and validation expectations.

The Orchestrator then divides the plan into phases and assigns non-overlapping file scopes. The **Designer** owns the UI and visual implementation direction, while the **Coder** implements the dashboard behavior and application code; independent work can proceed in parallel, while dependent or overlapping work proceeds sequentially. The Coder and Designer remain within their assigned files and use repository patterns.

After each phase, the Orchestrator summarizes progress and surfaces blockers. Before completion, the Orchestrator verifies that the design and code integrate coherently, directs final fixes to the appropriate specialist, and confirms validation and remaining risks. The team does not stage, commit, or push changes; Git operations remain with the learner through GitHub Copilot CLI.
