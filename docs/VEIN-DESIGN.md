# Vein --- Design Overview

> The lifeblood of your development workflow.

## Product identity

**Name:** Vein\
**Executable:** `vein`\
**Category:** Project-centric terminal workbench for AI-assisted development.

Vein acts as a conduit between projects, AI agents, and existing development tools. Its identity draws on gothic and vampiric imagery without becoming a novelty interface. The aesthetic should be dark, restrained, sophisticated, and functional.

## Purpose

Vein owns project selection and session context while delegating coding, editing, terminal, and Git operations to existing command-line tools. It coordinates tools rather than replacing them.

### MVP workflow

1.  Launch Vein.
2.  Select or register a project directory.
3.  View project status and resumable context.
4.  Launch an agent, terminal, Neovim, or lazygit in that directory.
5.  Return to Vein when the external tool exits.
6.  End the session and persist a concise resume context.

### Non-goals

Vein does not implement an AI client, Git client, editor, or shell.

## Visual identity

The interface should evoke gothic atmosphere through colour, contrast, typography, and restraint rather than elaborate decoration.

  Colour     Hex         Intended use
  ---------- ----------- ---------------------------------------
  Obsidian   `#100D10`   Primary background
  Crypt      `#21191F`   Secondary surfaces and panels
  Blood      `#8B1E2D`   Brand accents and decorative elements
  Crimson    `#C44555`   Active selection and emphasis
  Bone       `#E6DEDB`   Primary text

These colours are proposed defaults for true-colour terminals. Ensure readable contrast, especially for focused controls, and provide suitable fallbacks for limited terminal palettes. Do not rely on colour alone to communicate status.

### Logo and typography

-   Wordmark: `VEIN`, uppercase with generous letter spacing.
-   Symbol: a stylized V with subtle branching veins.
-   Brand typography: restrained gothic-inspired serif lettering where supported.
-   TUI typography: the user's terminal monospace font; prioritize legibility.
-   Prefer simple borders, generous spacing, and minimal ornamentation.

## Interface principles

-   Keyboard-first navigation with clear focus and discoverable shortcuts.
-   Projects are the primary organizational unit.
-   Session context should be easy to inspect and resume.
-   External tools should feel like natural extensions of the workbench.
-   Use practical labels such as Projects, Agents, Sessions, and Context rather than obscure gothic terminology.
-   Preserve terminal conventions and avoid unnecessary visual noise.

## Proposed CLI

``` sh
vein              # Launch the workbench
vein init         # Register the current project
vein resume       # Resume the last session
vein status       # Display session status
vein config       # Configure integrations
```

These subcommands are design proposals, not committed MVP requirements. The primary entry point is `vein`.

## Project description

Vein is a project-centric terminal workbench for AI-assisted development. Orchestrate agents, manage sessions, preserve context, and bring your existing development tools together.

## Naming considerations

Keep the product name simply **Vein**, without AI, TUI, or Workbench suffixes. Verify executable, repository, package, and trademark availability before public release. Availability has not yet been checked.
