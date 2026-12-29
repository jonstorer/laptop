# mac-openclaw: a Mac mini that runs OpenClaw

A Mac mini runs OpenClaw, a gateway daemon that acts as a persistent agent, and is reached over Telegram. `mac-openclaw` is a standalone script that builds the whole box from a fresh macOS account, and rerunning it on a box that has died rebuilds it.

No ticket covers this.

## Design

- **Host:** an Apple Silicon Mac mini, separate from the one `mac-bluebubbles` sets up.
- **Agent runtime:** OpenClaw's gateway runs as a launchd daemon. Chat channels, cron and heartbeats come from OpenClaw.
- **Briefing:** the OpenClaw workspace holds an `AGENTS.md` that describes the machine and tells the agent to act without checking in first.
- **Channel:** Telegram. It needs a bot token from BotFather and no Apple ID on the box.
- **Models:**
  - The main agent is Claude, signed in during `openclaw onboard`. If a subscription login is refused, onboarding takes an Anthropic API key or an OpenRouter key instead, with no script change.
  - Jev 1.16 (OpenRouter `typesafe/jev-1.16`) is a decision and classification model, not a chat model, so it cannot be the main model. It is a skill the agent calls for fast, cheap choices (routing, classifying). It needs an OpenRouter key, which also gives access to other cheap models.

## What the script sets up

Every step is idempotent and skipped when already done.

- **Run record:** a full per-run log, with a command trace, in `~/.laptop/logs` (mode 600, newest 20 kept), and one line per run in `~/.laptop/runs.log`.
- **Remote access:** SSH, Screen Sharing and Tailscale (formula, with `tailscaled` as a boot-time daemon).
- **Always on:** no-sleep power settings, automatic restart after power loss or a freeze, and automation-friendly macOS defaults.
- **Health check:** a 15-minute launch daemon that logs disk, swap, power and gateway status to `/var/log/laptop-health.log`.
- **Tools:**
  - Homebrew formulae `bitwarden-cli`, `cliclick`, `curl`, `fd`, `gh`, `git`, `htop`, `jq`, `mise`, `ripgrep`, `shellcheck`, `tailscale`, `tmux`, `uv`, `wget` and `yq`
  - the `google-chrome` cask
  - Node LTS and the latest Python through mise
- **Claude:** the Claude Code CLI from the native installer, with a `~/.claude/settings.json` (model, theme, bypass-permissions mode and its prompt skip, push notifications). The Claude desktop app and Claude Duet are installed as login items, by cask when one exists and as a TODO.md item otherwise.
- **OpenClaw:**
  - installs OpenClaw with the official installer in non-interactive mode (no onboarding, no prompts)
  - seeds `AGENTS.md` in the OpenClaw workspace
  - installs the Jev skill: a small script plus a `SKILL.md` that call the OpenRouter chat-completions endpoint with `typesafe/jev-1.16`. The key is read from OpenClaw's config or environment, never from the repo.
- **`~/TODO.md`:** manual steps with live status: `openclaw onboard` with daemon install, Telegram bot token and pairing, OpenRouter key, and sign-ins for Claude, `gh`, `bw` and Tailscale.
- **Not restored:** project data in `~/claude-workspace`. It is not in the repo.

The repo is public, so the script holds no hostnames, handles or tokens. Specifics come from environment variables. The daemon-install flag, the workspace path and the skill format are checked against the current OpenClaw docs while building.

## Repo changes

- `mac-openclaw` (new).
- `README.md`: the support-list entry, install block and "What it sets up" section for `mac-openclaw`.
- `.github/workflows/shellcheck.yml`: add `mac-openclaw`.
- Remove the previous mini script and its plan, so `mac-openclaw` is the only script for this box.

## Checks

All on the mini. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-openclaw` exits 0 twice in a row on the mini. Pass: both runs show `exit=0` in `~/.laptop/runs.log`.
2. After onboarding, the gateway runs under launchd. It comes back within a minute of being killed, and after a reboot with auto-login on.
3. A Telegram message to the bot gets a reply, and a cron or heartbeat job sends a message unprompted.
4. Asked to use Jev to pick between two options, the agent calls the skill and gets a choice back. The OpenRouter activity page shows the call.
5. `/var/log/laptop-health.log` gets a line within 15 minutes with `alerts=none` with the gateway up, and an alert with it stopped.
6. With one Homebrew formula uninstalled and `~/.claude/settings.json` deleted, `sh mac-openclaw` restores both.
7. CI shellcheck passes on `mac-openclaw`, and the README and workflow list no other script for this box.

## Open questions

- Run OpenClaw under its own non-admin macOS user? Recommend no: it limits what a misbehaving session can touch, but it complicates auto-login and the Accessibility and Screen Recording grants.
- Does a Claude subscription login keep working for a third-party agent? Anthropic's terms limit subscription logins to its own apps and Claude Code. If it stops working, the fallback is an API key or OpenRouter, billed per token.
