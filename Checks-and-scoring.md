# Checks and scoring

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Coming in the next update.** The **Pin this change**, **Dismiss as expected**, and **Restore finding** buttons described here are in [pull request #32](https://github.com/il00k/omarchy-omakeel/pull/32), which is not merged yet. Until it is, accept an AI agent change from a terminal with `omakeel-scan agents-pin`, and acknowledge other findings for 7 or 30 days.

OmaKeel gives every finding one of three levels. Only **Urgent** and **Warning** light the bar. **Quiet** appears on the review board only.

| Level | Colour | Bar | Meaning |
| --- | --- | --- | --- |
| Urgent | red | shown | Act now. Something is exploitable or reachable from your network. |
| Warning | amber | shown | Act soon. A fix is ready, or a protection is off. |
| Quiet | none | board only | Recorded for your awareness. |

The scanner's switches are `host_cves`, `kernel`, `exposure` and `agents` (on by default), plus the five opt-in checks on [[Opt-in checks and prerequisites]].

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

## Drift

Each scan is compared with the previous one: `+N new` and `-N resolved`. Drift is unknown on the first scan.

## Tool notices (`tool-*`)

Quiet hints about what could not be checked. When arch-audit is missing or failed, or KEV is not available, and nothing is urgent or a warning, the bar shows a neutral **?** instead of hiding, so a partial scan never looks all clear.

## Snoozes

**Acknowledge 7d** or **Acknowledge 30d** on the board hides one finding. A snooze ends early when the finding changes, for example when a fix appears. **Dismiss as expected** hides an expected warning or quiet finding with no end date, until it changes or becomes urgent; a key or password in a file, a check that cannot run, and an urgent finding can't be dismissed for good. Dismissed findings have their own **Dismissed** tab and count, and **Restore finding** brings one back. See [docs/snoozes.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/snoozes.md).
