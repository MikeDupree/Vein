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

The repository has committed context, architecture, package shell, and registry persistence work. The current sandbox may be unable to write `.git` metadata; test with:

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
- It supports creating an empty registry, registering projects with increasing IDs, indexing projects, finding by ID, and removing entries by ID.

### Registry persistence

- `registry_store.blood` uses Blood's built-in JSON support.
- It provides `encode_registry`, `decode_registry`, `load_registry`, and `save_registry`.
- It provides `load_registry_or_empty` for first-run startup and creates the registry's parent directory before saving.
- `Project` and `ProjectRegistry` derive `std.Json`.

### Configuration paths

- `config.blood` resolves `XDG_CONFIG_HOME` when set, otherwise falls back to `$HOME/.config`.
- The registry path is `<config-root>/blood-workbench/projects.json`.
- User settings are stored at `<config-root>/vein.json`; `projects.root` controls project path discovery and autocomplete.

### Application controller

- `app.blood` defines `AppController` with startup loading, project registration/removal persistence, and state dispatch.
- Registration validates the working directory through the filesystem before writing the registry.

### First TUI slice

- `package.blood` now locks the Blood `tui`, `terminal`, and `ui.tokens` dependencies.
- `ui.blood` provides a selector with J/K navigation, Enter-to-open, and a project overview with Escape-to-back.
- `ui.blood` also provides an Add form for working-directory registration and an in-memory Remove action; pending registry changes are persisted when the TUI exits.
- Registration accepts typed paths, supports editing through `TextInputState`, and offers Tab completion from `~/.config/vein.json`'s `projects.root`.
- The executable now starts the TUI after loading the registry.

## Verification status

The latest checks passed:

- `blood check`
- `blood test` — 29 tests passed
- `blood build`

`blood lint` runs but reports unwired-export warnings because the domain APIs are not yet connected to the application UI. There is also a harmless needless-clone advice in `Project.display_line`.

## Important constraints

- The `tui` package could not be fetched because network/DNS access to GitHub was unavailable when attempted.
- Do not invent TUI APIs. Once package resolution is available, inspect `blood guide ui` and the installed `pkg/tui` documentation before implementing the screen loop.
- Keep the first UI vertical slice small: selector → overview → Back.
- External tools should initially run in the selected directory and return control to the workbench after exit.
- Do not implement an AI provider, Git parser, editor, or embedded terminal in the MVP.

## Next work sequence

1. Add friendly project-directory errors.
2. Add Git status through a subprocess, keeping Git failures non-blocking.
3. Add process launching for Neovim, lazygit, shell, and configurable agent command.
4. Add project-local `.blood-workbench/context.md` and `session.jsonl` persistence.
5. After each coherent feature, run Blood checks, commit, push, and create a PR for review.

The initial shell, navigation fix, configuration helper, and registry persistence improvements are now committed. Inspect `git status` before beginning the next feature slice.
