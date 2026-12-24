# Checks and scoring

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Merged, not released yet.** The **Developer tools** and **Kernel security fixes** checks on this page are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

OmaKeel gives every finding one of three levels. Only **Urgent** and **Warning** light the bar. **Quiet** appears on the review board only.

| Level | Colour | Bar | Meaning |
| --- | --- | --- | --- |
| Urgent | red | shown | Act now. Something is exploitable or reachable from your network. |
| Warning | amber | shown | Act soon. A fix is ready, or a protection is off. |
| Quiet | none | board only | Recorded for your awareness. |

The scanner's switches are `host_cves`, `kernel`, `exposure`, `agents` and `docker` (on by default), `runtimes` and `kernel_cves` (on by default), plus the seven opt-in checks on [[Opt-in checks and prerequisites]].

## Vulnerable packages (`cve-package`)

Source: [arch-audit](https://gitlab.archlinux.org/archlinux/arch-audit), plus CISA's [Known Exploited Vulnerabilities](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) list.

| Condition | Level |
| --- | --- |
| The CVE is on CISA's KEV list | **Urgent**, even with no fix yet |
| Fix available, severity High or Critical, and a running program or listening port loads the package | **Urgent** |
| Fix available, severity High or Critical | **Warning** |
| Anything else (no fix yet, or low/medium severity) | **Quiet** |

### Verified fixes

The level comes from the advisory. The fix check tells you whether pacman can actually install the fix, and the board shows it on the **Recommended fix** card. Each package is checked against your configured mirror with `checkupdates` (from `pacman-contrib`), with no `sudo`.

| State | What the board tells you |
| --- | --- |
| `available` | The fix is available now. Run `omarchy update` (or `sudo pacman -Syu`). |
| `partial` | The update fixes some of these CVEs now, and Arch has no released fix for the rest. |
| `partial-pending` | The update fixes some of these CVEs now. Run it again once your mirror has the newer fix. |
| `pending` | Fixed upstream, not on your mirror yet. Update later, or pick a faster mirror. |
| `unverified` | OmaKeel could not verify your mirror. |
| `not-in-repos` | The package comes from no configured repository (for example AUR or a local build). Update it from its source. |
| `no-arch-fix` | Nothing to install today. Watch for an update. |

OmaKeel never suggests a partial upgrade such as `pacman -S <pkg>` or `pacman -Sy`.

## Kernel (`kernel-reboot`)

A newer kernel from the same package base is installed but the running kernel is older. **Urgent** whenever a newer installed kernel exists. Fix: save your work and reboot.

## Firewall (`firewall-off`)

Read from `/etc/ufw/ufw.conf` and `/etc/default/ufw`. **Warning** when ufw is disabled or not installed. If ufw's state cannot be read, listeners are treated as not blocked.

## Listening ports (`exposure-listener`)

Only sockets bound to a wildcard address (`0.0.0.0`, `::`, `*`) count. Loopback and the Tailscale range `100.64.0.0/10` are excluded. A port counts as blocked only when ufw is active and its input policy is DROP or REJECT.

| Condition | Level |
| --- | --- |
| Not blocked by ufw | **Urgent** |
| Blocked, and new since the last scan | **Warning** |
| Blocked, and already known | **Quiet** |

Exposed ports that an AI or MCP tool listens on are marked on their existing finding.

## Docker (`exposure-docker`)

A container port published on every interface. Docker writes its own iptables rules, so ufw does not see these ports. Always **Urgent**. Publish the port on `127.0.0.1` instead.

## Docker containers and images (`docker-*`)

From the `docker` check, on by default. It reads your running containers and your images with read-only Docker commands, and never downloads, stops, removes or changes anything.

| Finding | Condition | Level |
| --- | --- | --- |
| Old copy of its software | The image a running container uses was built 180 to 364 days ago | **Quiet** |
| Old copy of its software | Built 365 days ago or more | **Warning** |
| Still runs the old copy | A newer copy is already downloaded, but the container still runs the old one | **Quiet**, or **Warning** past a year |
| Newer copy on Docker Hub ("… runs an older copy of … than Docker Hub has") | Opt-in `docker_updates` only, while the image is under 180 days old. An older image shows the old-copy card instead, with Docker Hub's answer under **Proof & location** | **Quiet** |
| Unused images | Images with no name that no container uses take 1 GB or more | **Quiet** |
| Docker could not be checked | Permission denied, no answer, or unreadable output, or Docker Hub could not be reached | **Quiet** |

- An old image alone is for your awareness. Past a year it very likely misses security fixes, so it becomes a **Warning**. No finding from this check is ever **Urgent**: it does not scan images for CVEs, and says only how old an image is. The opt-in deep scan below does read images for CVEs.
- An image built with a placeholder date (such as 1970-01-01) is never called old.
- A copy counts as newer only when it was built later than the one the container runs. If the image's name now points at a different image that is older, or has no real date, OmaKeel never calls it newer and offers no command, because starting the container again could switch it to that other image. The card says to decide which copy you want and, to keep the current one, to set the container to it by its image id or give it its own name first. It never says to recreate the container as before.
- A container whose details OmaKeel cannot read (for example a Docker Compose label with a tab or a line break in it) is left out on its own. The other containers are still checked, so one odd container never hides another one's finding.
- Docker not installed, or not running, adds nothing.
- Image findings can be dismissed as expected. They come back when the container gets another image, a newer copy is downloaded, or the image passes a year.

## Deep Docker security scan (`docker_deep`)

> **In review.** The Deep Docker security scan described here is in [pull request #41](https://github.com/il00k/omarchy-omakeel/pull/41), which is not merged yet. Until it is, OmaKeel does not show this switch or these cards.

From one opt-in switch, off by default, which needs the Docker check on. Trivy reads your images from Docker's own copy (it never downloads one, and never scans licenses), and one narrow read-only Docker command reads how running containers are set up. Nothing uses `sudo`, and nothing is changed.

| Finding | Condition | Level |
| --- | --- | --- |
| Known security holes in an image | A High or Critical CVE on CISA's exploited list (KEV), in an image a running container uses | **Urgent** |
| Known security holes in an image | A KEV CVE in an image no container runs, or a CVE with a fix in a running container's image | **Warning** |
| Known security holes in an image | Any other High or Critical CVE: no fix yet, or no container runs the image, and none on the KEV list | **Quiet** |
| Files that look like passwords or keys | Trivy found a key-shaped file in the image. Only its path and kind are shown, never the key | **Warning** |
| Built to run as root, or other risky build settings | From the image's own settings | **Quiet** |
| Full control of your computer (privileged) | A running container is privileged | **Warning** |
| Can control Docker | Docker's control socket (`docker.sock`), or a folder that holds it, is shared into a running container | **Warning** |
| Shares your computer's network (host networking) | A running container uses host networking | **Quiet** |
| Trivy not installed, older data, could not check an image, images waiting or past the 40 OmaKeel reads, some running containers not read, CISA's exploited list missing (with Host CVEs off), images Docker did not describe, the deep scan unable to run because Docker refused or failed | A part of the scan could not run | **Quiet**. All but older data are gaps: the bar shows **?** instead of all clear while one shows |

- One card per image lists up to 300 CVEs, known-exploited ones first, with the package and the version that fixes it for the 150 most serious. Its level and counts use every hole, also past the list. Its id includes the image id, so the same CVE in two images is two cards.
- Each image is read at most once a day, one at a time, and a scan stops after about 6 minutes; images it did not reach wait for the next scan. Images past the 40 it reads are not read on any scan, and a quiet note says so. Trivy's list (about 50 to 80 MB) is downloaded at most once a day.
- An image that could not be read, or is still waiting, is never an all clear: its cards are never counted as resolved, it keeps its earlier snoozes, and the bar shows **?**.
- A running container whose settings cannot be read (for example more than 200 mounts) is left out on its own, and the board says not every container was checked instead of showing all clear.
- The image and container cards can be dismissed as expected, for example a harmless test key inside a public image, except a KEV hole in a running container, which is Urgent. None of the deep scan's notices can be dismissed for good (Trivy not installed, older data, an image not read or waiting, images past the 40 OmaKeel reads or not described by Docker, running containers' settings not read in full or in part, the exploited list missing, the scan unable to run), like every check that cannot run.
- Full details: [docs/scoring.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/scoring.md#deep-docker-security-scan-docker_deep) (this section is on `main` once pull request #41 is merged).

## Developer tools (`runtime-cve`)

> **Merged, not released yet.** The developer tools and kernel checks described here are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

From the **Developer tools** check (`runtimes`), on by default. It finds Node.js, pnpm, Bun, Python, Go, Deno and Ruby installed outside pacman, by mise, nvm, asdf, pyenv or by hand, and checks each exact version against a public security list: the Node.js security list for Node.js, and OSV for Go and pnpm. Python, Bun, Deno and Ruby are listed on the **Machine scan** card but not checked yet. A tool pacman installed is left to the Arch advisory check, so nothing is reported twice.

"In use" means your default version: the one you get outside a project folder. "Installed" means it is on disk, but only runs when a project asks for it.

| Condition | Level |
| --- | --- |
| A Critical or High flaw, in your default version, with a fixed release out | **Urgent** |
| The same, in a version only installed | **Warning** |
| On CISA's exploited list | **Urgent** in use, **Warning** installed |
| A Critical or High flaw with no fixed release yet | **Quiet** |
| Medium, Low or unrated | No finding; the **Machine scan** card counts them |

For example, Node.js 26.13.1 and 26.15.0 are flagged for a Critical flaw fixed in 26.15.1, and 26.15.1 is not. The fix is a command to copy, such as `mise use -g node@26.15.1` (or `mise uninstall node@26.13.1` for a version only installed). OmaKeel never runs it. A version range OmaKeel cannot read exactly is "could not tell", never a finding.

## Kernel security fixes (`kernel-cve`)

> **Merged, not released yet.** The developer tools and kernel checks described here are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

From the **Kernel security fixes** check (`kernel_cves`), on by default. It reads the kernel you are running (`7.3.10-4-omarchy` is Linux 7.3.10), asks OSV which known flaws affect that exact version, and checks each flaw's version ranges itself, so serious kernel flaws show before the Arch tracker lists them. A flaw the Arch check already lists is left to it. Each finding says whether this computer is exposed right now, in words and with its own shape:

| Label | Shape | When | Level |
| --- | --- | --- | --- |
| **Active exposure** | ■ | The part of Linux the flaw is in (a kernel module, such as `tls` for "Dirty Wrap") is loaded or built in | **Urgent** with a fix, **Warning** without |
| **Not exposed right now (module not loaded)** | □ | That module is not loaded. Linux can load it on demand, so the card says to update when a fix is out | **Quiet** |
| **Fix installed, reboot needed** | ▣ | A newer kernel with the fix is installed but not running | **Warning** |
| **Exposure unknown** | ? | OmaKeel does not know which module the flaw needs | **Warning** when Critical, **Quiet** when High |

A flaw on CISA's exploited list is **Urgent** unless its fix is installed. An urgent finding cannot be dismissed as expected; a quiet or warning one can, and a dismissed **Not exposed right now** flaw comes back when it becomes urgent: its module loads and a fixed kernel is out. With no fix yet, a loaded module makes it a **Warning**, and the dismissal holds. Answers are saved for 24 hours; offline, OmaKeel uses saved answers up to 30 days old with one quiet note, and never raises an alarm.

## Drift

Each scan is compared with the previous one: `+N new` and `-N resolved`. Drift is unknown on the first scan.

## Tool notices (`tool-*`)

Quiet hints about what could not be checked. When arch-audit is missing or failed, or KEV is not available, or (with the opt-in deep Docker scan) an image or running container could not be read, Trivy is missing, or Docker refused the scan, and nothing is urgent or a warning, the bar shows a neutral **?** instead of hiding, so a partial scan never looks all clear.

## Snoozes

**Acknowledge 7d** or **Acknowledge 30d** on the board hides one finding. A snooze ends early when the finding changes, for example when a fix appears. **Dismiss as expected** hides an expected warning or quiet finding with no end date, until it changes or becomes urgent; a key or password in a file, a check that cannot run, and an urgent finding can't be dismissed for good. Dismissed findings have their own **Dismissed** tab and count, and **Restore finding** brings one back. See [docs/snoozes.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/snoozes.md).
