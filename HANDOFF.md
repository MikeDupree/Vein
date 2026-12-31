# Blood Workbench Handoff

This file is for a new Codex session starting in this repository.

## Project

Blood Workbench is a Blood-native CLI/TUI for moving between development projects and resuming project context. It should orchestrate existing tools rather than reimplement an AI client, editor, shell, or Git client.

The project is a Blood package. Follow [AGENTS.md](AGENTS.md): run `blood check` and `blood test` after edits.

Blood toolchain:

```text
/Users/michaeldupree/.blood/bin/blood
version: 0.0.28
```

## Current repository state

Architecture and product context are documented in:

- [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md)
- [ARCHITECTURE.md](ARCHITECTURE.md)

The configured GitHub remote is:

```text
git@github.com:MikeDupree/bloodbench.git
```

The repository has an initial commit containing the context and architecture documents. The current sandbox may be unable to write `.git` metadata; test with:

```bash
touch .git/index.lock
```

If that fails with `Operation not permitted`, do not keep retrying normal Git commands. Either ask the user to commit manually or use a separate writable Git directory such as `.git-codex` with explicit `--git-dir` and `--work-tree` flags.

## Implemented

### Blood package shell

- `package.blood` defines package `blood_workbench` and entry `blood_workbench.main`.
- `main.blood` contains the initial application state machine:
  - `ProjectSelector`
  - `ProjectOverview(project_id)`
  - `Launching(project_id, tool)`
  - `SessionSummary(project_id)`
- `main.blood` contains tested transitions for selecting a project, launching a tool, returning after a process exits, ending a session, and Back behavior.
- The executable currently prints `blood-workbench: application shell ready`.

### Project domain

- `project.blood` defines `Project`, defaulting to:
  - editor: `nvim`
  - Git tool: `lazygit`
  - agent command: empty/unconfigured
- `project.blood` defines `WorktreeState` and `ProjectStatus.unknown()`.

### In-memory registry

- `registry.blood` defines `ProjectRegistry`.
- It supports creating an empty registry, registering projects with increasing IDs, indexing projects, and finding by ID.

### Registry persistence

- `registry_store.blood` uses Blood's built-in JSON support.
- It provides `encode_registry`, `decode_registry`, `load_registry`, and `save_registry`.
- `Project` and `ProjectRegistry` derive `std.Json`.

## Verification status

The latest checks passed:

- `blood check`
- `blood test` — 9 tests passed
- `blood build`

`blood lint` runs but reports unwired-export warnings because the domain APIs are not yet connected to the application UI. There is also a harmless needless-clone advice in `Project.display_line`.

## Important constraints

- The `tui` package could not be fetched because network/DNS access to GitHub was unavailable when attempted.
- Do not invent TUI APIs. Once package resolution is available, inspect `blood guide ui` and the installed `pkg/tui` documentation before implementing the screen loop.
- Keep the first UI vertical slice small: selector → overview → Back.
- External tools should initially run in the selected directory and return control to the workbench after exit.
- Do not implement an AI provider, Git parser, editor, or embedded terminal in the MVP.

## Next work sequence

1. Resolve Git write access and commit the pending Blood package files as a logical shell/registry chunk.
2. Add a configuration-path helper based on the user's home/config directory.
3. Wire registry load/save into application startup and registration flow.
4. Add project-directory validation and friendly errors.
5. Resolve/add the Blood `tui` dependency when package access is available.
6. Build the first interactive selector and overview screens.
7. Add Git status through a subprocess, keeping Git failures non-blocking.
8. Add process launching for Neovim, lazygit, shell, and configurable agent command.
9. Add project-local `.blood-workbench/context.md` and `session.jsonl` persistence.
10. After each coherent feature, run Blood checks, commit, push, and create a PR for review.

## Suggested next commit

The persistence chunk currently consists of the JSON derivation changes in `project.blood` and `registry.blood`, plus `registry_store.blood`:

```bash
git add project.blood registry.blood registry_store.blood
git commit -m "Persist project registry as JSON"
git push
```

Before committing, inspect `git status` because the initial package shell files may still be uncommitted in the user's checkout.
