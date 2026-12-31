# Blood Workbench — Project Context

## Handoff

This is a new project. The goal is to build a Blood TUI that acts as a project-centric development workbench for AI-assisted coding.

The user will start a fresh AI development session from this directory. Read this document before making design or implementation decisions.

## Product goal

The app should make it easy to move between several coding projects and resume work with the right context. A user selects a project based on a working directory, opens a project overview, and then switches between agent chat/prompting, a terminal, Neovim, and Git review.

The desired workflow is:

1. Start the workbench.
2. See a list of registered projects and choose one, such as `village-sim`.
3. Enter a project overview screen showing its path, current branch, dirty state, recent session, and progress.
4. Use hotkeys to open:
   - AI agent chat/prompting
   - terminal
   - Neovim (the default editor)
   - lazygit or another Git/diff viewer
5. Press Escape or a Back action to return to the project overview.
6. End the session with a button or hotkey. The app records what happened and what should be resumed next time.
7. Return later, select the project again, and resume from its project context and previous agent session.

The user wants to ask things such as:

- “Do this thing.”
- “Review the code changes.”
- “Review the project files.”
- “Continue the previous work.”

## What already exists

There is no known single mature application that provides the exact complete workflow above.

Existing tools should be orchestrated rather than reimplemented initially:

- OpenCode: closest existing agent-oriented terminal UI, with sessions, tabs, and diffs.
- Codex CLI, Claude Code, or Aider: possible AI backends. They already handle coding-agent behavior, prompts, file edits, and session history to varying degrees.
- Neovim: default editor.
- lazygit: Git status, staging, commits, branches, and strong diff review.

The workbench is valuable because it provides the missing project launcher, unified navigation, project metadata, session lifecycle, and Blood-native UI.

## Scope for the first MVP

Build a small, dependable vertical slice before adding polish:

1. Blood package and executable entry point.
2. Project registry stored in a simple local file.
3. Project selection screen.
4. Project overview screen.
5. Register a project from an existing working directory.
6. Launch Neovim in the selected directory.
7. Launch lazygit in the selected directory.
8. Launch a configured agent command in the selected directory.
9. Persist a project context file and update it when ending a session.
10. Make Escape/back navigation reliable.

Do not build an AI model client, Git implementation, or full editor inside the first version. Spawn and supervise existing CLI tools where possible.

## Suggested data model

Keep the initial data model intentionally simple. A possible registry location is:

```text
${XDG_CONFIG_HOME:-$HOME/.config}/blood-workbench/projects.json
```

Each project could contain:

```text
id
name
working_dir
agent_command
editor_command
git_command
last_opened_at
last_session_id
status
```

Store project-local context in a hidden directory that does not pollute the source repository unless the user chooses that behavior:

```text
<working-dir>/.blood-workbench/context.md
<working-dir>/.blood-workbench/session.jsonl
```

The context document should summarize:

- project purpose
- current status
- completed work
- active task
- decisions made
- known problems
- next recommended actions
- last session timestamp

The session log can record prompts, agent summaries, commands launched, and session end notes. Avoid storing secrets or API keys.

## Suggested screens

### Project selector

- Registered project list
- Working directory
- last opened time
- simple add/remove/open actions
- keyboard navigation

### Project overview

- project name and path
- Git branch and clean/dirty state
- current task and progress from context.md
- recent session summary
- action buttons/hotkeys for Agent, Terminal, Editor, Git Review, and End Session

### Agent screen

Initially this may simply launch or embed a selected external agent CLI. The workbench should own the project directory and be able to resume the configured agent session. A later version can provide an integrated chat pane.

### Review screen

Initially launch lazygit in the project directory. A later version may add a read-only diff summary or an AI review action.

## Architecture direction

Use a small state machine rather than deeply nested callbacks. For example:

```text
AppState
  ProjectSelector
  ProjectOverview(project_id)
  Launching(tool, project_id)
  SessionSummary(project_id)
```

Separate these responsibilities:

- domain: projects, sessions, context, and status
- persistence: registry and project-local files
- process launching: Neovim, lazygit, terminal, and agent commands
- UI: screens, key handling, layout, and theme

The external process boundary is the main technical risk. Investigate Blood's process/PTY capabilities early. If embedding a full-screen child process is difficult, the MVP can temporarily suspend the TUI, run the child process in the terminal, and restore the TUI when it exits.

## Blood environment

The sibling project should use the installed Blood toolchain. Blood is available at:

```text
/Users/michaeldupree/.blood/bin/blood
```

The shell PATH was configured in the user's shell startup files, but development commands should verify that `blood` is available.

The existing Blood village simulator demonstrates the current working style and package setup. It is at:

```text
/Users/michaeldupree/dev/github/village-sim
```

Its current TUI uses Blood packages `tui`, `terminal`, and `ui.tokens`, and has passed `blood check`, `blood test`, `blood lint`, and `blood build`.

## UX decisions

- Escape should mean Back when inside a project screen.
- There should be a visible Back action as well as the keyboard shortcut.
- The project selector should never lose the selected working directory silently.
- Launching an external tool should be explicit and reversible.
- Ending a session should not automatically commit, delete, or overwrite code.
- The app should show whether the project is clean, dirty, or has untracked files.
- The user should be able to configure the agent command instead of hard-coding one provider.

## Non-goals for the first version

- Building a new AI model integration.
- Replacing Git or lazygit.
- Implementing a full text editor.
- Supporting multiple simultaneous agents.
- Remote project synchronization.
- Automatic commits or destructive cleanup.
- A GUI frontend.

## Development approach

Work in small committable sections. After each section:

1. Run the relevant Blood checks.
2. Exercise the TUI manually when the change affects navigation.
3. Commit the working section.
4. Record important decisions or unfinished work here or in a separate changelog.

Begin by inspecting Blood's available packages and process/PTY APIs, then create the smallest selector-to-overview vertical slice with hard-coded sample data before adding persistence.

