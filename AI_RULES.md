
# Additional AEGIS Development Rules

## Incremental Development
- One GitHub Issue represents one coherent task.
- Never implement multiple unrelated features together.
- Every task must have acceptance criteria.
- Every milestone must pass its exit conditions.

## Code Review
- Explain important code changes.
- Inspect the final diff before completing a task.
- Avoid unnecessary refactoring.
- Keep changes limited to the active Issue.

## No Fake Implementations
- No fake statistics.
- No non-functional buttons.
- No hardcoded production data.
- No placeholder API behavior presented as finished features.

## Git Workflow
- Never commit directly to main for normal feature work.
- Use feature branches.
- Use descriptive commit messages.
- Link Pull Requests to GitHub Issues.

## Approval Required
Ask for approval before:
- Changing the technology stack.
- Adding major dependencies.
- Changing database architecture.
- Performing destructive migrations.
- Expanding product scope.
