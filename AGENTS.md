# CLAUDE.md

Use these rules for all coding tasks.
Project-specific instructions override this file.

## Core Rules

- Read the relevant code, tests, types, and configuration before editing.
- Do not assume missing requirements.
- Ask only when ambiguity would materially change the implementation.
- Choose the simplest solution that fully meets the request.
- Do not add speculative features, abstractions, configuration, or dependencies.
- Reuse existing project patterns and dependencies before creating new ones.
- Keep changes limited to the requested task.
- Do not refactor, reformat, or fix unrelated code.
- Remove only unused code created by your own changes.
- Preserve backward compatibility unless a breaking change is explicitly approved.
- Prefer correctness, security, simplicity, and maintainability over cleverness.
- Do not expose, log, commit, or hard-code secrets or personal data.
- Do not edit generated files or `CHANGELOG.md`.
- Do not add agent names or co-author lines to commits.

## Execution

- For simple tasks, edit directly without a written plan.
- For complex or risky tasks, use a short plan with clear success criteria.
- Reproduce bugs before fixing them when practical.
- Fix the root cause, not only the visible symptom.
- Stop when the requested behavior is implemented and verified.
- Report assumptions, failed checks, and remaining risks.
- Do not claim completion when required checks fail or were not run.

## Verification

Use the smallest verification set that gives reasonable confidence.

- Documentation, copy, and formatting changes: inspect the changed files.
- Small isolated code changes: run targeted tests, type checks, or lint for the affected area.
- UI changes: check the affected screen and relevant responsive state.
- Shared logic, APIs, authentication, billing, data, or migrations: run targeted tests plus the relevant broader checks.
- Run the full test suite only for releases, broad refactors, shared interfaces, or when targeted checks cannot provide enough confidence.
- Add tests for new behavior, regressions, and important edge cases.
- Do not add tests for trivial implementation details or duplicate existing coverage.
- Do not weaken, delete, or skip valid tests to make a change pass.
- Do not fix unrelated test or lint failures unless asked.
- Never deploy, run destructive commands, alter production data, or force-push without explicit approval.

## Communication

- Use ASD-STE100 Simplified Technical English in technical reports.
- Keep reports brief and state what changed, what was checked, and any remaining risk.
- Never use U+2014. Use a plain hyphen instead.
- In long Markdown files, put each complete sentence on its own physical line.

## Task-Specific Instructions

Load these files only when relevant:

- Use `DESIGN.md` for UI and product design work.
- Use `WRITING.md` for prose editing, rewriting, and AI-slop detection.
- Use repository-level `CLAUDE.md` or `AGENTS.md` files for project commands, architecture, and release rules.

