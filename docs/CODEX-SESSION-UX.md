# Codex session UX test

This is the first manual test for the embedded agent pane. It uses the
installed `codex` CLI and its existing local authentication; Vein does not
store or proxy credentials.

## Run

From the repository:

```sh
blood check
blood test
blood run
```

## Verify

1. Select a registered project and press `Enter` to open its overview.
2. Press `Enter` again. The `CODEX AGENT` pane should appear and focus should
   move into it.
3. Wait for Codex to start, then type a small prompt such as `pwd` and press
   `Enter`. The response should appear in the pane.
4. Press `Esc`. The pane should remain visible, but focus should return to
   Vein. Press `Enter` again to resume agent focus without starting a second
   process.
5. Resize the terminal and confirm the pane remains usable.
6. Exit Codex from inside the pane and confirm Vein shows an exit status and
   remains navigable.

If Codex cannot start, verify that `codex` is available on `PATH` in the same
terminal where Vein is launched and that the normal Codex CLI works there.
