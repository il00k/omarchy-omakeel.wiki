# The board

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Merged, not released yet.** The **Developer tools** and **Kernel security fixes** checks on this page are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

The review board lists every finding, shows the one you pick in detail, and offers the fix. It only reads `latest.json` and runs nothing on its own.

```bash
omarchy-shell shell summon io.github.il00k.omakeel '{}'
```

## Views

- **Findings**: host, AI agent, Docker, developer tool and kernel, opt-in deep Docker scan, and opt-in intel findings in one list, with count tiles, a **System posture** strip (kernel, reboot, firewall, machine scan), filter tabs, search, snoozes and dismissals.
- **MCP servers**: each shared MCP server once, with the agents that use it.
- **Checks**: each scanner check as a switch, plus prerequisite cards for missing optional tools. **Docker containers and images** is on by default; **Newer Docker images online** is off by default. **Deep Docker security scan** (in review in [PR #41](https://github.com/il00k/omarchy-omakeel/pull/41)) is off by default; below the switches, its card says what it found, one line at a time, each line led by its state's shape and said in words, with when images were last read and a **How do I know I'm protected?** note.
- **Snoozed**: findings you acknowledged for 7 or 30 days.
- **Dismissed**: findings you dismissed as expected. Each stays hidden until it changes, and **Restore finding** shows it again. Its row shows the hollow ○ instead of its level's filled shape, and the header has a **Dismissed** count tile.

Each detail pane is split into **Overview**, **Proof & location**, **CVEs**, and **Recommended fix**. Below them: **Pin this change** on an AI agent drift (not on an MCP server one file sets up more than once: that card has no Pin, and its **Recommended fix** says to remove or rename the copy you do not use), **Dismiss as expected** on other warnings and quiet findings (not on a key or password in a file, a check that cannot run, or an urgent finding; the board says why), and **Acknowledge 7d** / **Acknowledge 30d**. The buttons are off while the scanner runs, and the board says in words what each one did. **Dismiss as expected** dismisses only the finding its card showed, checks it again first, and shows it as dismissed only if that check agrees. CVE ids link to the Arch Security Tracker, with an **NVD** link beside them. A CVE in a developer tool, the kernel, or a Docker image (deep Docker scan) links to NVD only, since it is not an Arch package's.

## Machine scan

> **Merged, not released yet.** The developer tools and kernel checks described here are merged into main ([pull request #43](https://github.com/il00k/omarchy-omakeel/pull/43)) and are not in a release yet. You get them by installing from main, or with the next release.

The **System posture** strip has a fourth item, **Machine scan**, with a short summary such as "4 dev tools, kernel 7.3.10", or "Lists not reached" when nothing could be checked. On the **Checks** tab, the **Developer tools** and **Kernel security fixes** switches (both on by default) are followed by a **Machine scan** card: "Checked 4 developer tools and your running kernel (7.3.10) on …", one line per tool, a line for the kernel, "Reboot needed to finish a kernel update" when a newer kernel waits, and "Using saved results from …" when the lists could not be reached. So a clean machine still shows it was scanned. A kernel flaw's card and row name its exposure with a shape of its own, never a level's: ■ **Active exposure**, □ **Not exposed right now (module not loaded)**, ▣ **Fix installed, reboot needed**, ? **Exposure unknown**. A CVE from an upstream list opens NVD.

## Board size

The board opens as a compact card (up to 980×680). **Expand** in the header, or `F11`, fills the screen with a comfortable margin, and **Restore** or `F11` goes back. Drag the grip in the bottom-right corner (bottom-left in a right-to-left language) to draw the board out to any size that fits your screen, from 640×420 up to the screen edges. The board remembers the size you drag it to and whether it was expanded, also after the shell restarts. Double-click the grip to return to the default size and forget the saved one. The size is saved as `board_width`, `board_height`, and `board_expanded` in `~/.config/omakeel/config.json`. A board under 640 px high hides the change since the last scan, the count tiles, and the **System posture** strip.

## Scrolling

Every pane that scrolls uses the same scroll bar: the findings list, the selected finding's detail, the **MCP servers** and **Checks** tabs, the notices, and the Quick Start.

- While a pane has more than fits, its bar stays on, on the right (on the left in a right-to-left language). It hides once the content fits. The bar can be dragged.
- The pane always keeps room for the bar and a 12 px gutter beside its content, whether the bar shows or not, so text, cards, code blocks, and buttons never run under it and never rewrap when it appears. The gutter moves to the other side with the bar. The detail's rows of buttons and links wrap rather than run into the gutter, on the smallest board and with longer labels.
- The handle widens and brightens under the pointer and while you drag it, inside a bar of fixed width, so the highlight never moves the content. It follows the keys, the wheel, the touchpad, and a drag alike.
- The mouse wheel and two-finger touchpad scrolling move it as you would expect: one wheel notch moves the same distance every time, and the touchpad moves as far as your fingers.

Keys scroll the pane you are on, never past either end:

- On the **Findings** tab, `j`, `k`, and the arrows move the list, so `Page Down` and `Page Up` scroll the selected finding's detail by a page and `Shift+Down` and `Shift+Up` by a line. `Page Down`, `Page Up`, `Shift+Down`, and `Shift+Up` also work from the search box. A finding you select opens at the top of its detail.
- On the **MCP servers** and **Checks** tabs, `j`, `k`, and the arrows scroll the tab by a line, `Shift` with an arrow does too, and `Page Down` and `Page Up` by a page. Each tab opens at its top. Clicking a tab takes the keys from the search box, so they work at once.
- While the Quick Start is open, the same keys scroll it instead. See below.

## Quick Start

The **?** button in the header opens a short Quick Start over everything below the title row. The title, the time of the last scan and what changed since the one before, and the **?**, **Expand**, and **Close** buttons stay in view. It has four cards: the levels and the bar icon, moving around and resizing the board, what OmaKeel checks, and what it never does. When it does not fit, for example on a 1366×768 laptop screen, the pane scrolls with the board's scroll bar, described in [Scrolling](#scrolling).

- It opens only from **?** and closes with **?**, **Back to the board**, or `Esc`. The first `Esc` closes the Quick Start, and the next one closes the board. Every open of the board starts with it closed.
- While it is open, every control it covers is disabled, so neither `Tab` nor the pointer reaches the search box, the list, or a button under it, not even as a hover. `j`, `k`, and the arrow keys scroll it by a line and `Page Up` and `Page Down` by a page, never past either end, and never move the findings list under it. `F11` still expands or restores the board.
- It never changes the board's size or saves anything. The grip stays on top and works while it is open.
- **Open full Help** opens the fixed [[Help]] page on the GitHub Wiki. The address is fixed in the plugin, and no part of it comes from `latest.json`.
- It uses the same background, cards, and buttons as the rest of the board, so it keeps the same contrast.

## Proof and location

**Copy proof** copies the snippet. **Open folder** opens an existing folder, and **Open file** opens only a regular, non-executable text or config file. Programs, libraries, `.desktop` launchers, and anything under `/proc`, `/sys`, or `/dev` are never opened. **Copy path** is always there when a path is listed.

## Send to agent

**Send to agent** opens your default agent with the finding, after you confirm. Since v1.4.2 it takes two clicks. After you click **Send to agent**, the board shows what will happen: "Launches <agent> in an interactive terminal with its own configured tool permissions, apart from a read-only or plan mode OmaKeel can turn on for it. Use Copy fix prompt if you want to review or paste it yourself." Nothing launches until you click **Launch <agent>**, and **Cancel** sends nothing. Where the agent has a read-only or plan-mode flag, OmaKeel passes it. The prompt itself asks the agent to explain the risk and propose the fix, and to ask before changing any file or running any command, but the agent runs with its own configured permissions apart from that flag.

The confirmation belongs to the card it came from. Selecting another finding, a rescan or list change where that finding is gone or its fix prompt changed, or closing the board drops it, so **Launch** can never send a different finding than the one you clicked. After sending, the board says "Verify by rescanning".

## Copy fix prompt

**Copy fix prompt** puts a Markdown prompt on the clipboard for T3 Code, Claude Code, Codex, Gemini, or Grok. The proof snippet is never copied.

## Display and accessibility

The **Display** card at the end of the **Checks** tab sets how the board and the bar card look. Each choice is saved as soon as you click it, with no rescan, and the chosen button starts with ✓. The defaults keep the usual look.

| Row | Choices | What it does |
| --- | --- | --- |
| **Colors** | **Theme default**, **Colorblind-safe**, **High contrast** | **Colorblind-safe** uses blue for all clear, amber for warnings, and vermilion-magenta for urgent, with no green and no red-against-green pair. **High contrast** uses brighter versions and pure white or black text. Every palette, Theme default included, shows the status shapes below. |
| **Text size** | **Normal**, **Large** | **Large** draws the text on the board, its buttons, and the bar card 1.25 times as large. The board window keeps its size, but its smallest size grows to 800×525 so a whole finding row still fits. |
| **Borders** | **Normal**, **Strong** | **Strong** draws solid 2 px borders around tiles, cards, badges, chips and notices. |
| **Bar icon** | **Always show**, **Hide when clear** | The **Always show icon in bar** setting, also on the bar card as an **On** or **Off** button. A choice shows at once, and a second click while the first is saved is saved after it. It changes only OmaKeel's own `alwaysShow`, through `omarchy bar set`. |

In every palette every status has its own shape, which replaces the row dots. In Theme default a shape takes your theme's colour where it clears 3:1, and the text colour where the theme's colour is too faint, such as a muted gray. The card's headline leads with the same shape as the bar, ✓ when all is clear. In **Colorblind-safe** and **High contrast**, the bar colours only the shape and keeps the shield and the count in its own text colour, at 4.5:1.

| Status | Shape |
| --- | --- |
| Urgent | ▲ |
| Warning | ◆ |
| Quiet | ● |
| Snoozed | ◔ |
| All clear | ✓ |
| Dismissed | ○ |
| Not checked | ? |
| Scanning | … |

`Tab` and `Shift+Tab` move through every button, link, OWASP chip, the fix command box and the grip, with a 2 px ring around the focused one, and a pane scrolls the focused control into view. `Enter` or `Space` presses it and keeps the ring, even with the pointer resting on the button, and a pressed **Display** choice keeps the focus. A pointer click hides the ring again. Nothing flashes, pulses or spins.

A choice still being saved when you close the board is saved anyway.

From a terminal: `omakeel-scan config --set palette=colorblind` (or `contrast`, `theme`), `text_size=large`, `borders=strong`, or `=default` to go back.

## Theme contrast

The board's text meets WCAG 2.x 4.5:1 contrast on the stock Omarchy palettes the tests cover: Catppuccin Mocha, Catppuccin Latte, Rose Pine Dawn, and Matte Black. The Colorblind-safe and High contrast palettes are also tested on every installed theme. Each status colour clears 3:1, text clears 4.5:1, and blue, amber and vermilion-magenta stay apart under simulated red-green and blue-yellow colorblindness.

Full details: [docs/board.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/board.md).
