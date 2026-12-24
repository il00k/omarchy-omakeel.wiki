# OmaKeel

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Merged, not released yet.** The **Developer tools** and **Kernel security fixes** checks on this page are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

![OmaKeel preview](https://raw.githubusercontent.com/il00k/omarchy-omakeel/main/preview.png)

OmaKeel (v1.4.2) is a quiet security posture monitor for the Omarchy bar. It stays hidden while your machine is clean, and when something needs attention it says what, why it matters here, and how to fix it.

It ranks findings by their real blast radius on this machine: whether an exploited CVE is loaded by a running program, whether a service is reachable past the firewall, whether a kernel fix is waiting for a reboot, and whether your developer tools (Node.js, Go, pnpm and more) or the running kernel have a known serious flaw. It also audits the AI agent setup in your home folder (Claude Code, Codex, Gemini, Cursor, Grok, T3, the shared `.agents` skills, OpenCode, and `.mcp.json`). That check is offline and static. It never runs an agent or an MCP server.

These pages describe the main branch. The status shapes, the **Display** options and the **Always show icon in bar** switch are merged into main ([PR #34](https://github.com/il00k/omarchy-omakeel/pull/34)) and are not in a release yet: the latest release is still 1.4.2.

- Repository: [github.com/il00k/omarchy-omakeel](https://github.com/il00k/omarchy-omakeel)
- Plugin id: `io.github.il00k.omakeel`
- License: MIT

## What it watches

| Level | Bar | Examples |
| --- | --- | --- |
| **Urgent** ▲ | shown | A CVE on CISA's exploited list, a vulnerable package in use by a running program, a kernel waiting for reboot, a Docker or local service on every interface that the firewall does not block, an AI agent base URL that sends requests to an unknown host, your default Node.js (or Go, or pnpm) with a fixed Critical or High flaw, a kernel flaw in a part of Linux that is loaded right now, and with the opt-in deep Docker scan a CVE on that list in a running container's image |
| **Warning** ◆ | shown | A high-severity CVE with a pacman fix ready, the firewall (ufw) off or missing, a new port that the firewall blocks, a plaintext key or risky flag in an agent setting, a hidden or injected instruction in an agent file, a running Docker container on an image built over a year ago, an old developer tool version that is installed but not your default, a Critical kernel flaw OmaKeel cannot place, and with the opt-in deep Docker scan a privileged container, Docker's socket shared into a container, a key-shaped file in an image, a fixable High or Critical CVE in a running container's image, or a CVE on CISA's exploited list in an image no container runs |
| **Quiet** ● | board only | Unfixed or low/medium CVEs, known ports the firewall blocks, tool hints such as arch-audit not installed, symlinks that leave your home folder, a Docker container on an image over six months old or older than one already downloaded, unused Docker images filling the disk, a kernel flaw in a part of Linux that is not loaded right now, a note that the security lists could not be reached |

Each level has its own shape on the bar, the card and the board, so it never depends on telling red from green. For colours made for colorblind eyes, choose **Checks** > **Display** > **Colors** > **Colorblind-safe** on the board.

## Main features

- **Hidden until it matters.** The bar icon appears only for urgent or warning findings. Its count is the number of those, after the shape of the worst one: `▲ 3` when something is urgent, `◆ 2` for warnings only.
- **Never a false all-clear.** When a check could not run, the bar shows a neutral **?** and the card names what was not checked.
- **Compact bar peek.** A click opens a short card with one headline, led by its state's shape (the alert count, what could not be checked, or the ✓ all-clear), the last scan, up to three urgent or warning titles, an **Always show icon in bar** button that reads **On** or **Off**, **Rescan**, and **Open board**.
- **Review board.** Count tiles, a **System posture** strip (kernel, reboot, firewall, machine scan), filter tabs, search, snoozes, **Pin this change** and **Dismiss as expected** buttons, and detail cards split into **Overview**, **Proof & location**, **CVEs**, and **Recommended fix**.
- **Quick Start on the board.** Press **?** in the board header for a short tour: what each level means, how to move around and resize the board, what OmaKeel checks, and what it never does. **Open full Help** opens the [[Help]] page in your browser. `Esc` closes the tour first, then the board.
- **Accessibility.** Every status has its own shape in every palette: ▲ urgent, ◆ warning, ● quiet, ◔ snoozed, ○ dismissed, ✓ all clear, ? not checked, … scanning. **Checks** > **Display** on the board offers **Colorblind-safe** and **High contrast** colours, **Large** text, **Strong** borders, and the **Bar icon** switch (**Always show** or **Hide when clear**). `Tab` reaches every board control with a clear focus ring, and nothing flashes or pulses. See [[The board]].
- **Verified fixes.** Each package fix is checked against your configured mirror with `checkupdates`.
- **AI agent and MCP audit**, with a shared **MCP servers** view and a pinned baseline for drift.
- **Docker containers and images**, on by default and silent when Docker is not installed or not running: running containers on an old copy of their software, containers still on an older copy than the one already downloaded, and unused images filling the disk. It runs only Docker commands that read, and never downloads, stops, removes or changes anything.
- **Deep Docker security scan** (in review in [PR #41](https://github.com/il00k/omarchy-omakeel/pull/41)): one opt-in switch, off by default. Trivy reads your Docker images for known security holes (High and Critical CVEs), files that look like passwords or keys (only the path is shown, never the key) and risky build settings, and running containers are checked for privileged mode, host networking and a shared `docker.sock`. See [[Checks and scoring]].
- **Developer tools and kernel security fixes**: two checks, on by default, that scan the machine itself. **Developer tools** finds Node.js, pnpm, Go, Python, Bun, Deno and Ruby installed outside pacman (by mise, nvm, asdf, pyenv or by hand). It checks the exact version of Node.js, pnpm and Go against public security lists (the Node.js security list and OSV); Python, Bun, Deno and Ruby are listed but not checked yet. A flagged tool shows where it is installed, the fixed release and a command to copy such as `mise use -g node@26.15.1`. **Kernel security fixes** asks a public security list (OSV) which known flaws affect the exact kernel you run, before the Arch tracker lists them, and labels each one **■ Active exposure**, **□ Not exposed right now (module not loaded)**, **▣ Fix installed, reboot needed** or **? Exposure unknown**. Only version numbers are sent, answers are saved for 24 hours, and offline costs one quiet note. See [[Checks and scoring]].
- **Opt-in intelligence**: OSV.dev lookups, CIRCL CVE details, KEV desktop alerts, firmware updates, stale apps, newer Docker images on Docker Hub, and the Deep Docker security scan (in review), all off by default.
- **Send to agent** and **Copy fix prompt**, both only on your click. **Send to agent** first shows what will launch and waits for you to confirm with **Launch <agent>**.
- **Read-only.** The scanner never runs `sudo`, never writes to `/etc`, never changes the firewall, runs only Docker commands that read, never runs a version manager, a shim or anything from a project folder, and runs `trivy` (opt-in deep Docker scan) only with a fixed argument list.

## Quick install

```bash
omarchy plugin add https://github.com/il00k/omarchy-omakeel --enable
```

New here? Follow the [[Quick Start]]. For every button, key, and command, see [[Help]].

See [[Installation and removal]] for requirements and optional helpers.

## Source documentation

- [README](https://github.com/il00k/omarchy-omakeel/blob/main/README.md)
- [Quick Start](https://github.com/il00k/omarchy-omakeel/blob/main/docs/quickstart.md)
- [Help](https://github.com/il00k/omarchy-omakeel/blob/main/docs/help.md)
- [Installation](https://github.com/il00k/omarchy-omakeel/blob/main/docs/installation.md)
- [Scoring rules](https://github.com/il00k/omarchy-omakeel/blob/main/docs/scoring.md)
- [AI agent and MCP audit](https://github.com/il00k/omarchy-omakeel/blob/main/docs/agent-audit.md)
- [Opt-in intelligence](https://github.com/il00k/omarchy-omakeel/blob/main/docs/intel.md)
- [The board](https://github.com/il00k/omarchy-omakeel/blob/main/docs/board.md)
- [Snoozes](https://github.com/il00k/omarchy-omakeel/blob/main/docs/snoozes.md)
- [Architecture](https://github.com/il00k/omarchy-omakeel/blob/main/docs/architecture.md)
- [Troubleshooting](https://github.com/il00k/omarchy-omakeel/blob/main/docs/troubleshooting.md)
- [Changelog](https://github.com/il00k/omarchy-omakeel/blob/main/CHANGELOG.md)
