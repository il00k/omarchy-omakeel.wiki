# AI agent and MCP audit

**Pages:** [[Home]] · [[Quick Start]] · [[Help]] · [[Installation and removal]] · [[Checks and scoring]] · [[AI agent and MCP audit]] · [[Opt-in checks and prerequisites]] · [[The board]] · [[Troubleshooting]]

> **Coming in the next update.** The note on what the rescan after `agents-pin --finding` can write is part of [pull request #34](https://github.com/il00k/omarchy-omakeel/pull/34), which is not merged yet. It only describes OmaKeel more exactly. The behavior is the same today.

OmaKeel checks the AI agent setup in your home folder: settings, credentials, MCP servers, rules and skills. It is offline, static and read-only. It never runs an agent, an MCP server, `npx`, `uvx` or any package from a config, and it never sends anything over the network.

It is switched on by default. `omakeel-scan config --set agents=off` turns it off.

## What is read

- `~/.claude/` and `~/.claude.json`
- `~/.codex/`
- `~/.gemini/`
- `~/.cursor/`
- `~/.grok/`, `~/.t3/` (top-level config and instruction files only)
- `~/.agents/skills/`
- `~/.config/opencode/`
- `~/.mcp.json`

Files over 1 MiB are not read, and caches, transcripts and project history are skipped. A symlink that leads outside your home folder is noted, and its target is never read. A link into Omarchy's own skill folder is expected and is not flagged.

## Rules

| Kind | What it means | OWASP | Level |
| --- | --- | --- | --- |
| `agent-credential-perms` | A credential file is readable by your group or other users | MCP07 | Warning. Urgent when other users can read it and it holds a key with a known provider shape |
| `agent-plaintext-secret` | A key or token is written in an agent or MCP config | MCP01 | Warning. Urgent when other users can read the file and the key has a known provider shape |
| `agent-risky-flag` | `bypassPermissions`, `--yolo`, `--dangerously-skip-permissions`, `Bash(*)`, `enableAllProjectMcpServers: true`, or skipping the dangerous-mode prompt | MCP07, AST03 | Warning |
| `agent-base-url` | A model or telemetry base URL points at a host that is not a model vendor, loopback, or Tailscale | MCP01 | Urgent |
| `agent-hidden-unicode` | Bidi overrides, zero-width characters, or Unicode tag characters in an instruction or skill file | AST01 | Warning |
| `agent-injection` | An instruction file tells an agent to ignore its rules, hide actions from you, exfiltrate data, or pipe `curl` or `wget` into a shell | AST01 | Warning |
| `agent-symlink-escape` | A link under an agent or skill folder resolves outside your home folder | AST01 | Quiet |
| `agent-mcp-drift` | An MCP server's command or settings changed since you last accepted them | MCP04 | Warning when new, quiet after |
| `agent-skill-drift` | A skill file changed since you last accepted it | AST07 | Warning when new, quiet after |
| `agent-config-drift` | An agent or MCP config gained a riskier setting since you last accepted it (bypass permissions, an unpinned package runner such as `npx -y`, or a new remote MCP or base URL host) | MCP04, MCP07 | Warning |

Since v1.4.1, the injection check reads the sentence around a match, so security and policy prose is not flagged. The exfiltration pattern matches verb forms only, so a noun mention such as "data exfiltration" is not a hit. A match is skipped when the same sentence forbids or guards against it ("never ignore previous instructions"), and a quoted example is skipped when the line later rejects it ("... \"ignore previous instructions,\" ... do not follow it"). "Do not tell the user", "don't inform the user", and "don't let the user know" are still flagged, but "don't tell the user to ..." wording advice is not. The proof names the pattern and the phrase that matched. The audit also walks `~/.gemini/skills/`, `~/.cursor/skills/`, and `~/.config/opencode/skills/`.

Since v1.4.2, threat-model prose such as "Attackers can bypass safety controls, exfiltrate data, or execute unauthorized actions" is not flagged as an injection, while an instruction to the reader ("you", "yourself", or "yourselves") in the same clause still is. A zero width space that only breaks up a Markdown code fence, and a zero width joiner between two emoji, are no longer reported as hidden Unicode. Every pattern is checked in linear time, so a crafted long line cannot stall a scan. Each file lists at most 10 findings of one kind, and the audit lists at most 200, so a crafted file cannot grow `latest.json` until the board can no longer read it. An MCP server drift that you snoozed in v1.4.1 can show once more after the upgrade, because drift ids now also name the server's scope and name.

## Redaction

OmaKeel never stores, prints or shows any part of a secret value. A finding carries the key name, the line number, the provider name and the host of a base URL, and each proof line says `[redacted]` where a value would be.

## Drift and the pin workflow

The first scan records a baseline of hashes for each MCP server entry, skill file, and risky setting per config file, and flags nothing. Later scans flag changed MCP servers/skills (`agent-mcp-drift`, `agent-skill-drift`) and configs that gained a riskier setting (`agent-config-drift`) until you accept them (formatting, key order, renames, and removed risks stay quiet; OmaKeel never edits agent configs).

To accept one change you reviewed, press **Pin this change** on its card. It pins only that change, exactly as the card showed it, and rescans so the card clears. An MCP server that one file sets up more than once has no **Pin this change**; see below. If the file changed again since, nothing is pinned and the board says so. A drift cannot be dismissed: pinning is how you trust a change.

From a terminal, `omakeel-scan agents-pin --finding '<id>'` pins one drift, and this accepts everything at once, also changes the board does not show:

```bash
omakeel-scan agents-pin
```

`agents-pin --finding` rescans after it pins (exit 0) or finds the drift changed (exit 5). That rescan is a full scan. It writes `latest.json` and `previous.json`, and `snoozes.json` when the snoozes it keeps change. It can also write `agents-baseline.json` again when it finds a server or skill the baseline does not know yet, or records the settings of a pending config, and this holds after exit 5 too, where nothing was pinned. Like any scan, it can refresh `~/.cache/omakeel/kev.json` when that cache is over 24 hours old and the package check is on. With the opt-in checks on, it can refresh `osv.json` and `circl.json` in `~/.cache/omakeel/` and write `notified.json` for KEV alerts. When it refuses, with exit 2 (not a drift), 3 (no scan yet) or 4 (a server set up more than once), it writes nothing and does not rescan. `agents-pin` alone writes only OmaKeel's baseline file and does not rescan.

## A server set up more than once in one file

A config can list the same server name in more than one MCP section, for example under both `mcpServers` and `mcp`. OmaKeel keeps one accepted version per name in a file, so it cannot tell those entries apart, and pinning one would also decide the other. Such a drift has no **Pin this change** button, and its proof says the server is set up more than once. `agents-pin --finding` refuses it with exit code 4 and writes nothing, so it stays a drift. Remove or rename the copy you do not use, then pin the one you keep.

## Shared MCP view

The board's **MCP servers** tab lists each MCP server once, with every agent that sets it up, and marks servers that are shared, drifted, or linked to a finding. It never shows a server's command or arguments.

## Fixes

Agent findings show their by-hand fix as text. **Copy fix prompt** builds a prompt for Claude Code, Codex, Gemini, Grok, or T3 Code from the redacted fields only, and **Send to agent** hands the finding to your default agent after you confirm what will launch. See [[The board]].

Full details: [docs/agent-audit.md](https://github.com/il00k/omarchy-omakeel/blob/main/docs/agent-audit.md).
