# Agent Context Management (.opencode)

## Purpose
This directory stores shared context between agents to minimize redundant token usage. Instead of re-communicating information in every message, agents reference this state via RAG (Retrieval Augmented Generation).

## Directory Structure

### `.opencode/state/` - Per-task state files
- Format: `<TASK>-plan.md`
- Created by **planner** after writing implementation plan
- Contains: task description, architecture decisions, file list, acceptance criteria
- Referenced by orchestrator, coder, reviewer, security, tester

### `.opencode/context/` - Persistent context (optional)
- Format: plain markdown files
- Use for long-running projects or cross-session continuity
- Agents can read these to avoid restating established context

## Usage Guidelines

### For all agents:
1. **Before starting new work**: Read relevant state files from `.opencode/state/`
2. **After completing significant steps**: Update state files with progress
3. **When reviewing code**: Reference the original plan to verify alignment
4. **Security checks**: Cross-reference security requirements from state

### Token optimization:
- Store complex reasoning, architecture decisions, and context in files (RAM persistence)
- Agent prompts should reference these files rather than re-state information
- Keep agent messages focused on current task + relevant extracted context
- Use RAG to retrieve only needed portions of large context files

### State file lifecycle:
1. Planner creates plan → writes to `.opencode/state/<TASK>-plan.md`
2. Orchestrator reads plan → delegates to coder
3. After each cycle, orchestrator may update plan with issues/resolutions
4. On successful completion: orchestrator deletes plan file
5. On failure or user abort: manually archive or delete

## File Formats

### Standard state file (`.opencode/state/*.md`):
```markdown
# Task: <TASK-NAME>

## Summary
[Brief description of what's being built]

## Requirements & Acceptance Criteria
- [List of requirements]

## Architecture Decisions
- Decision 1: Rationale
- Decision 2: Rationale

## Implementation Plan
[Key steps to implement]

## Current Status
🔄 IN PROGRESS / ✅ COMPLETE / ❌ BLOCKED

## Issues Found in Previous Cycles
- Issue 1 with resolution status
- Issue 2 with resolution status

## Security Notes
[Any security concerns and mitigations]
```

## Agent Responsibilities

| Agent | State File Actions |
|-------|-------------------|
| **planner** | Creates initial plan, updates after each cycle |
| **orchestrator** | Reads plan, tracks cycle count, updates status, deletes on completion |
| **coder** | Reads plan for context, may append implementation notes |
| **reviewer** | Reads plan + code to verify alignment with requirements |
| **security** | Reads security notes from plan + scans code |
| **tester** | Uses acceptance criteria from plan for test generation |

## Benefits
- ⚡ Reduced token usage: no need to re-state context
- 🎯 Better focus: agents read current state, not full conversation history
- 📝 Audit trail: task progress documented in files
- 🔄 Easier debugging: can inspect state files to understand what happened