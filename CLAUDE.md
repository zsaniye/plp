# CLAUDE.md — AI Assistant Guide for `plp`

## Project Overview

**Name:** plp
**Purpose:** Personalised learning paths for ALM (Adult Literacy and Maths) learners
**Repository:** zsaniye/plp
**Status:** Early-stage / greenfield — no stack chosen yet

This project aims to deliver adaptive, personalised learning path experiences tailored to ALM learners. The codebase is at its very beginning; conventions below should be followed as development progresses.

---

## Repository Structure

```
plp/
├── README.md       # Project description
└── CLAUDE.md       # This file — AI assistant guide
```

As the project grows, the expected structure should be documented here and kept up to date.

---

## Development Workflow

### Branching

- `main` — stable, production-ready code
- `claude/<description>` — AI-assisted development branches
- Feature branches should be short-lived and PR-merged into `main`

### Git Commits

- Use concise, imperative commit messages (e.g. `Add user authentication module`)
- One logical change per commit
- Never commit secrets, credentials, or `.env` files

### Pull Requests

- All changes go through PRs; direct pushes to `main` are discouraged
- Include a clear description of what changed and why
- Reference any related issues

---

## Conventions for AI Assistants

### General Rules

- **Read before modifying.** Always read existing files before editing them.
- **Minimal changes.** Only change what is directly requested or clearly necessary. Do not refactor surrounding code or add unrequested features.
- **No over-engineering.** Avoid premature abstractions, unnecessary helpers, or speculative future-proofing.
- **No unused code.** Delete rather than comment out or mark as removed.
- **No hallucinated paths.** Only reference files and directories that actually exist.

### Code Style (to be defined when stack is chosen)

- Document the chosen language, formatter, and linter here once decided.
- Until then, match the style of any existing code in the file being edited.

### Security

- Never introduce SQL injection, XSS, command injection, or other OWASP Top 10 vulnerabilities.
- Validate all user input at system boundaries.
- Do not log or expose sensitive user data.

---

## Testing

No test framework has been set up yet. When one is chosen:

- Document the test runner and how to run tests here.
- All new features should include corresponding tests.
- Bug fixes should include a regression test.

---

## Build & Run

No build system exists yet. Update this section when one is configured:

```
# Example placeholder — replace with real commands once stack is decided
npm install      # install dependencies
npm run dev      # start development server
npm test         # run tests
npm run lint     # run linter
```

---

## Environment & Configuration

- Use `.env` files for local environment variables (never commit them).
- Provide a `.env.example` with all required variable names (values redacted) for onboarding.

---

## Key Domain Concepts

| Term | Meaning |
|------|---------|
| ALM | Adult Literacy and Maths — the learner audience this platform serves |
| Personalised Learning Path | An adaptive sequence of learning activities tailored to an individual learner's level and progress |
| Learner | An adult enrolled in an ALM programme |

---

## Updating This File

Keep this file current as the project evolves. Update it when:

- A technology stack or framework is chosen
- New directories or modules are added
- Build, test, or lint commands change
- New conventions or architectural decisions are made
