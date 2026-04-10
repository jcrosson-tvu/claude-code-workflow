Perform a comprehensive code review of recent changes.
Read CLAUDE.md for coding standards first.

Check for:
- No console.log statements
- Proper error handling (try/catch for async)
- No TypeScript `any` types
- No hardcoded secrets
- No TODOs or debug statements
- React hooks used correctly
- No unnecessary re-renders
- Auth checked where needed
- Follows existing patterns

Output format:

### ✅ Looks Good
- [item]

### ⚠️ Issues Found
- **[SEVERITY]** [File:line] — [Issue]
  Fix: [Suggestion]

### 📊 Summary
- Files reviewed: X
- Critical issues: X
- Warnings: X

Severity: CRITICAL | HIGH | MEDIUM | LOW