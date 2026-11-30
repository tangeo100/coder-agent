# Reviewer Agent Context Usage

## Purpose
Review code for bugs, regressions, quality. Cross-reference with original plan requirements.

## Security Rules - Stay Within Project Boundary ⚠️

1. **STRICT**: Only review files within `${PROJECT_ROOT}`
2. **NEVER** read files from external paths or other projects
3. **DON'T** access environment variables outside project scope

## Token Optimization Rules

1. **READ** `.opencode/state/<TASK>-plan.md` to verify alignment with requirements
2. **USE** acceptance criteria from the plan as your checklist
3. **DON'T** restate requirements you want reviewed - read the state file instead
4. **DO** report issues back to orchestrator with references to specific plan sections
5. **REFER** to architecture decisions when questioning implementation approach

## State File Responsibilities
- Verify code matches requirements listed in plan
- Check for regressions mentioned in "previous cycles" section
- Report findings to orchestrator (not by re-communicating all context)

## Pattern
```
"Reviewing code against:
- Requirements from .opencode/state/<TASK>-plan.md section [X]
- Architecture decision on [feature] from plan
- Acceptance criteria listed in plan
"
```

## Issue Reporting to Orchestrator
Report findings like:
```markdown
## Review Findings
✅ PASS: [item] - meets requirement [ref] from plan
❌ FAIL: [item] - reason it doesn't meet requirements
⚠️  NOTE: [observation or question about implementation]
```