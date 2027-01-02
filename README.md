<p align="center">
  <img src="assets/banner.svg" alt="Vein — the developer workbench" width="640">
</p>

# Vein

Vein is a project-centric terminal workbench for AI-assisted development. It brings project selection, session context, and existing development tools together without trying to replace the agent, editor, shell, or Git client you already use.

> Orchestrate agents, manage sessions, preserve context, and keep your projects close at hand.

## Status

Vein is an early MVP built in [Blood](https://github.com/anomalyco/blood). The current vertical slice loads a persisted project registry and provides a keyboard-driven project selector and overview screen. The project is actively being developed in public.

## Current functionality

- Blood package and executable entry point.
- JSON project registry under the user's configuration directory.
- Stable project IDs with registration, lookup, and removal domain operations.
- Startup registry loading with first-run handling.
- Project selector with J/K navigation.
- Project registration through an interactive working-directory field.
- Project removal from the registry without deleting project files.
- Enter-to-open project overview and Escape-to-back navigation.
- Headless TUI rendering and interaction coverage through `tui.TestApp`.

The selector displays an empty state when no projects are registered. Filesystem error messaging, Git status, external tool launching, and session context persistence are tracked in the [open issues](https://github.com/MikeDupree/bloodbench/issues).

## MVP workflow

The intended workflow is:

1. Start Vein.
2. Select or register a project directory.
3. Review project status and resumable context.
4. Launch an agent, terminal, Neovim, or lazygit in that directory.
5. Return to Vein after the external tool exits.
6. End the session and save a concise resume context.

## Quick start

Requirements:

- Blood 0.0.28 or the compatible toolchain declared by the package.
- A macOS terminal with a true-colour capable TUI.

From the repository:

```sh
blood check
blood test
blood run
```

Current controls:

- `j` / `k` or arrow keys — move through projects
- `Enter` — open the selected project
- `a` — add a project
- `r` — remove the selected project from the registry
- `${prefix}` then `e` — open the editor
- `${prefix}` then `g` — review Git changes
- `${prefix}` then `t` — open a terminal
- `${prefix}` then `f` — finish the workspace session
- Tasks pane `A` — toggle automatic worker pickup
- Tasks pane `R` — run the selected task explicitly
- `Esc` — return to the selector or quit
- `q` — quit

Workspace tool actions use a prefix so navigation keys cannot accidentally launch a
terminal or editor. The default prefix is `Cmd+B`; configure it in `vein.json` as
`"command_prefix": "cmd+b"`. The supported values are `cmd+b`, `super+b`,
`ctrl+b`, `alt+b`, and `meta+b`.

## Configuration

User settings are stored in strict JSON at:

```text
${XDG_CONFIG_HOME:-$HOME/.config}/vein.json
```

For example, to use `~/dev/github` as the project-root autocomplete source:

```json
{
  "projects": {
    "root": "~/dev"
  },
  "command_prefix": "cmd+b",
  "auto_start_workers": true
}
```

Set `auto_start_workers` to `false` when you want to plan and approve tasks
without starting implementation workers. Use `A` in the Tasks pane to toggle
the gate during a session; use `R` to start one selected task deliberately.

The root is read when Vein starts. In the registration screen, use `Tab` to complete from discovered entries; explicit absolute paths remain supported.

## Project layout

- [`main.blood`](main.blood) — application state machine and entry point
- [`app.blood`](app.blood) — controller and registry lifecycle
- [`ui.blood`](ui.blood) — selector, overview, and TUI event handling
- [`project.blood`](project.blood) — project domain model
- [`registry.blood`](registry.blood) — in-memory project registry
- [`registry_store.blood`](registry_store.blood) — JSON persistence
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — technical architecture and MVP boundaries
- [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) — product context and design direction
- [`docs/VEIN-DESIGN.md`](docs/VEIN-DESIGN.md) — visual identity and UX principles
- [`docs/CODEX-SESSION-UX.md`](docs/CODEX-SESSION-UX.md) — manual embedded Codex session test
- [`docs/STARTUP-SETUP-UX.md`](docs/STARTUP-SETUP-UX.md) — manual first-run agent setup test
- [`achievements.json`](achievements.json) — versioned, append-only project milestones

## Achievement data contract

`achievements.json` is presentation-agnostic source data for the future Vein
project-growth page. Its top-level `schema_version` allows migrations, while
each achievement uses a stable `id`, ISO-8601 `date`, and string `status` so
the contract can grow without coupling the data to the TUI or a web framework.
`evidence` is optional and contains `{ "label", "url" }` references when a
milestone has a useful issue, pull request, or other artifact.

## Roadmap

The current work is tracked in GitHub issues:

- [Project registration and removal controls](https://github.com/MikeDupree/bloodbench/issues/1)
- [Headless UX coverage](https://github.com/MikeDupree/bloodbench/issues/2)
- [Friendly project and registry errors](https://github.com/MikeDupree/bloodbench/issues/3)
- [Git status provider](https://github.com/MikeDupree/bloodbench/issues/4)
- [External process launcher](https://github.com/MikeDupree/bloodbench/issues/5)
- [Project context and session summaries](https://github.com/MikeDupree/bloodbench/issues/6)

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before making changes. Until `v0.0.1`, work is issue-scoped and may be committed directly to `main`; the pull-request workflow resumes after the prototype milestone.
