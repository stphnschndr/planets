# CLAUDE.md — AI Assistant Guide for `planets`

This file provides guidance to AI assistants (such as Claude) working in this repository. Keep it up to date as the project evolves.

---

## Project Overview

**Repository:** `planets`
**Status:** New repository — no source code has been added yet.
**Purpose:** TBD — update this section once the project scope is defined.

---

## Repository Structure

The repository is currently empty. Update this section as files are added. Expected structure (TBD):

```
planets/
├── CLAUDE.md          # This file
├── README.md          # Project overview (to be created)
├── src/               # Source code (to be created)
├── tests/             # Test files (to be created)
└── ...
```

---

## Getting Started

> Update this section once tooling and dependencies are established.

```bash
# Clone the repository
git clone <repo-url>
cd planets

# Install dependencies (TBD)
# e.g. npm install / pip install -r requirements.txt / etc.

# Run tests (TBD)
# e.g. npm test / pytest / make test

# Run linter (TBD)
# e.g. npm run lint / ruff check . / make lint
```

---

## Branch Conventions

| Branch type | Pattern | Example |
|---|---|---|
| Claude AI branches | `claude/<description>-<session-id>` | `claude/add-claude-documentation-mw5aX` |
| Feature branches | `feature/<short-description>` | `feature/add-solar-system` |
| Bug fix branches | `fix/<short-description>` | `fix/planet-radius-calculation` |
| Main branch | `main` | `main` |

**Rules:**
- Never push directly to `main` without a PR review.
- Claude branches must start with `claude/` and end with the session ID suffix.
- Delete branches after merging.

---

## Development Workflow

1. **Branch** — Create a branch from `main` following the naming conventions above.
2. **Develop** — Make focused, minimal changes.
3. **Commit** — Write clear commit messages (see below).
4. **Push** — Push to your branch: `git push -u origin <branch-name>`.
5. **PR** — Open a pull request against `main` for review.

### Commit Message Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <short summary>

[optional body]
```

Common types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

Examples:
```
feat: add planet mass calculation
fix: correct orbital period formula
docs: update README with usage examples
```

---

## AI Assistant Instructions

Follow these rules when working in this repository:

### General
- **Read before editing.** Always read existing files before modifying them.
- **Minimal changes.** Only change what is directly requested or clearly necessary.
- **No unnecessary files.** Do not create files unless they are required by the task.
- **No over-engineering.** Avoid abstractions, helpers, or utilities for one-time operations.

### Git
- Always develop on the branch specified in the task/issue context.
- Claude-created branches must follow the `claude/<description>-<session-id>` pattern.
- Use descriptive commit messages following the Conventional Commits format.
- Push with: `git push -u origin <branch-name>`
- Never force-push or rebase shared branches without explicit permission.

### Code Quality
- Match the style and conventions of existing code in the repo.
- Do not add comments where logic is self-evident.
- Do not add error handling for scenarios that cannot occur.
- Validate only at system boundaries (user input, external APIs).

### Security
- Never commit secrets, credentials, `.env` files, or API keys.
- Avoid introducing OWASP Top 10 vulnerabilities (SQL injection, XSS, command injection, etc.).
- If insecure code is introduced accidentally, fix it immediately.

---

## Testing

> Update this section once a testing framework is chosen.

- Run all tests before committing.
- Ensure new features have corresponding tests.
- Do not mark tasks complete if tests are failing.

---

## Notes for Future Updates

When the project grows, update this file to include:
- The specific language/framework used
- Actual setup/install commands
- Actual test/lint commands
- Architecture decisions and design patterns
- API or data model documentation
