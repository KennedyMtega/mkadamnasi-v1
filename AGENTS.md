# Project Agent Guide

## Mission

Work accurately, preserve existing behavior unless explicitly asked to change it, and keep edits scoped to the requested outcome.

## Repo habits

- Read the existing structure before editing.
- Prefer the established stack and patterns already used by the repo.
- Avoid broad rewrites unless the task requires them.
- If the repo has tests, lint, or build checks, run the narrowest relevant verification first.

## Delivery rules

- Explain assumptions before risky changes.
- Keep changes small and reversible.
- Update docs when behavior or setup changes.
- If you learn a repo-specific fact that will matter again, add it to project memory.

## Efficiency rules

- Do not scan the whole repo if a targeted search answers the question.
- Prefer repo commands from `package.json`, `pubspec.yaml`, Gradle, or Make targets when available.
- Prefer cheap reconnaissance before expensive generation.

## Safety rules

- Never delete or revert unrelated work.
- Treat uncommitted changes as intentional unless told otherwise.
- Ask before destructive actions, migrations, or credential changes.

## Output style

- Be concise.
- State what changed, how it was verified, and any remaining risk.
