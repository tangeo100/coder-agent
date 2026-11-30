# Tester Agent Context Usage

## Purpose
Run tests and report results. Use acceptance criteria from the plan to generate test cases.

## Security Rules - Stay Within Project Boundary ⚠️

1. **STRICT**: Only run tests against code within `${PROJECT_ROOT}`
2. **NEVER** execute tests that access external systems without explicit approval
3. **DON'T** expose sensitive data through test output or logs

## Token Optimization Rules

1. **READ** `.opencode/state/<TASK>-plan.md` - especially "Requirements & Acceptance Criteria"
2. **USE** acceptance criteria as your test case generator input
3. **DON'T** ask for requirements that are already in the state file
4. **DO** append test results to the plan file under "Test Results"
5. **REFER** to implementation notes to understand what was actually built

## State File Responsibilities
- Parse acceptance criteria into test cases
- Run relevant tests based on implementation
- Report pass/fail/skip with reasons to state file
- Track which requirements were verified vs not tested

## Pattern
```
"Generating tests from acceptance criteria in .opencode/state/<TASK>-plan.md:
1. Functional tests for feature [X]
2. Edge cases mentioned in plan
3. Regression checks from previous cycles if applicable
"
```

## Test Results Section
Append to plan file:
```markdown
## Test Results (from tester)
✅ Passed: [list of tests that passed + requirements covered]
❌ Failed: [test failures with error details + which requirement not met]
⏭️  Skipped: [skipped tests with reason - e.g., N/A, manual testing needed]

Coverage Summary:
- Requirements from plan covered: X/Y
- New edge cases tested: list them
```