# mac-claude: a Mac mini dedicated to Claude Code

A Mac mini is handed over to Claude Code and runs unattended. `mac-claude` sets it up. `mac-headless` and `mac-agent-box` do the same job for a different machine, have moved elsewhere, and are removed here. CI shellchecks `mac-headless` but not `mac-claude`.

No ticket covers this.

## What changes

- `mac-claude` (new): logging, SSH, Screen Sharing, no-sleep power settings, a 15-minute health check, Tailscale, Claude Code, mise, Chrome, the Bitwarden CLI, and these Claude-specific parts:
  - `~/.claude/settings.json` skips permission prompts unless `LAPTOP_CLAUDE_PROMPTS=1`, and `~/.claude/CLAUDE.md` briefs Claude on the machine.
  - A SQLite queue (`claude-enqueue`) and a once-a-minute launchd job that starts `claude -p` only when items are due.
  - `imessage-send` and a Messages keep-alive, so the box can text its owner.
  - A daily git backup of notes, config and logs, enabled by `LAPTOP_CLAUDE_BACKUP_REMOTE`.
  - A `~/TODO.md` of manual steps with live status.
- Delete `mac-headless` and `mac-agent-box`.
- `README.md`: add the `mac-claude` entry; remove the `mac-headless` entries (support list, install block, "What it sets up" section).
- `.github/workflows/shellcheck.yml`: replace `mac-headless` with `mac-claude`.
- Known guesses to settle on the mini:
  - The `defaultMode: bypassPermissions` and `skipDangerousModePermissionPrompt` keys in `settings.json`.
  - `claude auth status` as the authenticated probe.
  - The `claude` tmux LaunchAgent only fires at login, so before auto-login the health check's `pgrep -x tmux` alerts on every run. Skip it when no one is logged in (`stat -f %Su /dev/console` is `root`).

## Checks

All on the mini, on a clean account or one that has only run `mac-bluebubbles`. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-claude` exits 0 twice in a row. Pass: both runs show `exit=0` in `~/.laptop/runs.log`.
2. `tmux has-session -t claude` succeeds after logout/login and after a reboot with auto-login on.
3. `claude -p "run: touch ~/claude-workspace/ok"` creates the file with no prompt. With `LAPTOP_CLAUDE_PROMPTS=1` it prompts.
4. `claude-enqueue "hello"` produces a start and an end line in `~/.laptop/logs/dispatch.log` within 90 seconds. Two enqueues with the same source and key leave one pending item. An item with `--delay 300` does not start before 300 seconds.
5. `imessage-send <owner handle> "test"` arrives on the owner's phone.
6. With `LAPTOP_CLAUDE_BACKUP_REMOTE` set to a private repo, the 03:00 job (or `launchctl kickstart`) pushes a commit.
7. `/var/log/laptop-health.log` gets a line within 15 minutes with `alerts=none` once the session exists, and no tmux alert before login.
8. CI shellcheck passes on `mac-claude`, and `grep -rn 'mac-headless\|mac-agent-box'` finds nothing outside `docs/plans/`.

## Open questions

- Keep the `claude` tmux session? It lets you attach over SSH and watch the box. Recommend keep: the Claude desktop app shows only sessions it started, not the dispatcher's `claude -p` runs or a job in progress, while `tmux attach -t claude` shows the shell directly. If you never intend to watch, drop the LaunchAgent and the health-check line.
- Run Claude under its own non-admin macOS user? Recommend no for now: it limits what a misbehaving session can touch, but it complicates auto-login and the Accessibility/Screen Recording grants.
