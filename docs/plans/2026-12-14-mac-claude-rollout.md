# Roll out mac-claude and remove mac-headless and mac-agent-box

`mac-claude` (PR #47) sets up a Mac mini as a dedicated Claude Code box, but it has never run on a Mac and carries several guesses about Claude Code and macOS behavior. `mac-headless` and `mac-agent-box` do the same job for a different machine and have moved elsewhere, so they are dead weight here. CI shellchecks `mac-headless` but not `mac-claude`.

No ticket covers this; it follows from #47.

## What changes

- `mac-claude`: fix whatever the mini run (see Checks) shows. Known guesses to settle:
  - `defaultMode: bypassPermissions` and `skipDangerousModePermissionPrompt` in `~/.claude/settings.json`. Confirm against the installed Claude Code; correct the keys if they differ.
  - `claude auth status` as the "authenticated" probe. Replace with whatever the installed CLI supports.
  - The `claude` tmux LaunchAgent only fires at login, so before auto-login is set up there is no session, and the health check's `pgrep -x tmux` alerts on every run. Skip that check when no one is logged in (`stat -f %Su /dev/console` is `root`).
- Delete `mac-headless` and `mac-agent-box`.
- `README.md`: remove the `mac-headless` entries (the support list, the install block, and the "What it sets up" section); add the `mac-claude` entry (from #47).
- `.github/workflows/shellcheck.yml`: replace `mac-headless` with `mac-claude` in the file list.

## Checks

All on the mini, a clean account or one that has only run `mac-bluebubbles`. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-claude` exits 0, twice in a row (idempotent). Pass: both runs `exit=0` in `~/.laptop/runs.log`.
2. `tmux has-session -t claude` succeeds after logout/login and after reboot with auto-login on.
3. `claude -p "run: touch ~/claude-workspace/ok"` creates the file with no permission prompt. Repeat with `LAPTOP_CLAUDE_PROMPTS=1` and confirm it prompts.
4. `LAPTOP_CLAUDE_SUDO=1`: `sudo -n true` succeeds, and `visudo -cf` on a malformed file fails so the guard would refuse it.
5. `/var/log/laptop-health.log` gets a line within 15 minutes with `alerts=none` once the session exists, and no tmux alert before login.
6. CI shellcheck passes on `mac-claude`, and no workflow or README line references a deleted script (`grep -rn 'mac-headless\|mac-agent-box'` finds nothing outside `docs/plans/`).

## Open questions

- Skip Claude Code permission prompts by default? Recommend yes, with `LAPTOP_CLAUDE_PROMPTS=1` as the opt-out: with nobody at the keyboard, a prompt would stall the session until you notice.
- Run Claude under its own non-admin macOS user? Recommend no for now: it limits what a misbehaving session can touch, but it complicates auto-login and the Accessibility/Screen Recording grants.
