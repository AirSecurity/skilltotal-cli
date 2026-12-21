---
name: skilltotal-audit-installed
description: Audit everything already installed — every MCP server in a .mcp.json, every skill in a skills folder, every plugin and rules file — against SkillTotal's verdicts in one pass. Use when the user asks what is installed, whether any of it is risky, or to review a machine or a repository's agent setup.
license: Apache-2.0
homepage: https://skilltotal.com
---

# Audit what is already installed

Checking before installing covers what comes next. This covers what is already there — which is
where the risk usually sits, because it arrived before anyone was checking.

## When to use this

- "Which of my skills are risky?", "check every server in my .mcp.json", "audit this machine".
- When taking over a project, or before giving an agent access to one.
- After a dependency or a marketplace update brought new add-ons in.

## How to audit

Collect what is installed, then check it in one call. One request, up to 50 items with a key and 10
without:

```bash
curl -X POST https://api.skilltotal.com/v1/public/lookup:batch \
  -H "content-type: application/json" \
  -d '{"items":[{"name":"pdf","type":"skill"},{"url":"https://github.com/owner/repo"}]}'
```

Each item is a `url` (a GitHub link), a `hash` (a 64-hex content hash), or a `name` with a `type`.
An MCP server you have only as a config entry goes as `mcp`; a settings hook as `hook`. The answers
come back in the order asked, with the worst `decision` over them all.

Where to look:

- MCP servers: `.mcp.json`, `~/.claude.json`, the client's own config.
- Skills: `.claude/skills/`, `~/.claude/skills/`, a `skills/` folder in the project.
- Plugins: `.claude-plugin/`, the marketplaces the client has added.
- Rules and instructions: `AGENTS.md`, `CLAUDE.md`, `.cursor/rules`.

## What to report

List the items worst first. For each one that is not `allow`, give the name, what was found and the
report's link. Say plainly how many came back `unknown`: those are not checked, which is not a pass,
and they are the ones worth scanning.

Do not uninstall anything on your own. Say what you found and let the user decide.

## More

<https://skilltotal.com/AGENTS.md> · <https://skilltotal.com/developers>
