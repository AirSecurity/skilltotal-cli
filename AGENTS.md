# AGENTS.md

Instructions for AI coding agents working in this repository.

## What this repository is

A mirror. Every file here is written by SkillTotal's release and overwritten by the next one, so a
change made here does not survive. Each commit is one published version of the SkillTotal CLI,
tagged `vX.Y.Z`, holding each npm package's folder exactly as npm receives it.

- Do **not** edit `packages/*` or `.github/workflows/publish.yml`: both are generated.
- Do **not** open a pull request here. The source is SkillTotal's monorepo; say so instead.
- To report a wrong verdict or a bug in the CLI, use <https://skilltotal.com/contact>.

## Using the CLI

No account and no key:

```bash
npx @air-security/skilltotal check owner/repo
npx @air-security/skilltotal report https://github.com/owner/repo/tree/main/skills/name
```

`check` exits non-zero when SkillTotal says the add-on should not be installed, so it works as a
gate in a script or in CI. Add `--json` when an agent is reading the output rather than a person.

## Using SkillTotal from an agent

Checking an add-on before you install it, from an agent, is a job of its own, and SkillTotal
publishes the brief for it:

- <https://skilltotal.com/AGENTS.md> — when to check, how to call, and what to tell the person.
- <https://skilltotal.com/llms.txt> — the whole site as an index, with a section index per area.
- <https://skilltotal.com/auth.md> — how an agent gets credentials, and what it can do without any.
- <https://skilltotal.com/.well-known/ard.json> — every agentic resource SkillTotal publishes.

## Verifying a release

Each version on npm carries provenance linking back to the commit and workflow run here
(`npm view @air-security/skilltotal dist.attestations`). All three package names publish the same
bundle: if they differ, something is wrong, and the release refuses to publish.
