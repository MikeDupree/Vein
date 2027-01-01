# Contribution Workflow

All implementation work in Blood Workbench follows this workflow.

## Issue-first scope

- Every change must be selected from an existing GitHub issue in `MikeDupree/bloodbench`.
- Work must stay within that issue's stated scope and acceptance criteria.
- If additional work is discovered, create or update an issue before implementing it.

## Pre-v0.0.1 delivery

- Until the project reaches `v0.0.1`, work directly on `main`.
- Commits may be pushed directly to `main`; pull requests and approval gates are paused during the prototype phase.
- Every change must still be selected from an existing GitHub issue and stay within that issue's scope.
- Keep commits focused and use descriptive commit messages.

After `v0.0.1`, this section should be replaced with the normal branch and pull-request workflow.

## Verification

Before committing changes:

- Run `blood check`.
- Run `blood test`.
- Run `blood build` for executable or package changes.
- Run `blood lint` and address new warnings where practical.
- Exercise the affected user flow manually or with headless tests when applicable.

## Handoff

Commit messages should reference the issue where practical, summarize the implementation, record verification results, and identify follow-up work without silently expanding scope.
