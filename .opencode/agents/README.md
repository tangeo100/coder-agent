---
description: Read-only documentation about agent definitions and usage (conditional workflow)
hidden: true
---

# OpenCode Agent Definitions - Documentation (Read-only)

This directory contains agent definition files for a multi-agent coding workflow. Do not edit these files directly - use the init script or git repository to update them.

## Workflow Architecture

### Default Fast Path (Option A)
```
User/request → Orchestrator → Coder → Reviewer → Security → Tester (3 cycles max)
                              ↓
                         Task complete
```
**For:** Simple, well-defined tasks with clear requirements  
**Speed:** Fastest path - no overhead from PM/planner agents

### Fallback Complex Path (Option B)
```
User/request → Orchestrator
                 ↓
         ┌─────────────────┐
         │ Need clarity?   │──No→ Direct to coding loop
         └─────────────────┘
                  | Yes
                  ▼
         [PM subagent] ← Clarify requirements
                  |
         [Architecture needed?]──No→ Direct to coding loop
                  | Yes
                  ▼
         [Planner subagent] ← Design architecture & write plan
                  |
         └─────→ Coding loop (same as default)
```

**For:** Vague requirements OR complex architecture decisions  
**Speed:** Slower due to PM/planner overhead, but handles complexity

### Decision Matrix

| Task Type | Orchestrator Action |
|-----------|---------------------|
| Clear requirements, simple task | Skip PM/Planner → Direct coding |
| Vague requirements, no arch change | Call PM → Clarify → Direct coding |
| Clear reqs, complex architecture | Skip PM → Call Planner → Design → Coding |
| Vague requirements, complex arch | Call PM → Clarify → Call Planner → Design → Coding |

## Agent Roles

| Agent | Mode | Purpose | When Called |
|-------|------|---------|-------------|
| **orchestrator** | primary | Entry point, workflow coordinator, path decider | Always (start) |
| **pm** | subagent (optional) | Clarify requirements, ask questions | Only if ambiguous |
| **planner** | subagent (optional) | Architecture design, write plan | Only if arch needed |
| **coder** | subagent | Code implementation | Always (coding loop) |
| **reviewer** | subagent | Quality review & bug checking | Always (coding loop) |
| **security** | subagent | OWASP Top 10, auth, crypto - single approve/block | Always (coding loop) |
| **tester** | subagent | Test execution & reporting | Always (coding loop) |

## Three Workflow Paths

### Path 1: Direct Coding (Fastest)
```
Orchestrator → Coder → Reviewer → Security → Tester
```
- Most common path (80%+ of tasks)
- Skips PM/planner overhead
- Best for well-specified tasks

### Path 2: Clarify Only (PM Only)
```
Orchestrator → PM → (skip planner if clear enough) → Coder → ...
```
- Used when requirements vague but architecture simple
- PM clarifies, then direct coding
- Good for feature additions with missing details

### Path 3: Full Design (PM + Planner)
```
Orchestrator → PM → Planner → Coder → ...
```
- Both requirements AND architecture unclear
- PM clarifies requirements first
- Planner designs architecture
- Then coding loop

## Implementation Flow

**All paths converge to the same coding loop:**

```
[Phase: Clarification?] ──→ [PM if needed]
                      ↓
[Phase: Architecture?]  ──→ [Planner if needed]
                      ↓
[Phase: Coding Loop]    → Coder → Reviewer → Security → Tester (≤3 cycles)
                      ↓
[Success:] Delete plan file, report done
[Failure:] Loop back with fixes
```

## Built-in OpenCode Agents

These custom agents coexist with OpenCode's built-in agents:
- **build** - Default primary agent in base OpenCode
- **plan** - Alternative planning agent
- **review** - Code review agent
- And others...

**Note:** Custom agents here replace/extend built-in ones when using this repo.

## Usage

Agents are loaded automatically when OpenCode runs from a project with an `.opencode/agents/` directory:

```bash
cd /path/to/project
export PROJECT_ROOT=$(pwd)
opencode
# → Orchestrator starts, decides path, executes
```

The `orchestrator` is the orchestrator for the workflow. Other agents (pm, planner, coder, reviewer, security, tester) are launched as subagents at specific phases based on task complexity.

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

- **pm, planner, reviewer, security, tester**: Can read files and run git commands; cannot edit files or use web tools by default (for safety when generating code plans)
- **coder**: Can edit files but limited in subagent launching; has restricted shell access for safety
- **orchestrator**: Manages workflow; can call other agents as subagents (except itself)

## Model

All custom agents use `ollama/qwen3.6:9b-q4_0`. You can change this in each agent's frontmatter or in the global `opencode.json` config file.

## Key Principle

**Default to simple/fast path.** Only escalate to PM/planner when you detect ambiguity or complexity. This keeps most tasks fast while still handling edge cases properly when needed.
