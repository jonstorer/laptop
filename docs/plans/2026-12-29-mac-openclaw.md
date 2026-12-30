# mac-openclaw: a Mac mini that runs OpenClaw

A Mac mini runs OpenClaw, a gateway daemon that acts as a persistent agent, and is reached over Telegram. `mac-openclaw` is a standalone script that builds the whole box from a fresh macOS account, and rerunning it on a box that has died rebuilds it.

No ticket covers this.

## Design

- **Host:** an Apple Silicon Mac mini.
- **Agent runtime:** OpenClaw's gateway runs as a launchd daemon. Chat channels, cron and heartbeats come from OpenClaw.
- **Briefing:** after onboarding creates OpenClaw's own `AGENTS.md`, the script appends a "This machine" section, once, that describes the box and tells the agent to act without checking in first. Rerunning the script after onboarding adds it.
- **Channel:** Telegram. It needs a bot token from BotFather and no Apple ID on the box.
- **Models:**
  - The main agent is Claude, signed in during `openclaw onboard`. If a subscription login is refused, onboarding takes an Anthropic API key or an OpenRouter key instead, with no script change.

## What the script sets up

Every step is idempotent and skipped when already done.

- **Run record:** a full per-run log, with a command trace, in `~/.laptop/logs` (mode 600, all kept), and one line per run in `~/.laptop/logs/runs.log`.
- **Remote access:** SSH, Screen Sharing and Tailscale (formula, with `tailscaled` as a boot-time daemon). The public keys on the repo owner's GitHub account are installed in a marked block of `~/.ssh/authorized_keys`, replaced on every run. Once the block holds a key, password login over SSH is turned off.
- **Always on:** no-sleep power settings, automatic restart after power loss or a freeze, and automation-friendly macOS defaults.
- **Health check:** a 15-minute launch daemon that runs as the box user, not root, and logs disk, swap, power and gateway status to `~/.laptop/logs/health.log`. The script is `~/.laptop/bin/health-check.sh`.
- **Tools:**
  - Homebrew formulae `bitwarden-cli`, `cliclick`, `curl`, `fd`, `gh`, `git`, `htop`, `jq`, `mise`, `ripgrep`, `shellcheck`, `sqlite`, `tailscale`, `tmux`, `uv`, `wget` and `yq`
  - the `google-chrome` cask
  - Node LTS and the latest Python through mise
  - Homebrew's `sqlite3` ahead of the macOS one on `PATH`
- **Claude:** the Claude Code CLI from the native installer, with a `~/.claude/settings.json` (model, theme, bypass-permissions mode and its prompt skip, push notifications). The Claude desktop app and Claude Duet are installed as login items, by cask when one exists and as a TODO.md item otherwise.
- **OpenClaw:**
  - installs OpenClaw with the official installer in non-interactive mode (no onboarding, no prompts)
- **`~/TODO.md`:** every manual step, each with the exact commands or clicks to do it and a live done/not-done status: `openclaw onboard` with daemon install, Telegram bot token and pairing, and sign-ins for Claude, `gh`, `bw` and Tailscale.
- **Not restored:** project data in `~/claude-workspace`. It is not in the repo.

The repo is public, so the script holds no hostnames, handles or tokens. Specifics come from environment variables. The daemon-install flag, the workspace path and the skill format are checked against the current OpenClaw docs while building.

## Repo changes

- `mac-openclaw` (new).
- `README.md`: the support-list entry, install block and "What it sets up" section for `mac-openclaw`.
- `.github/workflows/shellcheck.yml`: add `mac-openclaw`.
- Remove the previous mini script and its plan, so `mac-openclaw` is the only script for this box.

## Checks

All on the mini. At most 3 rounds of fix-and-rerun; stop and report if round 3 still fails.

1. `sh mac-openclaw` exits 0 twice in a row on the mini. Pass: both runs show `exit=0` in `~/.laptop/logs/runs.log`.
2. After onboarding, the gateway runs under launchd. It comes back within a minute of being killed, and after a reboot with auto-login on.
3. A Telegram message to the bot gets a reply, and a cron or heartbeat job sends a message unprompted.
4. `~/.laptop/logs/health.log` gets a line within 15 minutes with `alerts=none` with the gateway up, and an alert with it stopped.
5. With one Homebrew formula uninstalled and `~/.claude/settings.json` deleted, `sh mac-openclaw` restores both.
6. CI shellcheck passes on `mac-openclaw`, and the README and workflow list no other script for this box.

## Open questions

- Run OpenClaw under its own non-admin macOS user? Recommend no: it limits what a misbehaving session can touch, but it complicates auto-login and the Accessibility and Screen Recording grants.
- Does a Claude subscription login keep working for a third-party agent? Anthropic's terms limit subscription logins to its own apps and Claude Code. If it stops working, the fallback is an API key or OpenRouter, billed per token.
