# Troubleshooting

**Pages:** [[Home]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

```bash
python3 ~/.config/omarchy/plugins/io.github.il00k.omakeel/bin/omakeel-scan status
```

- **The icon never appears.** It is hidden while nothing is urgent or a warning. Check that a scan ran, that the findings are not only quiet or snoozed, and consider **Always show icon in bar**.
- **The icon shows "?".** A check could not run (arch-audit missing or failed, or CISA's exploited list not available). Fix the cause and press **Rescan**.
- **"The scan failed".** Run the scan in a terminal to see the full error. It usually means `python3` is missing or the state directory is not writable.
- **"Install arch-audit for package checks".** Run `sudo pacman -Syu --needed arch-audit`, then **Rescan**.
- **Listening ports are missing.** The port check needs `ss` (`iproute2`).
- **Docker ports are not reported.** Your user must be able to reach the Docker daemon.
- **The kernel reboot finding stays after a reboot.** Compare `uname -r` with `ls /usr/lib/modules`, then press **Rescan**.
- **The board does not open.** Confirm the plugin is enabled (`omarchy plugin list`) and run `omarchy-shell shell reloadPlugins`.
- **"Could not verify the fix".** `checkupdates` failed or `pacman-contrib` is not installed.
- **An MCP server or skill is marked as changed.** If you made the change on purpose, run `omakeel-scan agents-pin`.
- **An agent finding says a key is in plain text.** Move the key to an environment variable or a secret store, rotate it, and rescan.

Full guide: [docs/troubleshooting.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/troubleshooting.md).

## Report a problem

Open an issue at [github.com/il00k/omarchy-omakeel/issues](https://github.com/il00k/omarchy-omakeel/issues). Include the output of `omakeel-scan status --json` with anything sensitive removed, your Omarchy version, and the exact card or board text.
