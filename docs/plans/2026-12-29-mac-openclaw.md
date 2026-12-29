# mac-openclaw: a Mac mini that runs OpenClaw

A Mac mini runs OpenClaw, a gateway daemon that acts as a persistent agent, and is reached over Telegram. `mac-openclaw` sets it up and replaces `mac-claude`.

No ticket covers this.

## Design

- **Host:** an Apple Silicon Mac mini, separate from the one `mac-bluebubbles` sets up.
- **Agent runtime:** OpenClaw's gateway runs as a launchd daemon. Chat channels, cron and heartbeats come from OpenClaw, so the box has no tmux supervisors, Remote Control or job queue.
- **Briefing:** the OpenClaw workspace holds an `AGENTS.md` that describes the machine and tells the agent to act without checking in first.
- **Channel:** Telegram. It needs a bot token from BotFather and no Apple ID on the box. iMessage is not set up.
- **Models:**
  - The main agent is Claude, signed in during `openclaw onboard`. If a subscription login is refused, onboarding takes an Anthropic API key or an OpenRouter key instead, with no script change.
  - Jev 1.16 (OpenRouter `typesafe/jev-1.16`) is a decision and classification model, not a chat model, so it cannot be the main model. It is a skill the agent calls for fast, cheap choices (routing, classifying). It needs an OpenRouter key, which also gives access to other cheap models.

## What changes

- `mac-openclaw` (new) does everything `mac-claude` does, so rerunning it rebuilds a dead box, except the parts listed under "Dropped" below. It keeps:
  - full-run capture and run logging
  - SSH, Screen Sharing, automation-friendly macOS defaults, and no-sleep power settings with restart after power loss or a freeze
  - a 15-minute health check, whose service check is the OpenClaw gateway
  - Homebrew with all of `mac-claude`'s formulae (including the Bitwarden CLI), Chrome, mise with Node LTS
  - Tailscale
  - a `~/TODO.md` of manual steps with live status, and the run summary
  - the Claude Code CLI from the native installer, with `~/.claude/settings.json` (model, theme, bypass-permissions mode and its prompt skip, push notifications)
  - the Claude desktop app and Claude Duet as login items, by cask when one exists and as a TODO.md item with live status otherwise
  - logins and tokens (Claude, `gh`, `bw`, Tailscale) stay manual TODO.md items
- Dropped from `mac-claude`, because OpenClaw replaces them: the `claude` and `claude-rc` tmux sessions with their supervisors and launch agent, Remote Control, the SQLite queue and its dispatcher, `imessage-send` and the Messages keep-alive, the git backup job, and the Claude-specific briefing in `~/.claude/CLAUDE.md`. `ps5-responder` and the rest of `~/claude-workspace` are not restored.
- OpenClaw parts of `mac-openclaw` (new):
  - installs OpenClaw with the official installer in non-interactive mode (no onboarding, no prompts)
  - seeds `AGENTS.md` in the OpenClaw workspace
  - installs the Jev skill: a small script plus a `SKILL.md` that call the OpenRouter chat-completions endpoint with `typesafe/jev-1.16`. The key is read from OpenClaw's config or environment, never from the repo.
  - TODO.md items with live status: `openclaw onboard` with daemon install, Telegram bot token and pairing, OpenRouter key
- Delete `mac-claude` and `docs/plans/2026-12-14-mac-claude-rollout.md`.
- `README.md`: replace the `mac-claude` support-list entry, install block and "What it sets up" section with `mac-openclaw`.
- `.github/workflows/shellcheck.yml`: replace `mac-claude` with `mac-openclaw`.
- The repo is public, so the script holds no hostnames, handles or tokens. Specifics come from environment variables.
- Settled against the current OpenClaw docs while building: the daemon-install flag, the workspace path, and the skill format.

## Checks

All on the mini. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-openclaw` exits 0 twice in a row on the mini. Pass: both runs show `exit=0` in `~/.laptop/runs.log`.
2. After onboarding, the gateway runs under launchd. It comes back within a minute of being killed, and after a reboot with auto-login on.
3. A Telegram message to the bot gets a reply, and a cron or heartbeat job sends a message unprompted.
4. Asked to use Jev to pick between two options, the agent calls the skill and gets a choice back. The OpenRouter activity page shows the call.
5. `/var/log/laptop-health.log` gets a line within 15 minutes with `alerts=none` with the gateway up, and an alert with it stopped.
6. With one Homebrew formula uninstalled and `~/.claude/settings.json` deleted, `sh mac-openclaw` restores both.
7. CI shellcheck passes on `mac-openclaw`, and `grep -rn mac-claude` finds nothing outside git history.

## Open questions

- Run OpenClaw under its own non-admin macOS user? Recommend no: it limits what a misbehaving session can touch, but it complicates auto-login and the Accessibility and Screen Recording grants.
- Does a Claude subscription login keep working for a third-party agent? Anthropic's terms limit subscription logins to its own apps and Claude Code. If it stops working, the fallback is an API key or OpenRouter, billed per token.
