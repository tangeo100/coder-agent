---
description: Read-only documentation about agent definitions and usage
hidden: true
---

# OpenCode Agent Definitions - Documentation (Read-only)

This directory contains agent definition files for a multi-agent coding workflow. Do not edit these files directly - use the init script or git repository to update them.

## Quick Reference

```
User/request → orchestrator (default primary agent)
                ↓
         Calls PM/planner as needed (subagents)
                ↓
    ┌───────────────────────┐
    │ Coder → Reviewer →    │
    │ Security → Tester     │
    │       (3 cycles max)  │
    └───────────────────────┘
                    ↓
               Task complete
```

## Agent Roles

| Agent | Mode | Purpose |
|-------|------|---------|
| **pm** | subagent | Product Manager - clarifies requirements, identifies gaps, compares options |
| **planner** | subagent | Writes architecture plans and implementation paths |
| **orchestrator** | primary | Manages workflow loop (coder→reviewer→security→tester) with max 3 cycles |
| **coder** | subagent | Implements changes based on approved plans |
| **reviewer** | subagent | Reviews code for bugs, regressions, and quality |
| **security** | subagent | Security-focused review (OWASP Top 10, auth, crypto) - single approve/block |
| **tester** | subagent | Runs tests and reports results |

## Built-in Agents

In addition to these custom agents, OpenCode provides built-in agents:
- **build** - Default primary agent
- **plan** - Alternative planning agent
- **review** - Code review agent
- And others...

## Usage

These agents are loaded automatically when OpenCode runs from a project with an `.opencode/agents/` directory. The `orchestrator` is the orchestrator for the workflow loop, while other agents (pm, planner, coder, reviewer, security, tester) are launched as subagents by the primary agent or orchestrator.

## Configuration

Each agent file uses OpenCode's YAML frontmatter format:
```yaml
---
description: Agent purpose description
mode: subagent|primary  # 'all' can be used for both modes
model: ollama/qwen3.6:9b-q4_0
permissions:
  - action: <action>
    resource: "<pattern>"
    effect: allow|deny|ask
---

<system prompt goes here>
```

## Permissions

- **pm, planner, reviewer, security, tester**: Can read files and run git commands; cannot edit files or use web tools by default
- **coder**: Can edit files but limited in subagent launching; has restricted shell access for safety
- **orchestrator**: Manages workflow; can call other agents as subagents (except itself)

## Model

All custom agents use `ollama/qwen3.5:9b`. You can change this in each agent's frontmatter or in the global `opencode.json` config file.
