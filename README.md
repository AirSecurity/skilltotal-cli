# SkillTotal CLI

The command line for [SkillTotal by AIR](https://skilltotal.com): check an AI-agent add-on (a skill,
an MCP server, a plugin) before you install it, read its full public report, or check every add-on
in a checkout against your organization's SkillTotal policy in CI.

```
npx @air-security/skilltotal check owner/repo
npx @air-security/skilltotal report https://github.com/owner/repo/tree/main/skills/name
```

`check` and `report` need no account and no key. `check` exits non-zero when SkillTotal says the
add-on shouldn't be installed; add `--json` for an agent. The full usage is in
[packages/skilltotal/README.md](packages/skilltotal/README.md) and on
[skilltotal.com/developers](https://skilltotal.com/developers).

## Packages

| npm | What it is |
| --- | --- |
| [`@air-security/skilltotal`](https://www.npmjs.com/package/@air-security/skilltotal) | The CLI ([packages/skilltotal](packages/skilltotal)). |
| [`@air-security/scanner`](https://www.npmjs.com/package/@air-security/scanner) | The same CLI and version under a second name ([packages/scanner](packages/scanner)). |
| [`@skilltotal/cli`](https://www.npmjs.com/package/@skilltotal/cli) | The same CLI and version under the product's own scope ([packages/cli](packages/cli)). |

## This repository

SkillTotal's monorepo publishes it: each SkillTotal release whose CLI changed adds one commit here,
tagged vX.Y.Z, holding the npm folder of each package exactly as npm gets it. Pushing the tag runs
[`publish.yml`](.github/workflows/publish.yml), which publishes every package with npm trusted publishing: no npm
token exists, and npm's provenance on each version links back to the commit and run here. Changes
made in this repository are overwritten by the next version.

To report a problem or a wrong verdict, use [skilltotal.com/contact](https://skilltotal.com/contact).

## License

Apache-2.0, see [LICENSE](LICENSE) and [NOTICE](NOTICE).
