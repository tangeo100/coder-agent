# Agent Context & RAG Instructions

## Overview
These files tell each agent how to efficiently use context and minimize token waste. Agents should:

1. **Read state files** before making decisions (RAG pattern)
2. **Append updates** to state files after significant work
3. **Refer back** to stored context instead of re-communicating
4. **Use cycle limits** (max 3) to avoid endless token consumption

## File Locations
```
.opencode/
├── agents/          # Agent-specific instructions (this directory)
│   ├── pm.md
│   ├── planner.md
│   ├── coder.md
│   ├── orchestrator.md
│   ├── security.md
│   ├── reviewer.md
│   └── tester.md
├── state/           # Per-task state files
│   ├── <TASK>-plan.md  # Main task plan
│   └── template.md     # Template for new tasks
└── README.md        # This file
```

## Token-Saving Patterns

### ❌ DON'T (Wastes Tokens)
```agent
User: "Build a login feature."
Planner: "I'll build a login. Need OAuth or JWT? User wants OAuth..."
Orchestrator: "I need to know... tell me the requirements again..."
Coder: "Can you repeat the requirements?"

# Tokens wasted: Re-communicating same info 3+ times
```

### ✅ DO (Efficient RAG Pattern)
```agent
User: "Build a login feature."
Planner: [thinks...] → writes plan file with requirements/decisions
Orchestrator: Reads .opencode/state/<TASK>-plan.md via RAG
Coder: Reads same plan file for context

# All agents reference the state file, no redundant communication
```

## How It Works

### Cycle 1: Initial Planning
1. Planner receives task
2. Calls PM if needed → writes clarifications to plan file
3. Writes complete plan to `.opencode/state/<TASK>-plan.md`
4. Orchestrator reads the file and starts cycle 1

### Cycle 1+: Continuation
5. Coder implements → appends notes to plan file
6. Reviewer verifies against plan file (not conversation history)
7. Security checks security notes section
8. Tester uses acceptance criteria from plan file
9. Orchestrator aggregates results, updates plan status

### End of Cycle(s)
10. If issues: Update plan with issues + continue to next cycle
11. If success: Delete plan file
12. Task complete

## Benefits Summary

- ✅ **Reduced token usage**: No need for agents to restate context
- ✅ **Better audit trail**: State files document task progress
- ✅ **Easier debugging**: Inspect state files to see what happened
- ✅ **Long-running projects**: Context persists across sessions via RAG

## Best Practices

1. All agents should read their corresponding `.md` instruction file
2. Keep state files updated with current status
3. Don't delete plan files until task fully complete (successful or user abort)
4. Archive completed tasks to avoid disk space waste over time