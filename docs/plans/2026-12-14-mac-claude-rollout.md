# mac-claude: a Mac mini dedicated to Claude Code

A Mac mini is handed over to Claude Code and runs unattended. `mac-claude` sets it up. `mac-headless` and `mac-agent-box` do the same job for a different machine, have moved elsewhere, and are removed here. CI shellchecks `mac-headless` but not `mac-claude`.

No ticket covers this.

## What changes

- `mac-claude` (new): logging, SSH, Screen Sharing, no-sleep power settings, a 15-minute health check, Tailscale, Claude Code, mise, Chrome, the Bitwarden CLI, and these Claude-specific parts:
  - `~/.claude/settings.json` skips permission prompts unless `LAPTOP_CLAUDE_PROMPTS=1`, and `~/.claude/CLAUDE.md` briefs Claude on the machine.
  - Two always-on tmux sessions. `claude` runs interactive Claude Code with Remote Control, resuming one fixed conversation (a UUID kept in `~/.config/claude-box/session-id`, so the dispatcher's `claude -p` runs are never picked up). `claude-rc` runs `claude remote-control --spawn same-dir --capacity 4 --continue` so new sessions can be started from the Claude iOS app and claude.ai/code. A supervisor in each restarts Claude with backoff (5s doubling to 60s) and logs each restart with its exit code to `~/.laptop/logs`; a once-a-minute launchd job re-creates a missing session. `same-dir` because `~/claude-workspace` holds several projects and is not a git repository, which rules out `worktree`; capacity 4 because the default of 32 is far beyond 16GB. `--continue` reattaches to the sessions the server last recorded (the CLI help says about 4 hours); if the server exits within 15 seconds with it, the supervisor starts it again without.
  - A SQLite queue (`claude-enqueue`) and a once-a-minute launchd job that starts `claude -p` only when items are due.
  - `imessage-send` and a Messages keep-alive, so the box can text its owner.
  - A daily git backup of notes, config and logs, enabled by `LAPTOP_CLAUDE_BACKUP_REMOTE`.
  - A `~/TODO.md` of manual steps with live status.
- Delete `mac-headless` and `mac-agent-box`.
- `README.md`: add the `mac-claude` entries (support list, install block, "What it sets up" section); remove the `mac-headless` ones.
- `.github/workflows/shellcheck.yml`: replace `mac-headless` with `mac-claude`.
- Known guesses to settle on the mini:
  - The `defaultMode: bypassPermissions` and `skipDangerousModePermissionPrompt` keys in `settings.json`.
  - `claude auth status` as the authenticated probe.
  - `claude --resume <uuid>` with `--remote-control`, and `--session-id` for a first run, are taken from the CLI help and docs; whether `--session-id` on an existing UUID errors is undocumented, so the supervisor only uses it when no saved conversation exists.
  - Whether `--continue` is accepted together with `--spawn` and `--capacity` is not in the CLI help; the fallback covers a rejection.
  - `claude remote-control` is expected to start with `--permission-mode` taken from `settings.json`; the CLI help lists the flag but does not say how it combines with the setting.

## Checks

All on the mini, on a clean account or one that has only run `mac-bluebubbles`. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-claude` exits 0 twice in a row. Pass: both runs show `exit=0` in `~/.laptop/runs.log`.
2. Always-on sessions, each of these on the mini:
   - Killing the `claude` process brings it back within a minute with `--resume` on the same UUID, and the conversation history is intact.
   - `tmux kill-server` brings both sessions back within a minute, with one `claude` and one `claude remote-control` process.
   - After a reboot with auto-login on, both sessions are back and the conversation is the same.
   - Running `sh mac-claude` twice leaves one session and one process each, and replaces an existing plain-shell `claude` session.
   - After `claude-rc` is restarted within 4 hours, a session started from the app earlier is reattached; after 4 hours, or if `--continue` is rejected, the server starts without it (see `~/.laptop/logs/claude-rc.log`).
   - Both sessions show up in the Claude iOS app / claude.ai/code, and a session started from there runs in `~/claude-workspace`.
3. `claude -p "run: touch ~/claude-workspace/ok"` creates the file with no prompt. With `LAPTOP_CLAUDE_PROMPTS=1` it prompts.
4. `claude-enqueue "hello"` produces a start and an end line in `~/.laptop/logs/dispatch.log` within 90 seconds. Two enqueues with the same source and key leave one pending item. An item with `--delay 300` does not start before 300 seconds.
5. `imessage-send <owner handle> "test"` arrives on the owner's phone.
6. With `LAPTOP_CLAUDE_BACKUP_REMOTE` set to a private repo, the 03:00 job (or `launchctl kickstart`) pushes a commit.
7. `/var/log/laptop-health.log` gets a line within 15 minutes with `alerts=none` with both sessions running, and an alert for each of: no login session, a missing session, and no `claude` inside a session.
8. CI shellcheck passes on `mac-claude`, and `grep -rn 'mac-headless\|mac-agent-box'` finds nothing outside `docs/plans/`.

## Open questions

- Capacity 4 for `claude-rc`: recommend keep until you see how much memory a session uses on the mini, then raise it.
- Run Claude under its own non-admin macOS user? Recommend no for now: it limits what a misbehaving session can touch, but it complicates auto-login and the Accessibility/Screen Recording grants.
