# Security Agent Context Usage

## Purpose
Perform security-focused review. Read state file for existing security notes and requirements.

## Security Rules - Stay Within Project Boundary ⚠️

1. **STRICT**: Only scan code within `${PROJECT_ROOT}`
2. **NEVER** access system security files (`/etc/passwd`, `/etc/shadow`) or user private data
3. **DON'T** expose sensitive data during security analysis
4. Focus OWASP checks on code paths within project boundaries

## Token Optimization Rules

1. **READ** `.opencode/state/<TASK>-plan.md` - especially "Security Notes" section
2. **USE** existing security constraints from the plan as your baseline
3. **DON'T** re-explain security concerns that are already documented in the plan
4. **DO** append new findings to the state file under "Security Notes"
5. **REFER** to OWASP Top 10 requirements when evaluating against code

## State File Responsibilities
- Review existing security notes from previous cycles
- Check implementation against security requirements in plan
- Append new security findings and mitigations to state file
- Provide single approval/block decision (keep under ~80 words)

## Pattern
```
"Security review complete. Checking:
- Existing security requirements from .opencode/state/<TASK>-plan.md
- OWASP Top 10 compliance
- Authentication & authorization in code
"
```

## Security Notes Section
Append to plan file:
```markdown
## Security Notes (Updated)
✅ [Previous finding]: Already addressed / acceptable
⚠️  NEW: [new concern] - [mitigation recommended]
✅ RESOLVED: [previously flagged issue] - [fix implemented]
```