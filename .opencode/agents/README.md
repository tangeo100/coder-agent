---
description: Read-only documentation about agent definitions and usage
hidden: true
model: ollama/qwen3.5:9b
permissions:
  - action: read
    resource: "*"
    effect: allow
  - action: subagent
    resource: "*"
    effect: deny
---

# OpenCode Agent Definitions - Documentation (Read-only)

This directory contains agent definition files for a multi-agent coding workflow. Do not edit these files directly - use the init script or git repository to update them.

## Quick Reference

### Current Setup
- **Default Agent**: orchestrator
- **Workflow Loop**: coder → reviewer → security → tester (max 3 cycles)
- **Hidden Agents**: PM, planner, coder, reviewer, security, tester (subagents only)

### Agent Modes Explained
- `primary`: User-facing agent in selection menu
- `subagent`: Internal tools called by primary agent
- `all`: Can act as both primary and subagent (orchestrator uses this)

### How Agents Work Together
1. User gives task to orchestrator (default agent)
2. Orchestrator delegates based on task type:
   - Feature questions → Calls PM for requirement clarification
   - Design questions → Calls Planner for architecture plans
   - Implementation tasks → Starts coding→reviewer→security→tester cycle
3. Cycle runs until:
   - All agents agree, OR
   - Max iterations reached

### Security Review
- Single approve/block decision (≤80 words)
- Must address critical issues before continuing
- Uses OWASP Top 10 checklist
