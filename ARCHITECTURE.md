# Blood Workbench Architecture

Status: Draft for review  
Target: MVP  
Platform: Blood 0.0.28, macOS terminal

## 1. Purpose

Blood Workbench is a project-centric terminal workbench for AI-assisted development. It owns the project-selection and session-context experience while delegating coding, editing, terminal, and Git operations to existing command-line tools.

The MVP should make this workflow dependable:

1. Start the workbench.
2. Select or register a project directory.
3. View project status and resumable context.
4. Launch an agent, terminal, Neovim, or lazygit in that directory.
5. Return to the workbench after the external tool exits.
6. End the session and persist a concise resume context.

The workbench does not implement an AI client, Git client, editor, or shell. It coordinates them.

## 2. Design principles

- Keep the first version small and observable.
- Use existing CLI tools at the process boundary.
- Never modify project source code implicitly.
- Make navigation and cancellation reversible.
- Keep persistent data human-readable where practical.
- Treat project context as a resume aid, not an authoritative project database.
- Separate domain logic from Blood terminal UI code so the core can be tested without a live terminal.

## 3. MVP boundaries

### Included

- Blood package and executable entry point
- Project registry stored under the user's configuration directory
- Project selector with keyboard navigation
- Register and remove project entries
- Project overview with path, branch, and clean/dirty state
- Launch external commands in the selected project directory
- Project-local context and append-only session log
- Session-end flow that records a resume summary
- Reliable Escape/back navigation

### Deferred

- Embedded agent chat
- Agent-session protocol integration
- Full terminal or editor embedding
- Git implementation or custom diff viewer
- Multiple simultaneous projects or agents
- Remote projects and synchronization
- Automatic commits, cleanup, or source changes
- Rich project indexing and background watchers

## 4. High-level structure

```text
main
└── AppController
    ├── ProjectService
    │   ├── RegistryStore
    │   ├── ContextStore
    │   └── GitStatusProvider
    ├── ProcessLauncher
    └── TuiApp
        ├── ProjectSelectorScreen
        ├── ProjectOverviewScreen
        └── SessionSummaryScreen
```

Current source layout:

```text
app/
  controller.blood
  main.blood
domain/
  project.blood
  registry.blood
  achievements.blood
persistence/
  config.blood
  settings.blood
  registry_store.blood
  session_store.blood
integrations/
  launcher.blood
  agents/
    codex.blood
    setup.blood
    terminal.blood
    pty_legacy.blood
ui/
  app.blood
```

The files retain the `blood_workbench` namespace. Blood internal subfolders do not require separate manifests, so this layout reduces root sprawl without creating unnecessary package boundaries. The UI remains the next candidate for a focused split once screen-specific changes justify it.

## 5. Application state

The UI is driven by one top-level state machine rather than nested callbacks:

```text
AppState
├── ProjectSelector
├── ProjectOverview(project_id)
├── Launching(project_id, tool)
└── SessionSummary(project_id)
```

Transitions:

```text
ProjectSelector
  ├── Register project ──> ProjectSelector
  └── Select project ───> ProjectOverview

ProjectOverview
  ├── Escape/back ──────> ProjectSelector
  ├── Launch tool ──────> Launching
  └── End session ──────> SessionSummary

Launching
  └── Process exits ────> ProjectOverview

SessionSummary
  └── Save/finish ──────> ProjectSelector
```

External process failures should return to the previous project screen with a visible error. They should not strand the application in a loading state.

## 6. Domain model

### Project

```text
Project
  id: stable local identifier
  name: display name
  working_dir: absolute path
  agent_command: optional command specification
  editor_command: command specification, default `nvim`
  git_command: command specification, default `lazygit`
  last_opened_at: optional timestamp
  last_session_id: optional identifier
```

The working directory is the identity anchor. The application should validate that it exists before opening a project and should display the path prominently so a similarly named project cannot be mistaken for another one.

### Session

```text
Session
  id
  started_at
  ended_at
  project_id
  launched_tools[]
  summary
  next_actions[]
```

### Project status

```text
ProjectStatus
  branch: optional branch name
  worktree: clean | dirty | unknown
  untracked_count: integer
  error: optional diagnostic
```

Git status is informational. Failure to run Git must not prevent opening or using a project.

## 7. Persistence

### Global registry

Default location:

```text
${XDG_CONFIG_HOME:-$HOME/.config}/blood-workbench/projects.json
```

The registry contains project definitions and lightweight metadata. Writes should be atomic where practical: write a temporary file in the same directory, then replace the registry. A malformed registry should produce a recoverable error and should not overwrite the original file.

### Project-local context

Default location:

```text
<working-dir>/.blood-workbench/context.md
<working-dir>/.blood-workbench/session.jsonl
```

`context.md` is a human-readable current snapshot containing:

- project purpose
- current status
- completed work
- active task
- decisions
- known problems
- next actions
- last session timestamp

`session.jsonl` is append-only and records structured session events such as project open, tool launch, tool exit, and session summary. It must not capture secrets, shell history, or raw environment variables.

The MVP should ask before creating the project-local `.blood-workbench` directory if the project does not already have one. This avoids surprising writes into an existing repository. A later setting may support an external context directory.

## 8. External process boundary

The initial strategy is to suspend or yield the TUI, run the selected full-screen command in the same terminal and working directory, then restore the TUI after process exit.

Supported launch types:

- Editor: `nvim`
- Git review: `lazygit`
- Terminal: user's configured shell
- Agent: configured command, initially defaulting to an explicit user setting rather than a hard-coded provider

Commands should be represented as executable plus argument list where possible. Shell-string execution should be avoided unless required by Blood's process API, because argument boundaries and quoting become unsafe and unpredictable.

The launcher owns:

1. Validating the working directory.
2. Preparing the child environment.
3. Handing terminal control to the child.
4. Waiting for process completion.
5. Capturing exit status.
6. Restoring the TUI.
7. Returning a success or error result to the controller.

The first technical spike should verify Blood's process and terminal restoration APIs before the UI grows around them.

## 9. UI behavior

### Project selector

- Shows project name, path, last opened time, and basic status.
- Arrow keys or `j`/`k` move selection.
- Enter opens the selected project.
- An explicit Add action registers a directory.
- An explicit Remove action removes only the registry entry, never the project directory.
- Escape exits the application from the top-level screen.

### Project overview

- Shows name and full working directory.
- Shows branch and clean/dirty/unknown state.
- Shows current task and recent session context when available.
- Shows visible actions for Agent, Terminal, Editor, Git Review, and End Session.
- Escape and a visible Back action return to the selector.

### Session summary

- Presents the last session's launched tools and editable summary fields if practical.
- Saves the context only after explicit confirmation.
- Returning without a summary must remain possible; it should record that no summary was provided rather than block the user.

## 10. Error handling

Errors should be values returned to the controller and rendered as user-facing messages. Expected failures include:

- Missing or inaccessible project directory
- Invalid registry file
- Git unavailable or not a Git repository
- Requested external command unavailable
- Child process non-zero exit
- Unable to write context or registry

The application should preserve the last usable state and offer Back or Retry wherever possible. It must not silently replace a registry or context file after a parse or write failure.

## 11. Testing strategy

### Unit tests

- Registry parse, write, add, remove, and duplicate handling
- Project path validation
- Context markdown serialization
- Session JSONL event serialization
- State transitions and Escape/back behavior
- Command construction and launch result handling

### Integration checks

- `blood check`
- `blood test`
- `blood lint`
- `blood build`

### Manual checks

- Register a real directory and reopen it.
- Launch Neovim and lazygit, then return to the workbench.
- Launch a failing command and verify recovery.
- Open a non-Git directory.
- Interrupt or cancel an external tool.
- End a session and resume it in a fresh process.

## 12. Implementation milestones

### Milestone 1: package and UI shell

- Initialize Blood package.
- Add executable entry point.
- Confirm a minimal TUI starts and exits.
- Add selector and overview with in-memory sample project.

### Milestone 2: real project registration

- Add registry persistence.
- Add directory registration and validation.
- Load projects at startup.

### Milestone 3: project status

- Add branch and worktree status through a Git subprocess.
- Render unknown status without blocking non-Git projects.

### Milestone 4: external tools

- Verify process/terminal handoff.
- Launch editor, Git viewer, shell, and configured agent.
- Restore the TUI reliably after exit.

### Milestone 5: session context

- Add context and JSONL session persistence.
- Add session-end summary flow.
- Resume the latest context in the overview.

## 13. Open questions for review

1. Should project-local context creation require confirmation, or should it be automatic for the MVP?
2. Should the default terminal command be `$SHELL`, `zsh`, or a configurable command stored in the registry?
3. Should the first agent default be `codex`, `opencode`, or remain unset until configured?
4. Should context files be project-local only, or should the MVP support an external context directory immediately?
5. Should the workbench exit after an external tool returns, or always restore its own overview screen?

Recommended defaults are confirmation for new project-local context, `$SHELL` for the terminal, no hard-coded agent provider, project-local context, and always restoring the overview screen.
