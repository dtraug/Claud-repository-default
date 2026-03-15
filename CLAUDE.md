# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

> **Note:** This repository is newly initialized and does not yet contain source code. Update this section as the project takes shape.

This repository is located at `dtraug/Claud-repository-default`. As files and structure are added, document the project's purpose, primary language/framework, and high-level goals here.

## Repository Structure

```
/
├── CLAUDE.md          # This file — AI assistant guidance
└── (project files to be added)
```

Update this tree as directories and key files are introduced. Typical additions might include:

```
/
├── src/               # Source code
├── tests/             # Test suite
├── docs/              # Documentation
├── scripts/           # Utility scripts
├── .github/           # CI/CD workflows, PR templates
├── CLAUDE.md
├── README.md
└── <build config>     # package.json / pyproject.toml / Makefile / etc.
```

## Development Setup

> Fill in once the tech stack is established.

Typical steps:

```bash
# Clone the repo
git clone <repo-url>
cd Claud-repository-default

# Install dependencies (update command for your stack)
# npm install | pip install -e ".[dev]" | go mod tidy | etc.

# Verify setup
# npm test | pytest | go test ./... | etc.
```

## Common Commands

> Replace stubs below with real commands once the project is configured.

| Task | Command |
|------|---------|
| Install dependencies | `<fill in>` |
| Run tests | `<fill in>` |
| Run linter | `<fill in>` |
| Format code | `<fill in>` |
| Build project | `<fill in>` |
| Start dev server | `<fill in>` |

Always run tests and linting before committing.

## Git Workflow

### Branch naming

- Feature branches: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- Documentation: `docs/<short-description>`
- AI-initiated branches: `claude/<task-description-sessionid>`

### Commit messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<optional scope>): <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`.

Examples:
```
feat(auth): add JWT token refresh logic
fix(api): handle null response from upstream service
docs: update README with setup instructions
```

### Pull requests

- Keep PRs focused — one concern per PR.
- Link to the relevant issue in the PR description.
- Ensure all CI checks pass before requesting review.
- Squash or rebase before merging to keep history clean.

### Protected branches

- `main` / `master` — never push directly; use PRs.
- Force-push is prohibited on shared branches.

## Code Conventions

### General

- Prefer clarity over cleverness.
- Keep functions small and single-purpose.
- Avoid premature abstractions — three similar lines beat a wrong abstraction.
- Delete dead code rather than commenting it out.
- Do not add error handling for scenarios that cannot happen in practice.

### Naming

- Use descriptive, self-documenting names.
- Follow language-idiomatic casing (e.g., `camelCase` for JS, `snake_case` for Python).
- Prefix boolean variables/functions with `is`, `has`, `can`, `should`.

### Comments

- Write comments that explain *why*, not *what*.
- Avoid restating what the code already clearly expresses.
- TODO comments must include a ticket/issue reference: `// TODO(#42): ...`

### Security

- Never hard-code secrets, tokens, or credentials.
- Validate all external input at system boundaries.
- Avoid `eval`, shell injection, SQL injection, and XSS vectors.
- Use parameterized queries for database access.

## Testing

> Update once a test framework is chosen.

### Principles

- Tests live alongside or adjacent to the code they test.
- Each test should be independent and idempotent.
- Prefer unit tests for logic; integration tests for boundaries.
- Test names should describe behavior: `should return 404 when user not found`.

### Running tests

```bash
# Run all tests
<fill in>

# Run a single test file
<fill in>

# Run with coverage
<fill in>
```

All tests must pass before pushing.

## AI Assistant Guidelines

These instructions apply specifically to Claude and other AI assistants working in this repo.

### Scope

- Make only the changes requested or clearly necessary. Do not refactor surrounding code opportunistically.
- Do not add features, comments, type annotations, or error handling beyond the task scope.
- Prefer editing existing files over creating new ones.

### Before making changes

1. Read the relevant files before modifying them.
2. Search for existing utilities/patterns before writing new code.
3. Understand the context of what you are changing.

### Safety

- Never commit secrets, API keys, or credentials.
- Confirm with the user before destructive operations (force push, branch deletion, `rm -rf`, database drops).
- Do not bypass CI hooks (`--no-verify`) without explicit user instruction.
- Do not push to `main`/`master` directly — always use the designated feature branch.

### Git operations

- Develop on the branch specified in the task (typically `claude/<task-sessionid>`).
- Commit with clear, conventional commit messages.
- Push with `git push -u origin <branch-name>`.
- If a push fails due to network error, retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s).

### Verification

After completing a task:
1. Confirm the code compiles / passes a syntax check.
2. Run tests if a test command is configured.
3. Run the linter if configured.
4. Verify the commit and push succeeded.

---

*This file should be updated whenever significant structural or workflow changes are made to the repository.*
