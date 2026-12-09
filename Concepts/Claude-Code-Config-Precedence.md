---
type: "concept"
domain: "[[Domain-3-Claude-Code-Configuration]]"
tasks:
  - "3.1"
  - "2.4"
tags:
  - "claude-code"
  - "mcp"
aliases:
  - "Claude Code Config Precedence"
  - "Config scopes"
  - "CLAUDE.md hierarchy"
  - "Settings precedence"
  - "MCP scopes"
  - ".local files"
confident: false
---
# Claude Code Config: Where It Goes and What Wins (Tasks 3.1, 2.4)

Three kinds of config, three rules: **CLAUDE.md files combine**, **settings override field by field**, **an MCP server comes whole from one place**.

<br>

## The folder picture
---

```
~/                            you, every project
├── .claude.json              MCP: user + local servers
└── .claude/
    ├── CLAUDE.md             your instructions
    └── settings.json         your settings

outer-repo/                   start claude here
├── .mcp.json                 MCP: team servers ✔ git
├── CLAUDE.md                 team instructions ✔ git
├── CLAUDE.local.md           yours ✘ gitignore it
├── .claude/
│   ├── settings.json         team settings ✔ git
│   ├── settings.local.json   yours ✘ not committed
│   └── rules/*.md            rules, some per path
└── services/inner-repo/      nested repo
    ├── .mcp.json             its servers if started here
    ├── CLAUDE.md             on demand from outer
    └── .claude/settings.json
```

`.mcp.json` sits at the repo root, **not** inside `.claude/`.

<br>

## What wins
---

```mermaid
flowchart TB
    subgraph MD["CLAUDE.md: all load and combine, in this order"]
        direction LR
        M1["Managed"] --> M2["~/.claude/"] --> M3["Parent folders"] --> M4["CLAUDE.md, then<br/>CLAUDE.local.md"] --> M5["Subfolders,<br/>on demand"]
    end
    subgraph SET["Settings: left beats right, per key"]
        direction LR
        S1["Managed"] --> S2["--settings"] --> S3["settings.local.json"] --> S4["settings.json"] --> S5["~/.claude/"]
    end
    subgraph MCP["MCP server: left wins, whole entry"]
        direction LR
        P1["Managed"] --> P2["Local"] --> P3[".mcp.json"] --> P4["User"] --> P5["Plugins,<br/>connectors"]
    end
    MD ~~~ SET ~~~ MCP
```

| | CLAUDE.md | Settings | MCP servers |
|---|---|---|---|
| Two sources say different things | Both load; later text is read last | The higher file wins that key | The higher source's **whole** entry is used |
| Lists | n/a | `permissions.allow` etc. merge across files | Fields never merge |
| Your private copy | `CLAUDE.local.md` | `settings.local.json` | Local scope in `~/.claude.json` |

<br>

## CLAUDE.md
---

- Loads at launch from `~/.claude/CLAUDE.md` and every folder from the top down to where you started; `CLAUDE.local.md` comes after `CLAUDE.md` in the same folder.
- A subfolder's `CLAUDE.md` loads only once Claude reads or edits a file there.
- `@path/file.md` imports another file; `.claude/rules/*.md` with `paths:` load only for matching files ([[Glob]]).
- `/memory` shows what loaded.

On the exam: put each instruction at the level that matches who needs it ([[Domain-3-Claude-Code-Configuration#3.1 Configure CLAUDE.md files with appropriate hierarchy, scoping, and modular organization|Task 3.1]]).

> [!tip] Exam tip
> A teammate doesn't get an instruction or an MCP server that works for you: it lives in a user-level file (`~/.claude/CLAUDE.md`, `~/.claude.json`), which git never shares. Move it into the committed project file (`CLAUDE.md`, `.mcp.json`).

^exam-tip

<br>

## Settings
---

> [!not-in-exam] Not in the exam guide: settings files

```json
{
  "enabledMcpjsonServers": ["github"],
  "disabledMcpjsonServers": ["legacy-db"],
  "permissions": {
    "allow": ["mcp__github__*"],
    "deny": ["mcp__github__delete_repo"]
  }
}
```

- Approves `.mcp.json` servers (`enableAllProjectMcpServers: true` approves all) and allows or denies their tools: `mcp__<server>__*` for all, `mcp__<server>__<tool>` for one.
- Read from the folder you start Claude Code in.

<br>

## MCP servers
---

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "${GITHUB_TOKEN}" }
    },
    "docs": { "type": "http", "url": "https://example.com/mcp" }
  }
}
```

- `${VAR}` or `${VAR:-default}` keeps secrets out of git. A `url` without `type` is an error: no `type` means stdio.
- `claude mcp add <name> --scope local|project|user`; local is the default.
- An admin's `managed-mcp.json` **replaces** every other source, not just outranks it.
- The docs don't say how `.mcp.json` is found in nested folders: check `/mcp` to see what's loaded.

On the exam: `.mcp.json` for shared team servers, `~/.claude.json` for personal or experimental ones, `${VAR}` for credentials ([[Domain-2-Tool-Design-and-MCP#2.4 Integrate MCP servers into Claude Code and agent workflows|Task 2.4]]).

<br>

## `.local` files
---

Your private copies, never committed: `settings.local.json` outranks `settings.json`, and `CLAUDE.local.md` is read after `CLAUDE.md`.

| File | Kept out of git? |
|---|---|
| `.claude/settings.local.json` | Automatically, **if Claude Code creates it** (adds it to your global git excludes). Made by hand: add it to `.gitignore` |
| `CLAUDE.local.md` | **No**: add it to `.gitignore` yourself |

<br>

## Related
---

- [[Claude-Technologies-Reference#Claude Code configuration|Claude Code configuration (reference)]]
- [[Claude-Technologies-Reference#MCP (Model Context Protocol)|MCP (reference)]]
- [[Claude-API-Model-Context-Protocol|Model Context Protocol (Claude API course)]]
