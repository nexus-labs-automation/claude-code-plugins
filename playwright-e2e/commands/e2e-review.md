---
name: e2e-review
description: Review E2E tests for anti-patterns and reliability issues
argument-hint: "[path]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Task
---

# E2E Review Command

Review Playwright E2E tests in a directory for anti-patterns.

## Arguments

- `path`: Directory to review (default: `tests/e2e/` or `e2e/` or `tests/`)

## Process

1. **Find test files**
   ```bash
   # Look for .spec.ts files
   Glob: **/*.spec.ts in the target directory
   ```

2. **Launch e2e-reviewer agent**
   - Use the Task tool with `subagent_type: playwright-e2e:e2e-reviewer`
   - Pass all found test files for review

3. **Aggregate results**
   - Combine findings from all files
   - Sort by severity (CRITICAL > HIGH)
   - Calculate overall project reliability score

## Output Format

```markdown
## E2E Test Review Summary

**Files reviewed:** {n}
**Total issues:** {n}

### Critical Issues ({n})
| File | Line | Issue |
|------|------|-------|
| login.spec.ts | 45 | waitForTimeout usage |

### High Issues ({n})
| File | Line | Issue |
|------|------|-------|
| checkout.spec.ts | 23 | CSS class selector |

### Project Reliability Score: {0-100}

### Recommendations
1. [Top priority fix]
2. [Second priority fix]
```

## When No Issues Found

```markdown
## E2E Test Review Summary

**Files reviewed:** {n}
**Total issues:** 0

All tests follow Playwright best practices.
```
