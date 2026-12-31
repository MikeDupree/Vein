# Contribution Workflow

All implementation work in Blood Workbench follows this workflow.

## Issue-first scope

- Every change must be selected from an existing GitHub issue in `MikeDupree/bloodbench`.
- Work must stay within that issue's stated scope and acceptance criteria.
- If additional work is discovered, create or update an issue before implementing it.

## Branches and pull requests

- Work on a dedicated branch associated with the issue.
- Do not push implementation commits directly to `main`.
- Push the branch and open a pull request targeting `main`.
- The change may enter `main` only after Mike Dupree approves the pull request.
- Keep commits focused and use descriptive commit messages.

## Verification

Before opening or updating a pull request:

- Run `blood check`.
- Run `blood test`.
- Run `blood build` for executable or package changes.
- Run `blood lint` and address new warnings where practical.
- Exercise the affected user flow manually or with headless tests when applicable.

## Exceptions

The only exception is a hotfix explicitly approved by Mike Dupree. The approval must identify the hotfix scope; unrelated work still requires an issue and pull request.

## Handoff

The pull request description should link the issue, summarize the implementation, record verification results, and identify any follow-up work without silently expanding scope.
