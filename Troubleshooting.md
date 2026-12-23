# Troubleshooting

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Coming in v1.5.0.** The **Developer tools** and **Kernel security fixes** checks on this page are in [pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43), which is not merged yet. Until it ships, OmaKeel does not show these switches, cards or findings.

```bash
python3 ~/.config/omarchy/plugins/io.github.il00k.omakeel/bin/omakeel-scan status
```

- **The icon never appears.** It is hidden while nothing is urgent or a warning. Check that a scan ran, that the findings are not only quiet or snoozed, and consider **Always show icon in bar**, on the bar card or under **Checks** > **Display** > **Bar icon** on the board.
- **The icon shows "?".** A check could not run (arch-audit missing or failed, or CISA's exploited list not available), or OmaKeel could not read its last scan or run its scanner. Fix the cause and press **Rescan**.
- **"OmaKeel could not read its last scan".** `latest.json` is over 4 MiB, a symlink, not a regular file, or not a scan file, so the bar and board did not load it. Press **Rescan** to write a new one.
- **"OmaKeel could not run its scanner to read the last scan".** `omakeel-scan read-latest` did not run or crashed: `python3` is missing, or the plugin's `bin/omakeel-scan` is gone or broken. Install `python3` or reinstall the plugin, then reopen the board.
- **"The scan failed".** Run the scan in a terminal to see the full error. It usually means `python3` is missing or the state directory is not writable.
- **"Install arch-audit for package checks".** Run `sudo pacman -Syu --needed arch-audit`, then **Rescan**.
- **Listening ports are missing.** The port check needs `ss` (`iproute2`).
- **Docker ports are not reported.** Your user must be able to reach the Docker daemon. With **Docker containers and images** on (the default), Docker saying permission denied also shows one quiet note, "OmaKeel cannot see Docker"; see the next item before you add yourself to the `docker` group.
- **Docker containers and images are not checked.** Docker not installed or not running: OmaKeel says nothing, because there is nothing to check. **"OmaKeel cannot see Docker"**: Docker said permission denied, usually because your user is not in the `docker` group. Anyone in that group can take full control of this computer through Docker, so it is a real choice. To allow it, run `sudo usermod -aG docker $USER`, then log out and back in. If you would rather not, switch **Docker containers and images** off on the **Checks** tab. **"Docker could not be checked"**: run `docker ps` in a terminal to see the error, then rescan. **"Docker Hub could not be checked"**: you are offline, or Docker Hub did not answer or sent an answer OmaKeel could not read; your other findings are unchanged. None of these notices lights the bar.
- **The deep Docker scan did not check every image** (in review in [PR #41](https://github.com/il00k/omarchy-omakeel/pull/41), coming in v1.5.0). "Trivy is not installed": install it with `sudo pacman -Syu --needed trivy`; OmaKeel never runs it. "Using older vulnerability data": the daily download failed, so Trivy used its older list; check that you are online. "Images waiting for the next scan": each scan reads images for at most 6 minutes, so a big first scan takes a few scans. "Could not check the image": Trivy did not finish in time, or another Trivy run was using its files; rescan later. Java programs (`.jar` files) inside images are skipped until you run `trivy image --download-java-db-only` yourself once. None of these lights the bar, and none is an all clear.
- **Developer tools or the kernel were not checked**. "Developer tools and kernel could not be checked": OmaKeel could not reach the public lists and has nothing saved; check that you are online and rescan. Nothing was flagged because of it. "… were checked with saved results": the lists could not be reached, so OmaKeel used what it saved on the day named (at most 30 days old). The first scan of a day can take up to about a minute longer (never more than 100 seconds) while the kernel lookup answers; later scans that day send nothing. "OmaKeel could not read mise's list of tools": run `mise ls --json` from your home folder and fix any error. A tool missing from the **Machine scan** card may be on a PATH only your terminal sets up; tools mise installed are found either way. A program in a folder other users can change is never run. "OmaKeel could not read your kernel's version": the kernel's name is not one it can read, so the kernel check was skipped. None of these lights the bar.
- **The kernel reboot finding stays after a reboot.** Compare `uname -r` with `ls /usr/lib/modules`, then press **Rescan**.
- **The board does not open.** Confirm the plugin is enabled (`omarchy plugin list`) and run `omarchy-shell shell reloadPlugins`.
- **An update changed nothing.** The board still behaves as before, for example it does not remember its size. The running shell keeps the board it already loaded. Run `omarchy restart shell`.
- **"Could not verify the fix".** `checkupdates` failed or `pacman-contrib` is not installed.
- **An MCP server or skill is marked as changed.** If you made the change on purpose, press **Pin this change** on its card. From a terminal, `omakeel-scan agents-pin` accepts every change at once. If one file sets up the same MCP server more than once, for example under both `mcpServers` and `mcp`, its card has no **Pin this change**, and `agents-pin --finding` refuses it with exit code 4: remove or rename the copy you do not use, then pin the one you keep.
- **"The bar icon setting was not changed".** OmaKeel is not on the bar yet, so `omarchy bar set` failed. Add OmaKeel to the bar first, then try again. From a terminal: `omarchy bar put io.github.il00k.omakeel`.
- **The colours did not change.** The **Display** choices need one scan to have run. Run `omakeel-scan config` to see what is saved. The shapes show in every palette. In **Theme default** a shape keeps your theme's own colour only where that colour clears 3:1 on the background, on its own tint and on a selected row. A fainter theme colour, such as a muted gray, gives way to the text colour for the shape, and the tint keeps the theme's colour.
- **An agent finding says a key is in plain text.** Move the key to an environment variable or a secret store, rotate it, and rescan.

Full guide: [docs/troubleshooting.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/troubleshooting.md).

## Report a problem

Open an issue at [github.com/il00k/omarchy-omakeel/issues](https://github.com/il00k/omarchy-omakeel/issues). Include the output of `omakeel-scan status --json` with anything sensitive removed, your Omarchy version, and the exact card or board text.

- **A config "gained a riskier setting".** The first scan records which risky settings each agent and MCP config has. A file that later adds one (such as `bypassPermissions`, an unpinned `npx -y` package, or a new remote MCP host) is flagged until you accept it. Formatting, renames, and removed risks are never flagged. Press **Pin this change** if you made the change, or remove the setting. OmaKeel never edits the file.
