# The board

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

The review board lists every finding, shows the one you pick in detail, and offers the fix. It only reads `latest.json` and runs nothing on its own.

```bash
omarchy-shell shell summon io.github.il00k.omakeel '{}'
```

## Views

- **Findings**: host, AI agent and opt-in intel findings in one list, with count tiles, a **System posture** strip (kernel, reboot, firewall), filter tabs, search and snoozes.
- **MCP servers**: each shared MCP server once, with the agents that use it.
- **Checks**: each scanner check as a switch, plus prerequisite cards for missing optional tools.
- **Snoozed**: findings you acknowledged for 7 or 30 days.

Each detail pane is split into **Overview**, **Proof & location**, **CVEs**, and **Recommended fix**. CVE ids link to the Arch Security Tracker, with an **NVD** link beside them.

## Board size

The board opens as a compact card (up to 980×680). **Expand** in the header, or `F11`, fills the screen with a comfortable margin, and **Restore** or `F11` goes back. Drag the grip in the bottom-right corner (bottom-left in a right-to-left language) to draw the board out to any size that fits your screen, from 640×420 up to the screen edges. The board remembers the size you drag it to and whether it was expanded, also after the shell restarts. Double-click the grip to return to the default size and forget the saved one. The size is saved as `board_width`, `board_height`, and `board_expanded` in `~/.config/omakeel/config.json`. A board under 640 px high hides the change since the last scan, the count tiles, and the **System posture** strip.

## Proof and location

**Copy proof** copies the snippet. **Open folder** opens an existing folder, and **Open file** opens only a regular, non-executable text or config file. Programs, libraries, `.desktop` launchers, and anything under `/proc`, `/sys`, or `/dev` are never opened. **Copy path** is always there when a path is listed.

## Send to agent

**Send to agent** opens your default agent with the finding, after you confirm. Since v1.4.2 it takes two clicks. After you click **Send to agent**, the board shows what will happen: "Launches <agent> in an interactive terminal with its own configured tool permissions, apart from a read-only or plan mode OmaKeel can turn on for it. Use Copy fix prompt if you want to review or paste it yourself." Nothing launches until you click **Launch <agent>**, and **Cancel** sends nothing. Where the agent has a read-only or plan-mode flag, OmaKeel passes it. The prompt itself asks the agent to explain the risk and propose the fix, and to ask before changing any file or running any command, but the agent runs with its own configured permissions apart from that flag.

The confirmation belongs to the card it came from. Selecting another finding, a rescan or list change where that finding is gone or its fix prompt changed, or closing the board drops it, so **Launch** can never send a different finding than the one you clicked. After sending, the board says "Verify by rescanning".

## Copy fix prompt

**Copy fix prompt** puts a Markdown prompt on the clipboard for T3 Code, Claude Code, Codex, Gemini, or Grok. The proof snippet is never copied.

## Theme contrast

The board's text meets WCAG 2.x 4.5:1 contrast on the stock Omarchy palettes the tests cover: Catppuccin Mocha, Catppuccin Latte, Rose Pine Dawn, and Matte Black.

Full details: [docs/board.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/board.md).
