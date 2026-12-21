# Opt-in checks and prerequisites

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

Five checks add outside data or extra local reads, and each one is **off by default**. A switch that is off sends nothing, runs nothing and proves nothing. The CISA exploited list (KEV) is not one of these switches; it has been part of the default scan since 1.0.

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

No request carries a key, a token, a home-folder path, or anything beyond package names, versions and CVE ids.

Since v1.4.2, the OSV and CIRCL requests and the CISA KEV fetch all go through the same hardened HTTPS client. Every request uses port 443, and any other port is refused. Every redirect is checked the same way as the first URL (HTTPS, an allowlisted host, port 443, and no user name or password), and at most 5 redirects are followed. One 15 second budget covers the whole request, redirects and body included, so a slow server cannot hold a scan open. OmaKeel does not use `HTTPS_PROXY` or other proxy variables. The KEV client reaches only `www.cisa.gov`, and the OSV and CIRCL client cannot reach it.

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

Full details: [docs/intel.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/intel.md).
