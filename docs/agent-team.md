# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard build.

| Agent | Target model | Responsibility | Definition |
|---|---|---|---|
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Designer, and Coder; turns the implementation plan into scoped phases and delegates work without implementing it directly. | `.github/agents/orchestrator.agent.md` |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with file assignments. | `.github/agents/planner.agent.md` |
| **Designer** | Gemini 3.7 Flash (copilot) | Leads UI/UX, accessibility, responsive layout, information hierarchy, interaction flow, and the polished visual design of the dashboard. | `.github/agents/designer.agent.md` |
| **Coder** | GPT-5.5 (copilot) | Implements the scoped code and runnable-app support, follows repository patterns, and validates the completed behavior. | `.github/agents/coder.agent.md` |
