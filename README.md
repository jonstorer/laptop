Laptop
======

Laptop is a script to set up a laptop for web development.

It can be run multiple times on the same machine safely.
It installs, upgrades, or skips packages
based on what is already installed on the machine.

Requirements
------------

Support For:

* macOS (Apple Silicon) — `mac-agentic`
* macOS (Apple Silicon or Intel x86_64) — `mac-bluebubbles`
* macOS (Apple Silicon) — `mac-claude`
* macOS (Intel x86_64) — `mac-x86_64`
* Ubuntu 26.04 LTS (amd64) — `ubuntu`
* Ubuntu (via WSL2 on Windows) — `ubuntu-wsl`
* Raspberry Pi (Ubuntu-based)
* Debian 12+ (aarch64/amd64) — `debian-jumpbox`
* Windows 11

Older versions may work but aren't regularly tested.
Bug reports for older versions are welcome.

Install
-------

Download, review, then execute the script:

#### Mac — Agentic Dev (Apple Silicon)

Human dev machine with AI workflows: Claude, Ollama, VS Code, Claude Code.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-agentic' | sh
```

#### Mac — BlueBubbles iMessage Bridge (Apple Silicon or Intel x86_64)

Sets up a Mac as an iMessage bridge via BlueBubbles, which exposes Messages.app via a web API for other machines to connect to over Tailscale. Also disables sleep and automatic macOS updates (both cause silent downtime on a headless box), and installs a health-check LaunchDaemon that watches SMART status, disk space, swap, CPU temp/fan, UPS power, and service liveness every 15 minutes, logging to `/var/log/laptop-health.log`.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-bluebubbles' | sh
```

#### Mac — Dedicated Claude Box (Apple Silicon)

A Mac mini handed over to Claude Code: unattended, reachable over SSH, Screen Sharing and Tailscale. Installs Claude Code, sets up a `~/claude-workspace`, an always-on `claude` tmux session (interactive Claude Code with Remote Control, restarted if it dies), a `claude-rc` session serving Remote Control for new sessions, and a machine briefing in `~/.claude/CLAUDE.md`. Claude Code permission prompts are skipped by default (nobody is there to approve them); set `LAPTOP_CLAUDE_PROMPTS=1` to keep them. Work arrives through a SQLite queue (`claude-enqueue`): items dedupe, order by priority, can be delayed and retry on their own, and a launchd job starts Claude only when something is due, so nothing polls through Claude. Also installs an `imessage-send` helper, the Bitwarden CLI, and an optional daily backup of notes, config and logs to a private git remote (`LAPTOP_CLAUDE_BACKUP_REMOTE`).

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-claude' | sh
```

#### Mac — Intel (x86_64)

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-x86_64' | sh
```

#### Ubuntu

Headless Ubuntu 26.04 LTS dev box, no desktop. Three jobs: a dev environment reached over SSH (vim +
Claude Code CLI), a Node app deploy target (Docker, Postgres, Redis), and, optionally, a GitHub Actions
self-hosted runner.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/ubuntu' | sh
```
or
```sh
wget --no-cache -qO- 'https://raw.githubusercontent.com/jonstorer/laptop/main/ubuntu' | sh
```

All environment variables below are optional -- the plain command above is all you need. Set any of them
by prefixing the command, e.g. `| GITHUB_RUNNER_REPO=owner/name sh`, and combine as many as you like:

| Variable                | Default | Effect                                                |
| ------------------------ | ------- | ------------------------------------------------------ |
| `DEPLOY_POSTGRES_PORT`   | `5433`  | Port Postgres listens on (off 5432 so a docker-compose dev stack can still use it) |
| `DEPLOY_REDIS_PORT`      | `6380`  | Port Redis listens on (off 6379, same reason)         |
| `GITHUB_RUNNER_REPO`     | unset   | Registers a GitHub Actions self-hosted runner against `owner/name`; the runner is skipped entirely when unset |
| `GITHUB_RUNNER_TOKEN`    | unset   | Registration token for the runner; only needed if `gh` isn't authenticated on this box |

Leaving `DEPLOY_POSTGRES_PORT`/`DEPLOY_REDIS_PORT` unset on a later run does not move an already-running
Postgres/Redis back to the default port -- the script remembers the last port it set (in
`~/.laptop/ubuntu-deploy.env`) and reuses it until you explicitly override it again. Likewise, leaving
`GITHUB_RUNNER_REPO` unset on a later run does not unregister or touch an already-installed runner; it's
only consulted the first time the runner is registered.

#### Raspberry Pi

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/pi' | sh
```

#### Debian Jumpbox

Headless Tailscale relay VM (ProxyJump target only, no other workloads), reachable by Tailscale IP or by
`<hostname>.local` on the LAN. Run as root on a fresh minimal install. Run this in a real terminal, not in
the background — it walks you through Tailscale login interactively. See "What it sets up" below for
details.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/debian-jumpbox' | sh
```

#### Windows (two steps required)

**Step 1 – Windows setup** (run PowerShell as Administrator):

```ps1
Invoke-RestMethod -Uri https://raw.githubusercontent.com/jonstorer/laptop/main/windows | Invoke-Expression
```

This installs WSL2, Ubuntu, Chocolatey, and Windows apps. Reboot if prompted.

**Step 2 – Ubuntu setup** (from inside WSL, e.g. run `wsl` or open Windows Terminal):

```sh
LAPTOP_SKIP_DOCKER=1 curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/ubuntu-wsl' | sh
```

The `LAPTOP_SKIP_DOCKER=1` skips Docker installation (Docker Desktop provides it to WSL).

Debugging
---------

If a script fails, copy the lines where it failed into a
[new GitHub Issue](https://github.com/jonstorer/laptop/issues/new).

What it sets up
---------------

#### Mac — Agentic Dev (Apple Silicon)

Uses [Homebrew](http://brew.sh/) for package management. Apple Silicon only.

**Casks:** alfred, docker-desktop, google-chrome, iterm2, postman, rectangle, slack, spotify, textmate, karabiner-elements, ngrok, claude, claude-code, visual-studio-code

**CLI tools:** gnupg, openssl, shellcheck, gcc, git, htop, watch, the_silver_searcher, ripgrep, tmux, vim, zsh, tmate, grep, jq, forego, nodenv

**Node.js:** nodenv installs the latest LTS (even-numbered major version) and sets it as the global default.

**AI tools:** Claude Code installed via the official Homebrew cask. VS Code extension `anthropic.claude-code` installed automatically.

Sets zsh as the default shell and applies macOS defaults (including disabling Time Machine new-disk prompts).

#### Mac — OpenClaw iMessage Bridge (Apple Silicon or Intel x86_64)

Uses [Homebrew](http://brew.sh/) for package management. Works on both Apple Silicon and Intel x86_64 (including the 2013 Mac Pro).

**BlueBubbles:** installed from its GitHub release (v1.9.9, checksum-verified) if `/Applications/BlueBubbles.app` is missing. Homebrew disabled its cask on 2026-09-01 because the app fails Gatekeeper.

**Casks:** alfred, iterm2 and rectangle for logging in at the box itself; it is otherwise managed over SSH. They are adopted if already installed outside Homebrew. Every other Homebrew-installed cask (e.g. google-chrome, slack) is uninstalled, except a bluebubbles cask left by earlier runs.

**CLI tools:** jq, yq, curl, wget, tailscale, smartmontools, tmux. Homebrew's tailscale is skipped if a non-Homebrew `tailscale` CLI (e.g. from the Tailscale app) is already in Homebrew's bin dir.

**Intel upgrades:** Homebrew ships no bottles for Intel macOS, so on Intel the script installs missing formulae but doesn't upgrade installed ones (that means rebuilding them from source); casks still upgrade.

**Nothing else:** apps that use the bridge run elsewhere and reach it over Tailscale. The script removes anything left from when this Mac was also a deploy target: it stops and uninstalls Homebrew's postgresql, valkey, redis and mise (then `brew autoremove`), runs `mise implode` on a prebuilt mise in `~/.local/bin`, and drops the `mise activate` line from `~/.zprofile.local`. Database data directories under Homebrew's `var` are left for you to delete.

**SSH:** Remote Login enabled for remote access.

**Screen Sharing:** enabled for remote desktop.

**Tailscale:** installed and daemon started; run `sudo tailscale up` to authenticate.

**BlueBubbles keep-alive:** a LaunchAgent (`poke-messages`) pokes Messages.app every 5 minutes to keep it responsive for BlueBubbles.

**Power & updates:** sleep disabled entirely (`pmset`), wake-on-LAN and auto-restart-after-power-loss enabled, and automatic macOS software updates disabled — a silent point release can strip root patches on OCLP-patched hardware and lock out remote access.

**Health monitoring:** a root LaunchDaemon (`com.laptop.health-check`) runs every 15 minutes, checking SMART status, disk space, swap usage, CPU temperature/fan RPM, UPS power loss (if a UPS is connected), and whether BlueBubbles/Messages.app are up. Every run appends a summary line (plus any failing checks) to `/var/log/laptop-health.log` — log-only for now, no alerting wired up; tail or grep it when checking in.

Sets zsh as the default shell and applies macOS defaults optimized for autonomous/headless operation.

Writes a `TODO.md` to the working directory with live status checks for each manual step.

#### Mac — Dedicated Claude Box (Apple Silicon)

Uses [Homebrew](http://brew.sh/) for package management. Apple Silicon only.

**Apps and tools:** Google Chrome; gh, git, mise, uv, ripgrep, fd, shellcheck, jq, yq, cliclick, curl, wget, tmux, htop, tailscale, the Bitwarden CLI. Claude Code comes from its native installer. Node.js (LTS) and Python come from [mise](https://mise.jdx.dev) as global fallbacks.

**Claude's home:** `~/claude-workspace`, `~/.claude/settings.json` (permission prompts skipped unless `LAPTOP_CLAUDE_PROMPTS=1`), and `~/.claude/CLAUDE.md`, a briefing on the machine. Existing files are never overwritten. 

**Always-on sessions:** two tmux sessions, each running a supervisor that restarts Claude with backoff (5s doubling to 60s, reset after a 5-minute run) and logs every restart with its exit code to `~/.laptop/logs/<session>.log`.
- `claude`: interactive Claude Code with Remote Control, started with `--resume` on one fixed conversation (the UUID in `~/.config/claude-box/session-id`, so the dispatcher's `claude -p` runs are never picked up). With no saved conversation it starts a new one under the same UUID.
- `claude-rc`: `claude remote-control --spawn same-dir --capacity 4 --continue`, so new sessions can be started from the Claude iOS app and claude.ai/code. `same-dir` because `~/claude-workspace` holds several projects and isn't a git repo, which rules out `worktree`; capacity is 4 because the default of 32 is far beyond a 16GB Mac. `--continue` reattaches to the sessions the server last recorded (the CLI allows about 4 hours); if it fails within 15 seconds the server starts again without it.

A launchd job re-creates a missing session within a minute (killed tmux server, reboot after auto-login) and replaces an older plain-shell `claude` session. The health check alerts if a session is missing or no `claude` runs inside it. Re-running the script upgrades an existing machine; an existing `~/.claude/CLAUDE.md` is never overwritten, and `TODO.md` shows how to refresh it. Remote Control needs a claude.ai login (not an API key or `claude setup-token`), and each session needs one first attach to answer its trust and Remote Control prompts.

**Queue:** `claude-enqueue` adds work to a SQLite queue in `~/claude-workspace/.queue`. A launchd job checks it every minute with plain SQL and starts `claude -p` only when items are due (batched, with retries). Log: `~/.laptop/logs/dispatch.log`.

**iMessage:** `imessage-send <handle> <text>` texts the owner through Messages.app, which a LaunchAgent pokes every 5 minutes.

**Backup:** with `LAPTOP_CLAUDE_BACKUP_REMOTE` set to a private git remote, a daily job at 03:00 pushes notes, config and logs.

**Remote access:** SSH and Screen Sharing enabled, Tailscale installed and authenticated last, so the rest finishes before the browser login.

**Power:** sleep disabled, wake-on-LAN and auto-restart after power loss enabled, and a health check every 15 minutes logging disk, swap, UPS power and the Claude sessions to `/var/log/laptop-health.log`.

Sets zsh as the default shell and applies the automation-friendly subset of macOS defaults.

Writes a `TODO.md` to `$HOME` with live status checks for each manual step (FileVault, auto-login, Tailscale ACL, the box's own Apple ID, Bitwarden, OpenRouter limit, permissions, backups).

#### Mac — Intel (x86_64)

Uses [Homebrew](http://brew.sh/) for package management. Intel x86_64 only.

**Casks:** alfred, docker-desktop, google-chrome, iterm2, kap, postman, rectangle, slack, spotify, macdown, textmate, karabiner-elements, ngrok, qlstephen

**CLI tools:** gnupg, openssl, shellcheck, gcc, git, htop, watch, the_silver_searcher, tmux, vim, zsh, tmate, grep, jq, forego, mise

**Node.js:** [mise](https://mise.jdx.dev) sets a global LTS default; per-repo pinned versions (`mise.toml`/`.nvmrc`) take over automatically when you `cd` in.

Sets zsh as the default shell and applies macOS defaults.

#### Ubuntu

Headless Ubuntu 26.04 LTS dev box, no desktop session (boots to `multi-user.target`). Three jobs: a dev
environment reached over SSH, a Node app deploy target, and an optional GitHub Actions self-hosted runner.

**Packages:** build-essential, ca-certificates, curl, git, gnupg, htop, jq, pipx, python3-pip, ripgrep, tmux, trash-cli, vim, wget, yq, zsh (apt)

**GitHub CLI:** via official apt repository

**Node.js:** [mise](https://mise.jdx.dev) re-resolves to the latest LTS on every run and sets it as the global default. This is only the fallback — a deployed app pins its own version via `mise.toml`/`.nvmrc` and mise resolves it, the same as the old Mac deploy target.

**Claude Code CLI:** installed via official apt repository; authenticate with `claude` after install

**Browser:** Google Chrome stable (via Google's official apt repository) — headless browser automation for Claude Code

**Docker:** Docker CE (cli, containerd, buildx, compose) via Docker's official apt repository; the service is enabled and the current user is added to the `docker` group — log out and back in (or `newgrp docker`) before running `docker` without sudo

**Data services:** postgresql and redis-server (apt), started as systemd services so they survive a reboot. Both listen on localhost only — Postgres via `pg_conftool ... set listen_addresses localhost`, Redis via `bind 127.0.0.1 -::1` in `redis.conf` — and both run on non-standard ports, 5433 and 6380 by default (`DEPLOY_POSTGRES_PORT`/`DEPLOY_REDIS_PORT` to override), so an app's own docker-compose dev stack can still bind the standard 5432/6379 on the same box without colliding. The script only restarts a service when a setting actually changed. It creates no roles, databases, or users — those are hand-created per environment (e.g. `sudo -u postgres psql -c "CREATE USER staging WITH LOGIN PASSWORD '...'"`), and whatever else an environment needs comes from setup scripts in the app repo being deployed. Redis is one shared instance for every environment, since apps already namespace their own keys.

**Tailscale:** installed and enabled; run `sudo tailscale up` to authenticate

**SSH:** openssh-server enabled and started; generates `~/.ssh/id_ed25519` if not present

**GitHub Actions runner (optional):** skipped entirely unless `GITHUB_RUNNER_REPO` is set to `owner/name`, or a runner is already installed from an earlier run. When on: the latest [actions/runner](https://github.com/actions/runner) release for this architecture, unpacked into `~/actions-runner`, registered against that repo and installed as a systemd service (`svc.sh install`/`start`) so it survives a reboot. Outbound to GitHub only — no inbound port. openssh-client is checked too, since jobs that deploy elsewhere `ssh` out from here.

Registration tokens last about an hour, so the script mints its own via `gh api`, which needs the `repo` scope `gh auth login` already grants. `gh` also reads `GH_TOKEN`/`GITHUB_TOKEN` from the environment, so a personal access token works on a box that hasn't been through `gh auth login`. `GITHUB_RUNNER_TOKEN` (or the first argument) overrides with a token minted elsewhere. If none of that works the runner is left installed and unregistered, with a manual step in the summary — a later run picks up from there

**Shell:** zsh

Sets `systemd-timesyncd` running and the default boot target to `multi-user.target`.

Manual steps printed at the end: git identity, `gh auth login`, `claude` auth, `tailscale up`, and — only when a runner is installed but could not register itself — registering it.

#### Ubuntu (WSL2)

General-purpose Ubuntu dev environment for WSL2 on Windows. Installs Docker (CE, compose, buildx) and common development tools: build-essential, gcc, zsh, universal-ctags, git, htop, gh, jq, gnupg, libssl-dev, openssl, openssh-server, silversearcher-ag, shellcheck, tmate, tmux, vim, watch. [mise](https://mise.jdx.dev) with Node.js LTS. Sets zsh as the default shell. Use `LAPTOP_SKIP_DOCKER=1` when Docker Desktop already provides Docker to the WSL guest.

#### Raspberry Pi

Same as Ubuntu (WSL2) plus **headless setup**: enables and starts the SSH service and configures iptables rules for port 22 (persisted via netfilter-persistent) so you can access the Pi remotely.

#### Debian Jumpbox

Headless Debian relay box: `ssh`, `tailscaled`, and `avahi-daemon` as systemd services, no login session
required.

**Packages:** openssh-server, avahi-daemon, ca-certificates, curl, gnupg, sudo (apt). Tailscale via its
official install script (`tailscale.com/install.sh`), skipped if already installed. No desktop packages.

**Services:** `ssh`, `tailscaled`, and `avahi-daemon` enabled and started via `systemctl enable --now`.

**mDNS:** Avahi is configured with `host-name` matching `/etc/hostname`, so the box is reachable at
`<hostname>.local` from the Mac with no extra config there (Bonjour resolves it automatically) — same as
the macOS VM this replaces.

**User:** creates `LAPTOP_SSH_USER` (default `jumpbox`) with `useradd -m` if it doesn't exist yet, adds it
to the `sudo` group, and drops a NOPASSWD sudoers.d entry for that group (validated with `visudo -cf`
before being trusted) since the account has no password.

**SSH keys:** creates `~<user>/.ssh/authorized_keys` (mode 600) if it doesn't exist, seeded with
jonathon's public key; an existing file is never overwritten.

**SSH hardening:** disables password auth (pubkey only, no root login) unconditionally via a drop-in at
`/etc/ssh/sshd_config.d/99-jumpbox.conf`.

**Tailscale:** installed and enabled. If not already authenticated, the script runs `tailscale up`
interactively — Tailscale has no username/password login, so this prints a URL for browser-based SSO and
waits for you to complete it there. Once authenticated, it prints the Tailscale IP plus a ready-to-paste
`~/.ssh/config` block for use as a `ProxyJump` target.

#### Windows (two steps)

**Step 1** sets up [WSL2](https://learn.microsoft.com/en-us/windows/wsl/) with Ubuntu, [Chocolatey](https://chocolatey.org/), and Windows apps: git, vscode, docker-desktop, googlechrome, slack, powershell. **Requires Administrator**; reboot if prompted.

**Step 2** runs the `ubuntu-wsl` script inside WSL (see Install section above). Use `LAPTOP_SKIP_DOCKER=1` — Docker Desktop provides Docker to WSL. After both steps you get a general dev environment (mise, Node.js LTS, zsh, tmux, etc.).

Run log
-------

Every install script appends one line to `~/.laptop/runs.log` each time it runs,
so you can see which script ran on which box, when, and whether it worked —
without having to remember. Each line is tab-separated:

```
<timestamp>	<script>	<hostname>	<commit>	<outcome>	<duration>	exit=<code>
```

For example:

```
2026-06-04T11:42:07-0700	ubuntu	devbox	38149cd1f0a2	ok	214s	exit=0
2026-06-02T09:15:33-0700	mac-agentic	Jonathons-MBP	5a6c09ebc7d1	fail	   8s	exit=1
```

- **commit** is the `main` HEAD short SHA fetched from GitHub at run time (the
  version the piped script came from); `unknown` when offline.
- **outcome** is `ok` / `fail` (`reboot` on Windows when WSL needs a restart).
- **duration** is wall-clock seconds for the run.

The Windows script writes the same format to `%USERPROFILE%\.laptop\runs.log`.

View the most recent runs with:

```sh
column -t -s "$(printf '\t')" ~/.laptop/runs.log | tail
```

Contributing
------------

Edit the relevant script file and document changes in `README.md`.
Follow shell style guidelines using [ShellCheck].

```sh
brew install shellcheck
```

[ShellCheck]: http://www.shellcheck.net/about.html
