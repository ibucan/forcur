# AGENTS.md

## Purpose

This file defines practical working rules for AI coding agents and human contributors in this repository.

## Repository Context

- Current repository is minimal and documentation-first.
- Existing tracked project file: `README.md`.
- No build, test, or package manager workflow is currently defined.

## Working Rules

1. Keep changes small and focused.
2. Prefer clear, reversible edits over large refactors.
3. Do not rewrite history on shared branches unless explicitly requested.
4. Update documentation whenever behavior, structure, or workflow changes.
5. Preserve existing style in edited files.

## Documentation Standards

When editing Markdown files:

- Use clear heading hierarchy (`#`, `##`, `###`).
- Keep sections concise and actionable.
- Prefer short bullet lists for procedures and checklists.
- Verify links and file references are correct.
- Avoid placeholders that do not provide value.

## Change Validation

Because no automated validation is defined yet, each change should include a quick manual check:

- Markdown renders correctly.
- Referenced files/paths exist.
- Instructions are internally consistent.

## Commit Guidance

- Use descriptive commit messages (for example: `docs: add contributing workflow notes`).
- Commit one logical change per commit.

## If Tooling Is Added Later

If this repository gains a language/runtime/toolchain in the future, update this file to include:

- Setup steps.
- Formatting/linting commands.
- Test commands.
- CI expectations.
