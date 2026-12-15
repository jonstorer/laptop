# Roll out mac-claude and retire its overlap with mac-agent-box

`mac-claude` (PR #47) sets up a Mac mini as a dedicated Claude Code box, but it has never run on a Mac, and `main` already has `mac-agent-box` (#46), a copy of `mac-headless` with the same goal. Two scripts for one job will drift, and the unverified one carries several guesses about Claude Code and macOS behavior.

No ticket covers this; it follows from #47.

## What changes

- `mac-claude`: fix whatever the mini run (see Checks) shows. Known guesses to settle:
  - `skipDangerousModePermissionPrompt` and `defaultMode: bypassPermissions` in `~/.claude/settings.json` (line ~395). Confirm against the installed Claude Code; correct the keys if they differ.
  - `claude auth status` (line ~516) as the "authenticated" probe. Replace with whatever the installed CLI supports.
  - The `claude` tmux LaunchAgent only fires at login, so before auto-login is set up it won't exist. The health check (`pgrep -x tmux`, line ~261) would alert on every run until then; have it skip the check when no GUI session exists (`stat -f %Su /dev/console` is `root`).
- `mac-agent-box`: delete it after `mac-claude` passes the checks, unless the open question below says otherwise.
- `README.md`: `mac-agent-box` is not documented there, so only add the `mac-claude` entry (already in #47). If `mac-agent-box` stays, document the difference in one line.

## Checks

All on the mini, a clean account or one that has only run `mac-bluebubbles`. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-claude` exits 0, twice in a row (idempotent). Pass: both runs `exit=0` in `~/.laptop/runs.log`.
2. `tmux has-session -t claude` succeeds after logout/login and after reboot with auto-login on.
3. `claude` starts non-interactively with no permission prompt: `claude -p "run: touch ~/claude-workspace/ok"` creates the file. Repeat with `LAPTOP_CLAUDE_PROMPTS=1` and confirm it prompts.
4. `LAPTOP_CLAUDE_SUDO=1`: `sudo -n true` succeeds; a malformed sudoers file is never installed (run `visudo -cf` on a bad file to confirm the guard).
5. `/var/log/laptop-health.log` gets a line within 15 minutes with `alerts=none` once the session exists, and no tmux alert before login.
6. CI shellcheck passes on `mac-claude` (shellcheck isn't installed on the dev laptop, so CI is the first run).

## Open questions

- Keep `mac-agent-box` or delete it? Recommend delete: it is an unmodified copy of `mac-headless`, undocumented, and `mac-claude` covers its use. Deleting it also removes a script nobody has run.
- Skip permission prompts by default? Recommend keep the default as is: nobody is at the keyboard, and `LAPTOP_CLAUDE_PROMPTS=1` is the escape hatch. The cost is that a prompt-injected session has full run of the box.
- Separate non-admin macOS user for Claude? Recommend no for now: it complicates auto-login and Accessibility/Screen Recording grants. Revisit if the box starts holding anything valuable.
