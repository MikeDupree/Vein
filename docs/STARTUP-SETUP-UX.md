# Startup setup UX test

Vein checks for supported agent CLIs before showing the project workspace.
The check uses the inherited `PATH`; Vein does not store or proxy agent
credentials.

## No-agent first run

1. Start Vein with `blood run` from a shell where neither `codex` nor `claude`
   is available on `PATH`.
2. Confirm the `VEIN STARTUP` / `SETUP CHECK` screen appears.
3. Confirm the project selector is not reachable.
4. Install or configure Codex or Claude in another terminal.
5. Return to Vein and press `R` to rescan.
6. Confirm the newly available agent is shown and press `Enter` to continue.

## Ready first run

1. Start Vein from a shell where `codex` is available on `PATH`.
2. Confirm the startup screen reports Codex as available.
3. Press `Enter` and confirm the project selector opens.
4. Verify that the selected agent is persisted in:

   ```text
   ~/.config/vein.json
   ```

When both Codex and Claude are available, Codex is currently the default.
