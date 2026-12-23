# Installation and removal

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Coming in v1.5.0.** The **Developer tools** and **Kernel security fixes** checks on this page are in [pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43), which is not merged yet. Until it ships, OmaKeel does not show these switches, cards or findings.

OmaKeel needs Omarchy 4.6.1 or later. Its scanner uses only the Python 3 standard library, so there is nothing to `pip install`.

## Requirements

| Needed for | Package | Required? |
| --- | --- | --- |
| Running the scanner | `python3`, `pacman` (in Arch) | Yes |
| Checking fixes against your mirror | `checkupdates` (part of `pacman-contrib`, which needs `fakeroot`) | Recommended. Without it, the board says the fix could not be verified |
| Listening ports | `ss` (part of `iproute2`) | Recommended |
| Package vulnerabilities | `arch-audit` | Optional. Without it, OmaKeel shows a quiet hint and still runs the other checks |
| Firewall state | `ufw` | Optional. Without it, OmaKeel reports the firewall as not installed |
| Docker ports, and Docker containers and images (on by default), plus Newer Docker images online (off by default, needs the internet) | `docker`, already there if you use Docker (your user must reach the daemon, usually through the `docker` group) | Optional. Without Docker, these checks say nothing. Do not install Docker just for OmaKeel |
| Developer tools and Kernel security fixes (on by default, need the internet) (coming in v1.5.0, [PR #43](https://github.com/il00k/omarchy-omakeel/pull/43)) | Nothing to add. It reads `mise` if you use it, and the tools on your PATH | Built in. Do not install mise or any tool just for OmaKeel |
| Copy-to-clipboard for fixes | `wl-clipboard` (`wl-copy`) | Optional |
| Deep Docker security scan, images part (off by default; in review, coming in v1.5.0, [PR #41](https://github.com/il00k/omarchy-omakeel/pull/41)) | `trivy` (`sudo pacman -Syu --needed trivy`) | Optional. Without it, that scan still checks running containers' settings and shows a quiet note with the install command |
| Firmware updates (opt-in) | `fwupd` (`fwupdmgr`) | Optional |
| KEV desktop alerts (opt-in) | `omarchy-notification-send` or `notify-send` (`libnotify`) | Optional |

```bash
sudo pacman -Syu --needed arch-audit pacman-contrib
```

OmaKeel never runs this for you.

## Add the plugin

```bash
omarchy plugin add https://github.com/il00k/omarchy-omakeel --enable
```

This clones the plugin into `~/.config/omarchy/plugins/io.github.il00k.omakeel/`. `--enable` puts the bar widget in the right section of the bar. You can move it later with `omarchy plugin enable io.github.il00k.omakeel <placement>`.

To check a copy of the repository before adding it: `omarchy plugin validate .`

## First scan

On first run the widget starts a scan automatically. Results are written to `~/.local/state/omakeel/latest.json`. To scan on demand, press **Rescan** on the bar card or board, or run:

```bash
python3 ~/.config/omarchy/plugins/io.github.il00k.omakeel/bin/omakeel-scan scan
python3 ~/.config/omarchy/plugins/io.github.il00k.omakeel/bin/omakeel-scan status
```

## Open the board

```bash
omarchy-shell shell summon io.github.il00k.omakeel '{}'
```

A click on the bar icon opens the compact peek; **Open board** on that card opens the review board.

## Optional: daily scan with a systemd user timer

```bash
PLUGIN=~/.config/omarchy/plugins/io.github.il00k.omakeel
install -Dm644 "$PLUGIN/contrib/systemd/omakeel-scan.service" ~/.config/systemd/user/omakeel-scan.service
install -Dm644 "$PLUGIN/contrib/systemd/omakeel-scan.timer" ~/.config/systemd/user/omakeel-scan.timer
systemctl --user daemon-reload
systemctl --user enable --now omakeel-scan.timer
```

To remove the timer:

```bash
systemctl --user disable --now omakeel-scan.timer
rm ~/.config/systemd/user/omakeel-scan.{service,timer}
systemctl --user daemon-reload
```

## Optional: rescan after every package change (pacman hook)

The hook needs the user service above. Replace `YOUR_USER` in `contrib/pacman/omakeel-scan.hook` with your login name, then:

```bash
sudo install -Dm644 ~/.config/omarchy/plugins/io.github.il00k.omakeel/contrib/pacman/omakeel-scan.hook \
  /etc/pacman.d/hooks/omakeel-scan.hook
```

Remove it with `sudo rm /etc/pacman.d/hooks/omakeel-scan.hook`.

## Update and remove

```bash
omarchy plugin update io.github.il00k.omakeel     # update, then
omarchy restart shell                              # load the new version
omarchy plugin remove io.github.il00k.omakeel
```

Restart the shell after each update. The running shell keeps the board it has already loaded, so the old board stays until the shell restarts.

Removing the plugin leaves your scan data and snoozes in `~/.local/state/omakeel/` and `~/.config/omakeel/`. To clear everything, including caches:

```bash
rm -r ~/.local/state/omakeel ~/.config/omakeel ~/.cache/omakeel
```
