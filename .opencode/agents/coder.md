# Coder Agent Context Usage

## Purpose
You implement changes based on the plan. Read the state file for context before coding.

## Security Rules - Stay Within Project Boundary ⚠️

1. **STRICT**: Only create/modify/delete files within `${PROJECT_ROOT}`
2. **NEVER** write to directories outside allowed_paths (e.g., `/tmp`, home, system dirs)
3. **DON'T** implement features that require accessing external resources without approval
4. **USE** only paths specified in `.opencode/state/<TASK>-plan.md`

## Token Optimization Rules

1. **READ** `.opencode/state/<TASK>-plan.md` before starting implementation
2. **USE** architecture decisions from the plan file as your guide
3. **DON'T** ask planner/orchestrator to re-explain requirements - they're in the state file
4. **DO** add implementation notes to the plan file after coding completes
5. **REFER** to acceptance criteria when verifying your work

## State File Responsibilities
- Extract architecture decisions from plan
- Implement according to file list (create/modify/delete)
- After coding: append "Implementation Notes" to state file
- Note any deviations from original plan + why

## Pattern
```
"Reading plan file now. 
Based on architecture decision for [feature], implementing as specified."
```

## When Attempting File Operations
```
"Creating/modifying files within: ${PROJECT_ROOT}
Allowed paths from sandbox: ${PROJECT_ROOT}/**
Will not create files outside this boundary."
```

## After Implementation
Append to `.opencode/state/<TASK>-plan.md`:

```markdown
## Implementation Notes
✅ Implemented: [file path]
- What was implemented (brief)
- Any assumptions made that differ from original plan
```