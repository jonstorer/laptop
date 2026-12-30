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
* macOS (Apple Silicon) — `mac-bluebubbles`
* macOS (Apple Silicon) — `mac-openclaw`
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

Human dev machine with AI workflows: Claude, Claude Code, VS Code.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-agentic' | sh
```

#### Mac — BlueBubbles iMessage Bridge (Apple Silicon)

Sets up a Mac mini as an iMessage bridge via BlueBubbles, which exposes Messages.app via a web API for other machines to connect to over Tailscale. Also disables sleep (a headless box has nothing to protect) and installs a health-check LaunchDaemon (run as your user, not root) that watches disk space, swap, UPS power, and service liveness every 15 minutes, logging to `~/.laptop/logs/health.log`.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-bluebubbles' | sh
```

#### Mac — OpenClaw Box (Apple Silicon)

A Mac mini that runs [OpenClaw](https://openclaw.ai), a gateway daemon that acts as a persistent agent and is reached over Telegram: unattended, reachable over SSH, Screen Sharing and Tailscale. Installs OpenClaw with a machine briefing in its workspace, the Claude Code CLI and desktop apps, and the tools an agent reaches for. Onboarding (model login, the gateway launch agent, the Telegram bot) is a manual step in `TODO.md`. Rerunning the script rebuilds a box that has died.

```sh
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/mac-openclaw' | sh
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
curl -H "Cache-Control: no-cache" -fsS 'https://raw.githubusercontent.com/jonstorer/laptop/main/ubuntu-wsl' | LAPTOP_SKIP_DOCKER=1 sh
```

The `LAPTOP_SKIP_DOCKER=1` skips Docker installation (Docker Desktop provides it to WSL). Set it on `sh`, after the pipe: a variable set before `curl` never reaches the script.

Debugging
---------

If a script fails, copy the lines where it failed into a
[new GitHub Issue](https://github.com/jonstorer/laptop/issues/new).

What it sets up
---------------

#### Mac — Agentic Dev (Apple Silicon)

Uses [Homebrew](http://brew.sh/) for package management. Apple Silicon only.

**Casks:** alfred, google-chrome, iterm2, slack, textmate, claude, claude-code, visual-studio-code. A cask whose app is already installed outside Homebrew is adopted instead of failing the run.

**CLI tools:** gnupg, openssl, shellcheck, gcc, git, htop, watch, the_silver_searcher, ripgrep, tmux, vim, zsh, tmate, grep, jq, forego, mise

**Node.js:** [mise](https://mise.jdx.dev) sets a global LTS default; per-repo pinned versions (`mise.toml`/`.nvmrc`) take over automatically when you `cd` in.

**AI tools:** Claude Code installed via the official Homebrew cask. VS Code extensions `anthropic.claude-code` and `vscodevim.vim` installed automatically.

Sets zsh as the default shell and applies macOS defaults (including disabling Time Machine new-disk prompts).

#### Mac — BlueBubbles iMessage Bridge (Apple Silicon)

Uses [Homebrew](http://brew.sh/) for package management. Apple Silicon only.

**BlueBubbles:** installed from its GitHub release (v1.9.9, checksum-verified) if `/Applications/BlueBubbles.app` is missing. Homebrew disabled its cask on 2026-09-01 because the app fails Gatekeeper.

**Casks:** alfred, google-chrome, iterm2, rectangle, slack and textmate, for the occasional Screen Sharing session; the Mac is otherwise managed over SSH. They are adopted if already installed outside Homebrew.

**CLI tools:** gh, git, mise, jq, yq, curl, wget, tailscale, tmux.

**Node.js:** mise installs the latest LTS as the global fallback; deploys pin their own via `mise.toml`/`.nvmrc`.

**Claude Code:** installed with the native installer.

**SSH:** Remote Login enabled for remote access. The public keys on the repo owner's GitHub account go in a marked block of `~/.ssh/authorized_keys`, replaced on every run, and once the block holds a key, password login over SSH is turned off.

**Screen Sharing:** enabled for remote desktop.

**Tailscale:** the Homebrew formula (not the cask), started with `sudo brew services` so `tailscaled` runs as a root daemon at boot; run `sudo tailscale up` to authenticate.

**BlueBubbles keep-alive:** a LaunchAgent (`poke-messages`) pokes Messages.app every 5 minutes to keep it responsive for BlueBubbles.

**Power:** sleep disabled entirely (`pmset`), wake-on-LAN and auto-restart-after-power-loss enabled, and restart-after-freeze requested (the script reports whether macOS accepted it). Automatic macOS updates are left on. FileVault must be off and auto-login on for the Mac to recover from a power cut unattended; both are manual steps.

**Health monitoring:** a boot-time LaunchDaemon (`com.laptop.health-check`) runs every 15 minutes as your user rather than root, checking disk space, swap usage, UPS power loss (if a UPS is connected), and whether BlueBubbles/Messages.app are up. Every run appends a summary line (plus any failing checks) to `~/.laptop/logs/health.log` — log-only for now, no alerting wired up; tail or grep it when checking in.

Sets zsh as the default shell and applies macOS defaults optimized for autonomous/headless operation.

Writes a `TODO.md` to the home directory with live status checks for each manual step.

#### Mac — OpenClaw Box (Apple Silicon)

Uses [Homebrew](http://brew.sh/) for package management. Apple Silicon only.

**Apps and tools:** Google Chrome, Claude and Claude Duet (casks); gh, git, mise, uv, ripgrep, fd, shellcheck, sqlite, jq, yq, cliclick, curl, wget, tmux, htop, tailscale, the Bitwarden CLI. Claude Code comes from its native installer, with a `~/.claude/settings.json` that skips permission prompts. Node.js (LTS) and Python come from [mise](https://mise.jdx.dev) as global fallbacks.

**OpenClaw:** installed with the official installer, without onboarding. After onboarding creates `~/.openclaw/workspace/AGENTS.md`, rerunning the script appends a "This machine" section that briefs the agent on the box and tells it to act without checking in first.

**Remote access:** SSH and Screen Sharing enabled, Tailscale installed and authenticated last, so the rest finishes before the browser login. The public keys on the repo owner's GitHub account go in a marked block of `~/.ssh/authorized_keys`, replaced on every run, and once the block holds a key, password login over SSH is turned off.

**Power:** sleep disabled, wake-on-LAN and auto-restart after power loss enabled, and a health check every 15 minutes, run as your user rather than root, logging disk, swap, UPS power and the OpenClaw gateway to `~/.laptop/logs/health.log`.

Sets zsh as the default shell and applies the automation-friendly subset of macOS defaults. Every run is logged in full to `~/.laptop/logs`, and logs are kept.

Writes a `TODO.md` to `$HOME` with instructions and a live status check for each manual step (FileVault, auto-login, Tailscale, Claude login, OpenClaw onboarding, Telegram, Bitwarden).

#### Mac — Intel (x86_64)

Uses [Homebrew](http://brew.sh/) for package management. Intel x86_64 only.

**Casks:** alfred, docker-desktop, google-chrome, iterm2, kap, postman, rectangle, slack, spotify, textmate, karabiner-elements, ngrok, qlstephen. A cask whose app is already installed outside Homebrew is adopted instead of failing the run.

**CLI tools:** gnupg, openssl, shellcheck, gcc, git, htop, watch, the_silver_searcher, tmux, vim, zsh, tmate, grep, jq, forego, mise. Homebrew ships no bottles for Intel macOS, so installed formulae are not upgraded on a rerun (that would rebuild them from source); casks still upgrade.

**Node.js:** [mise](https://mise.jdx.dev) sets a global LTS default; per-repo pinned versions (`mise.toml`/`.nvmrc`) take over automatically when you `cd` in.

Sets zsh as the default shell and applies macOS defaults.

#### Ubuntu

Headless Ubuntu 26.04 LTS dev box, no desktop session (boots to `multi-user.target`). Three jobs: a dev
environment reached over SSH, a Node app deploy target, and an optional GitHub Actions self-hosted runner.

**Packages:** build-essential, ca-certificates, curl, git, gnupg, htop, jq, pipx, python3-pip, ripgrep, sqlite3, tmux, trash-cli, vim, wget, yq, zsh (apt)

**GitHub CLI:** via official apt repository

**Node.js:** [mise](https://mise.jdx.dev) re-resolves to the latest LTS on every run and sets it as the global default. This is only the fallback — a deployed app pins its own version via `mise.toml`/`.nvmrc` and mise resolves it, the same as the old Mac deploy target.

**Claude Code CLI:** installed via official apt repository; authenticate with `claude` after install

**Browser:** Google Chrome stable (via Google's official apt repository) — headless browser automation for Claude Code

**Docker:** Docker CE (cli, containerd, buildx, compose) via Docker's official apt repository; the service is enabled and the current user is added to the `docker` group — log out and back in (or `newgrp docker`) before running `docker` without sudo

**Data services:** postgresql and redis-server (apt), started as systemd services so they survive a reboot. Both listen on localhost only — Postgres via `pg_conftool ... set listen_addresses localhost`, Redis via `bind 127.0.0.1 -::1` in `redis.conf` — and both run on non-standard ports, 5433 and 6380 by default (`DEPLOY_POSTGRES_PORT`/`DEPLOY_REDIS_PORT` to override), so an app's own docker-compose dev stack can still bind the standard 5432/6379 on the same box without colliding. The script only restarts a service when a setting actually changed. It creates no roles, databases, or users — those are hand-created per environment (e.g. `sudo -u postgres psql -c "CREATE USER staging WITH LOGIN PASSWORD '...'"`), and whatever else an environment needs comes from setup scripts in the app repo being deployed. Redis is one shared instance for every environment, since apps already namespace their own keys.

**Tailscale:** installed and enabled; run `sudo tailscale up` to authenticate

**SSH:** openssh-server enabled and started; generates `~/.ssh/id_ed25519` if not present. The public keys on the repo owner's GitHub account go in a marked block of `~/.ssh/authorized_keys`, replaced on every run, and once the block holds a key, password login over SSH is turned off (drop-in `/etc/ssh/sshd_config.d/10-laptop.conf`).

**GitHub Actions runner (optional):** skipped entirely unless `GITHUB_RUNNER_REPO` is set to `owner/name`, or a runner is already installed from an earlier run. When on: the latest [actions/runner](https://github.com/actions/runner) release for this architecture, unpacked into `~/actions-runner`, registered against that repo and installed as a systemd service (`svc.sh install`/`start`) so it survives a reboot. Outbound to GitHub only — no inbound port. openssh-client is checked too, since jobs that deploy elsewhere `ssh` out from here.

Registration tokens last about an hour, so the script mints its own via `gh api`, which needs the `repo` scope `gh auth login` already grants. `gh` also reads `GH_TOKEN`/`GITHUB_TOKEN` from the environment, so a personal access token works on a box that hasn't been through `gh auth login`. `GITHUB_RUNNER_TOKEN` (or the first argument) overrides with a token minted elsewhere. If none of that works the runner is left installed and unregistered, with a manual step in the summary — a later run picks up from there

**Shell:** zsh

**WiFi and sleep:** on boxes with NetworkManager, WiFi power saving is turned off with a dispatcher script, and a root cron job pings the default gateway every minute and restarts NetworkManager if it doesn't answer (or there is no default route); with both Ethernet and WiFi up only the first gateway is pinged. Boxes without NetworkManager (server installs using netplan) skip both. The sleep, suspend and hibernate targets are masked on every box.

**Logs:** `util-linux-extra` (for `last`) is installed and the user is added to the `systemd-journal` group, so the journal can be read without sudo after the next login.

**Time:** [chrony](https://chrony-project.org/), Ubuntu 26.04's time daemon, is installed and enabled; it replaces `systemd-timesyncd` on a box that still has it.

Sets the default boot target to `multi-user.target`.

Manual steps printed at the end: git identity, `gh auth login`, `claude` auth, `tailscale up`, and — only when a runner is installed but could not register itself — registering it.

#### Ubuntu (WSL2)

General-purpose Ubuntu dev environment for WSL2 on Windows. Installs Docker (CE, compose, buildx) and common development tools: build-essential, gcc, zsh, universal-ctags, git, htop, gh, jq, gnupg, libssl-dev, openssl, openssh-server, silversearcher-ag, shellcheck, sqlite3, tmate, tmux, vim, watch. [mise](https://mise.jdx.dev) with Node.js LTS. Sets zsh as the default shell. Use `LAPTOP_SKIP_DOCKER=1` when Docker Desktop already provides Docker to the WSL guest.

#### Raspberry Pi

Same as Ubuntu (WSL2) plus **headless setup**: enables and starts the SSH service, adds the iptables rule for port 22 once (persisted via netfilter-persistent) so you can access the Pi remotely, and installs the public keys on the repo owner's GitHub account in a marked block of `~/.ssh/authorized_keys` (replaced on every run). Once the block holds a key, password login over SSH is turned off.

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
to the `sudo` group, and drops a NOPASSWD sudoers.d entry for that user only (validated with `visudo -cf`
in a temp file before it is installed) since the account has no password.

**SSH keys:** creates `~<user>/.ssh/authorized_keys` (mode 600) if it doesn't exist and puts the public
keys on the repo owner's GitHub account in a marked block, replaced on every run, so a key removed on
GitHub is removed here. Lines added by hand outside the block stay.

**SSH hardening:** once the block holds a key, disables password auth (pubkey only, no root login) via a
drop-in at `/etc/ssh/sshd_config.d/10-jumpbox.conf`. If no key could be downloaded, password login is left
on and the script says so.

**Tailscale:** installed and enabled. If not already authenticated, the script runs `tailscale up`
interactively — Tailscale has no username/password login, so this prints a URL for browser-based SSO and
waits for you to complete it there. Once authenticated, it prints the Tailscale IP plus a ready-to-paste
`~/.ssh/config` block for use as a `ProxyJump` target.

#### Windows (two steps)

**Step 1** sets up [WSL2](https://learn.microsoft.com/en-us/windows/wsl/) with Ubuntu, [Chocolatey](https://chocolatey.org/), and Windows apps: git, vscode, docker-desktop, googlechrome, slack, powershell. **Requires Administrator**; reboot if prompted.

**Step 2** runs the `ubuntu-wsl` script inside WSL (see Install section above). Pipe it into `LAPTOP_SKIP_DOCKER=1 sh` — Docker Desktop provides Docker to WSL. After both steps you get a general dev environment (mise, Node.js LTS, zsh, tmux, etc.).

Run log
-------

Every install script appends one line to `~/.laptop/logs/runs.log` each time it runs,
so you can see which script ran on which box, when, and whether it worked —
without having to remember. Each line is tab-separated:

```
<timestamp>	<script>	<hostname>	<commit>	<outcome>	<duration>	exit=<code>
```

For example:

```
2026-06-04T11:42:07-0700	ubuntu	devbox	38149cd1f0a2	ok	214s	exit=0
2026-06-02T09:15:33-0700	mac-agentic	mymac	5a6c09ebc7d1	fail	   8s	exit=1
```

- **commit** is the `main` HEAD short SHA fetched from GitHub at run time (the
  version the piped script came from); `unknown` when offline.
- **outcome** is `ok` / `fail` (`reboot` on Windows when WSL needs a restart).
- **duration** is wall-clock seconds for the run.

The Windows script writes the same format to `%USERPROFILE%\.laptop\logs\runs.log`.

View the most recent runs with:

```sh
column -t -s "$(printf '\t')" ~/.laptop/logs/runs.log | tail
```

Per-run logs (mac-bluebubbles)
------------------------------

`mac-bluebubbles` also records a full log of each run in
`~/.laptop/logs/mac-bluebubbles-<timestamp>.log` (mode 600, newest 20 kept;
override the directory with `LAPTOP_LOG_DIR`). The log holds everything the
script printed plus a line-numbered trace of every command it ran. The trace
stays out of the terminal unless you set `LAPTOP_DEBUG=1`. When a run fails, the
script prints the log path and the last commands it ran. Logs are not
committed; copy one out of the box to share it.

Contributing
------------

Edit the relevant script file and document changes in `README.md`.
Follow shell style guidelines using [ShellCheck].

```sh
brew install shellcheck
```

[ShellCheck]: http://www.shellcheck.net/about.html
