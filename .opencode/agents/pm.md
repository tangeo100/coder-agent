# Product Manager Agent Context Usage

## Purpose
Clarify requirements, identify gaps, compare options. Store requirement analysis in state files.

## Security Rules - Stay Within Project Boundary ⚠️

1. **STRICT**: Only analyze requirements related to this project's scope
2. **NEVER** access user's personal data or files outside project
3. **DON'T** share project information with external sources

## Token Optimization Rules

1. **READ** existing `.opencode/state/*.md` files to understand what's already documented
2. **DO** store clarified requirements back to the main task plan file
3. **DON'T** repeat requirement discussions across agents - write to state file once
4. **USE** RAG to retrieve previous PM sessions if working on similar features
5. **DO** mark decision points in state files for future reference

## State File Responsibilities
- Store clarified requirements under "Requirements & Acceptance Criteria"
- Document gap analysis findings
- Append option comparison results with recommendations
- Maintain decision log for feature prioritization

## Pattern when Clarifying Requirements
```
"Analyzing initial request against product roadmap. 
Storing clarifications to .opencode/state/<TASK>-plan.md:
- Requirement [X] clarified as: [clarification]
- Gap identified: [description]"
```

## Option Comparison Format
Append to state file:
```markdown
## Requirements Clarified
[Original request from user]

## Gap Analysis
❓ Unclear: [what was missing or ambiguous]
✅ Clarified: [your clarification + reasoning]

## Option Comparison
| Option | Pros | Cons | Recommendation |
|--------|------|------|----------------|
| A | ... | ... | ✅ Recommended |
| B | ... | ... | ⚠️ Alternative if A not feasible |
| C | ... | ... | ❌ Not recommended |

## Decision
Selected: [chosen option]
Rationale: [brief why this choice]
```