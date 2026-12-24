# Opt-in checks and prerequisites

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Merged, not released yet.** The **Developer tools** and **Kernel security fixes** checks on this page are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

Seven checks add outside data or extra local reads (the Deep Docker security scan is in review), and each one is **off by default**. A switch that is off sends nothing, runs nothing and proves nothing. The CISA exploited list (KEV) is not one of these switches; it has been part of the default scan since 1.0.

```bash
omakeel-scan config --set osv=on
omakeel-scan config --set firmware=off
```

Settings live in `~/.config/omakeel/config.json`, and `omakeel-scan config` prints them all. The board's **Checks** tab also lists each check as a switch.

| Switch | Default | What it sends | What it does |
| --- | --- | --- | --- |
| `osv` | off | Ecosystem, package name and version of AI coding tools and MCP servers, to `api.osv.dev` | Flags known malicious packages (`MAL-`, urgent) and advisories (warning when a fixed version exists) |
| `circl` | off | The CVE ids your package findings cite (at most 10 per scan), to `vulnerability.circl.lu` | Adds a CVSS score, a short summary and the publish date to each CVE |
| `kev_notify` | off | Nothing leaves the machine | One desktop notification per newly exploited package CVE |
| `firmware` | off | Nothing leaves the machine | Lists firmware updates from `fwupdmgr get-updates --json` (warning per device) |
| `stale_apps` | off | Nothing leaves the machine | Lists launchers whose program is gone and AppImages unchanged for over 365 days (quiet) |
| `docker_deep` (in review, [PR #41](https://github.com/il00k/omarchy-omakeel/pull/41)) | off | Nothing of yours. Trivy downloads its own list of known security holes (about 50 to 80 MB) at most once a day | Reads your Docker images with Trivy for known security holes, key-shaped files and risky build settings, and checks running containers for privileged mode, host networking and a shared `docker.sock`. Never downloads an image, never scans licenses. Each image is read at most once a day, within a 6 minute budget per scan. See [[Checks and scoring]] |
| `docker_updates` | off | The name and tag of each image your running containers follow on Docker Hub (for example `library/nginx:latest`), at most 20 per scan, to `hub.docker.com` | Says when Docker Hub has a newer copy than yours, as a quiet card titled "<container> runs an older copy of <image> than Docker Hub has". An image already over six months old shows the old-copy card instead, with Docker Hub's answer under **Proof & location**. It never downloads an image, caches answers for 24 hours, and counts a broken or unreadable answer as "Docker Hub could not be checked" |

The machine scan is not one of these switches either. **Developer tools** (`runtimes`) and **Kernel security fixes** (`kernel_cves`) are on by default. They send only what a public security list needs: for Go and pnpm, the name and version number, and for the kernel, its version number (such as `7.3.10`), to `api.osv.dev`; for a severity, a CVE id to `vulnerability.circl.lu`. The Node.js security and release lists are downloaded whole from `raw.githubusercontent.com` and `nodejs.org`, so nothing about your Node.js is sent. They run only read-only commands from one allowlist (`mise ls --json`, a tool's own version command, `pacman -Qo`, `pacman -Q`), from `/` with a cleaned environment, never a shim or a project script. mise writes its own state even when it only lists, so its state, cache and temporary folders point at a private folder inside OmaKeel's cache that is removed afterwards: nothing of yours outside OmaKeel's cache is written. Answers are saved for 24 hours in `~/.cache/omakeel/machine.json`, at most 40 requests and 100 seconds a scan. Switch them off with `omakeel-scan config --set runtimes=off` or `kernel_cves=off`. See [[Checks and scoring]].

The local Docker check, `docker`, is not one of these switches. It is on by default, sends nothing, and runs only read-only Docker commands. See [[Checks and scoring]]. `docker_updates` and `docker_deep` need it on.

No request carries a key, a token, a home-folder path, or anything beyond package names, versions, CVE ids, and public Docker Hub image names and tags.

Since v1.4.2, the OSV and CIRCL requests and the CISA KEV fetch all go through the same hardened HTTPS client. Every request uses port 443, and any other port is refused. Every redirect is checked the same way as the first URL (HTTPS, an allowlisted host, port 443, and no user name or password), and at most 5 redirects are followed. One 15 second budget covers the whole request, redirects and body included, so a slow server cannot hold a scan open. OmaKeel does not use `HTTPS_PROXY` or other proxy variables. The KEV client reaches only `www.cisa.gov`, the OSV and CIRCL client cannot reach it, and the Docker Hub client reaches only `hub.docker.com`. The developer tools and kernel checks use the same client on their own host list: `api.osv.dev`, `vulnerability.circl.lu`, `nodejs.org` and `raw.githubusercontent.com`. The deep Docker scan sends nothing of yours: only Trivy itself downloads its list of known security holes.

## Prerequisite chooser

Every scan writes `prereqs` to `latest.json`, listing the optional tools the enabled checks rely on. When a missing tool stops a switched-on check, the **Checks** tab shows a prerequisite card with the install command. The command is for copying only; OmaKeel never runs it and never installs anything.

| Tool | Package | Relevant when |
| --- | --- | --- |
| `arch-audit` | `arch-audit` | `host_cves` (host CVEs) |
| `checkupdates` | `pacman-contrib` | `host_cves` (verified fixes) |
| `fwupdmgr` | `fwupd` | `firmware` |
| `notify-send` | `libnotify` | `kev_notify` |
| `omarchy-notification-send` | `omarchy` | `kev_notify` |
| `ss` | `iproute2` | `exposure` (ports) |
| `docker` | `docker` | `exposure` (Docker publishing) |
| `trivy` | `trivy` | `docker_deep` (Deep Docker security scan, in review) |

Full details: [docs/intel.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/intel.md).
