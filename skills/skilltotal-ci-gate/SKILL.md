---
name: skilltotal-ci-gate
description: Add or fix a SkillTotal check in CI so every pull request that adds or changes an AI agent add-on is checked before it merges. Use when setting up a repository's CI, when a SkillTotal check fails, or when asked to stop unsafe add-ons reaching main.
license: Apache-2.0
homepage: https://skilltotal.com
---

# Gate a pull request on SkillTotal

A check before installing protects one machine. A check in CI protects everyone who clones the
repository afterwards.

## When to use this

- Setting up CI on a repository that ships skills, plugins, MCP servers, sub-agents or rules.
- A SkillTotal check failed on a pull request and someone asks what to do.
- "Stop unsafe add-ons from being merged."

## The GitHub App

The usual way: a person installs SkillTotal's GitHub App on the repository once, and every pull
request that touches an add-on gets a check with its verdict. Nothing to add to the workflow file.
The steps are at <https://skilltotal.com/install/github>.

## In a workflow

Where the App is not wanted, the CLI is the gate. It exits non-zero when SkillTotal says an add-on
should not be installed:

```yaml
- name: SkillTotal
  run: npx @air-security/skilltotal check ${{ github.repository }}
```

Add `--json` when another step reads the result.

## When a check fails

Read the report the check links before changing anything. Then:

- A real finding: fix the add-on. Do not silence the check.
- A verdict you believe is wrong: say so on the report (Report a problem). Do not remove the gate to
  get green.
- `unknown` is not a failure and not a pass: it means SkillTotal has no verdict yet.

Never disable the check, lower it to a warning, or add an exception to get a pull request merged.
If it genuinely cannot pass, say exactly why and leave the decision to a person.

## More

<https://skilltotal.com/install/github> · <https://skilltotal.com/AGENTS.md>
