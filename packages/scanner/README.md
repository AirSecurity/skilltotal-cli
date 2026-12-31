> `@air-security/scanner` is an alias of [`@air-security/skilltotal`](https://www.npmjs.com/package/@air-security/skilltotal): the same CLI and version, published together. Either name works with `npx`.

# SkillTotal CLI

`@air-security/skilltotal` is SkillTotal by AIR on the command line: AIR's security verdict on AI-agent
add-ons (skills, MCP servers, plugins). `@air-security/scanner` and `@skilltotal/cli` are the same CLI
under other names.

```sh
npx @air-security/skilltotal check https://github.com/anthropics/skills/tree/main/skills/pdf
npx @air-security/skilltotal check owner/repo          # every add-on in a repository, worst first
npx @air-security/skilltotal check pdf --type skill     # by name
npx @air-security/skilltotal report owner/repo/path     # the whole public report: every finding
npx @air-security/skilltotal check owner/repo --json    # for agents: the answer plus "guidance"
```

`check` and `report` read SkillTotal's existing public reports. They never use your scans (a public link with no report may get SkillTotal's own scan) and never send
a file, and they need no key (a small per-IP limit applies). With `SKILLTOTAL_API_KEY` set to an API key
(SkillTotal > API keys) each call counts as one of your plan's lookups, at your plan's rate limit.

- **What they print**: the verdict (Safe, Potential risk, Unsafe, Malicious), the decision (allow, review,
  block), the risk counts, the top findings and the report's link. A link that holds several add-ons lists
  them worst first, with the repository's own verdict. A name several add-ons share lists them all.
- **Not checked is never a pass.** An add-on SkillTotal has no public report for, or a type public scans
  don't read, says so and links the page where you can scan it.
- **Checked is never a pass either.** An MCP server or plugin SkillTotal's own checks read with no risk
  found, but that no scan read, prints `Checked` with what was checked and that those checks don't see
  what it does when it runs. Its decision is unknown.
- **Partly scanned is never a pass.** A repository or folder with add-ons no scan has read yet answers
  unknown, even where everything scanned is Safe, says how many are left and links the report that scans
  them. A risk found still blocks. A repository with an add-on that can't be scanned (too large for the
  scanner) stays unknown, so `--strict` fails there.
- **`--json`** prints the API's answer with `guidance`, the same as SkillTotal's MCP server gives:
  `proceed`, `ask_user`, `do_not_install`, `not_checked` or `checked_only`.
- **Exit codes**: 1 when the decision is block, else 0. With `--strict`, anything but a plain allow
  (review, not checked, Checked, a shared name) exits 1 too. 2 is a bad option or an input SkillTotal can't look
  up; 3 is the API couldn't be used.

The API behind them is documented at https://skilltotal.com/openapi.json and
https://skilltotal.com/developers.

## `skilltotal check <folder>`: add-ons on this computer

```sh
npx @air-security/skilltotal check ~/.claude/skills            # each skill there, by its content
npx @air-security/skilltotal check ./.claude --scan            # and scan the ones SkillTotal doesn't know
```

An argument that is a path (it starts with `./`, `../`, `/`, `~` or a drive like `C:\`, or is `.`) is
read on this computer. Each add-on in it is checked by its **content hash**, this exact version, never by
its name: a skill called `pdf` on your disk isn't someone else's `pdf`. Only the hashes are sent, it
never uses a scan, and it works without a key. A version SkillTotal has no report for prints as not
checked: never a pass, and never a same-named add-on's verdict.

In a git checkout it reads the files git tracks and the ones git neither tracks nor ignores; elsewhere, every
file outside `node_modules/` and `.git/`.

`--scan` sends the add-ons SkillTotal has no report for, and only those: their own files, with MCP `env`
and `headers` removed first, to `POST /v1/public/uploads` with `SKILLTOTAL_API_KEY`. Outside a
git checkout nothing says which files to leave out, but a `.env` is never sent. It says how many of
your scans that can use, starts at once, then waits up to `--wait`
seconds (default 300) for the verdicts. The reports are private to you. Past your plan's scans, the rest
stay not checked. Exit codes are `check`'s; 2 also means `--scan` without a key.

In a git project it reads the files git tracks, and the untracked ones git doesn't ignore. In any other
folder it reads every file but `.git` and `node_modules`, and for each repository in it leaves out what that
one ignores (its `.gitignore`, its `.git/info/exclude`, your global gitignore). A file you committed is read
whatever those say, with one exception: when git can't read a repository's index, its ignore files alone
decide, and the CLI says so. Without `git` on PATH it can't know what a repository ignores: it reads every
file and says so.

A `.env` file (any name that starts with `.env`) is sent only when it is in the last commit and unchanged. Any
other one, in a folder with no git, untracked, staged or edited since, is read here and never sent. The answer
lists them (`envLeftOut` counts them with `--json`). An add-on that holds one, or is seen to use one, isn't a
plain Safe: its verdict has a `*` and its decision is `unknown`, unless SkillTotal has a report of exactly those
files. SkillTotal's own checks still read them on this computer.

Files left out by their name everywhere (`.DS_Store`, `Thumbs.db`, `.git/`), and a `node_modules` that git doesn't
track, are in no hash. An add-on seen to use one, or with a `.DS_Store` that isn't Finder's, gets the same `*`
(`litter` counts them with `--json`). What an add-on uses is read from its commands and code: one that builds a
name from pieces can use a file unseen.

**What goes with an add-on from outside its own files.** A command, a hook, a sub-agent or an MCP server can name a
script that isn't its own. Such a script goes with it only when all of this holds: it is a script; it is as your last
commit has it, in the add-on's own git repository, or, where there is no git, it is in the same plugin's folder; its name
and folder aren't ones that settings, keys, sign-ins or histories go by; and nothing in it looks like a secret. The CLI
prints each one that goes. When one may not go, the add-on isn't sent at all: it stays not checked, and the CLI says
which file and why (`kept` with `--json`). An add-on isn't sent either when its own folder is your home folder or an
agent's settings folder (`.claude`, `.codex`, `.cursor`, ..., where a variable such as `CLAUDE_CONFIG_DIR` points, or a
folder in one that isn't for skills, plugins, agents or commands), or
holds an agent's sign-in, its chats, other git repositories or, without git, several projects. Without git nothing tells a folder of projects from one add-on, so the
CLI says how many files it sends, and from which folders, before it does.

It never reads a file outside the folder: not a link, nor a file behind one, whatever the repository lists. Those
are counted (`notRead` with `--json`). When a file or folder can't be read, there is no answer (exit 2): it would
be about the rest alone.

The answer covers the files that were read. When git ignores others there, the answer ends with how many
(`leftOut` with `--json`; ignored `node_modules` aren't counted, and counting stops at 20,000): look at them yourself
in an add-on you don't trust, since its own ignore files can name a file it runs. When some can't be counted,
the answer says so (`leftOutPartial`). What git couldn't be asked is in `gitNote`.

The CLI runs nothing from the folder it checks. A repository's own git config can name programs
(`core.fsmonitor`, hooks, a fetch's ssh command): the CLI turns them off, and never uses a `git` from
the folder or from the git repository around it. `npx` itself is another matter: started inside a folder, it runs that folder's own copy of a package if
there is one. So check a folder you don't trust from outside it: `npx @air-security/skilltotal check ./that-folder`
from its parent, not `check .` from inside.

## `skilltotal init`: SkillTotal in every agent on this machine

```sh
npx @air-security/skilltotal init                     # every agent it finds
npx @air-security/skilltotal init --client cursor     # just one (repeat --client for more)
npx @air-security/skilltotal init --dry-run           # what it would do; changes nothing
```

It looks for Claude Code, Cursor, VS Code, Codex, Gemini CLI and Windsurf, says what it found, then sets
each one up: the SkillTotal plugin in Claude Code (`claude plugin install`), and SkillTotal's MCP server
(`https://api.skilltotal.com/mcp`) in the others, with the client's own command (`code --add-mcp`,
`codex mcp add`, `gemini mcp add`) or by adding one entry to its config file, after copying the old file
to `<file>.skilltotal-backup`. It ends with one check to show it works:

```
Found Claude Code and Cursor.
Installing the SkillTotal plugin in Claude Code… done.
Adding the SkillTotal MCP server to Cursor… done.
✓ SkillTotal works: pdf is Safe (allow).
```

It never asks for a key and never writes one. Running it again changes nothing. `--json` prints what it
did for an agent; `--pair <code>` carries the pairing code skilltotal.com showed you on that closing check.
It exits 2 only when nothing could be set up.

## `skilltotal mcp`: the MCP server over stdio

For an MCP client that can't reach a remote server, add this as a local (stdio) server:

```json
{ "mcpServers": { "skilltotal": { "command": "npx", "args": ["-y", "@air-security/skilltotal", "mcp"] } } }
```

It lists the same tools as `https://api.skilltotal.com/mcp`, with the same descriptions, and each call is
answered by that server. With `SKILLTOTAL_API_KEY` in its environment, calls count as your plan's and the
scan tools are listed too, among them `scan_local` and `start_upload` for add-ons on this computer.

The rest of this page is `skilltotal scan`.

## `skilltotal scan`: your organization's policy in any CI

`skilltotal scan` checks the agent add-ons in a checkout (skills, MCP servers, plugins, hooks, rules)
against your organization's SkillTotal policy, from any CI that can run a command: GitLab, Jenkins,
CircleCI, Buildkite, a laptop. On GitHub, use the App and the Action instead: they need no key and check
every pull request on their own.

```sh
export SKILLTOTAL_API_KEY=st_live_...   # an organization service key
npx --yes @air-security/skilltotal scan            # the current folder
npx --yes @air-security/skilltotal scan path/to/repo --sarif skilltotal.sarif
```

`scan` is in preview and sits behind the `ci-watch` flag (R33). Ask AIR to turn it on for your
organization.

- [GitLab CI](docs/gitlab.md)
- [Jenkins](docs/jenkins.md)

### What it does

1. Reads the folder: the files `git ls-files` lists when it is a git checkout (tracked, and untracked
   that git doesn't ignore), else every file except `.git`, `node_modules` and what a clone in the folder
   ignores. Links are never read.
2. Finds the add-ons in it with the same discovery the SkillTotal App uses, and works out each
   version's **identity** (a SHA-256 over the add-on's own files, with every MCP server's `env` and
   `headers` removed first). The same files give the same identity wherever they live.
3. Sends the identities, and nothing else, to `POST /v1/ci/scan-local` with your key. SkillTotal looks
   each one up among the public reports and your organization's own, and evaluates them with your
   policy: the org's floor on SkillTotal, plus the folder's `.skilltotal.yml` (it can only tighten).
4. Prints a table, and exits with the result.

A new organization's policy starts in **warn** mode: an add-on the policy would block shows as
`WOULD BLOCK` and the run passes. Put `mode: block` in the repo's `.skilltotal.yml` (or ask an org admin
to change the org's starting mode) and the same add-on fails the job.

#### What leaves the machine

- **Always: identities, add-on types, paths and names.**
- **An add-on SkillTotal has no report for**: when your policy says `unknown: scan`, the answer asks for
  that add-on's files, and the CLI sends them: that add-on's own files, and the scripts it uses from
  outside them ("What goes with an add-on" above), with MCP `env` and `headers` already removed, up to 16 MB. SkillTotal scans them on your organization's plan (one new
  scan each) and the CLI waits for the verdict (`--wait`, five minutes by default). The scan is private
  to your organization. `--no-upload` sends no add-on's files: the add-on stays `UNKNOWN` and warns.
- **Files for the repository checks go in every git checkout, with `--no-upload` too**: workflows,
  `package.json` and build files, editor tasks, agents' project settings (such as `.claude/settings.json`),
  and scripts that one of them runs. Only files as your last commit has them. A script with a private
  name, or with something in it that looks like a secret, doesn't go: the check that wanted it then reads
  Not checked. The files a check reads for their kind go whatever is in them, so a key that you committed in
  `.claude/settings.json` or a workflow goes too.
- **On GitHub Actions no add-on's files leave unless you pass `--upload`**: there the App reads the repo and
  scans what it has no report for. The files for the repository checks go there too.
- The CLI talks to the SkillTotal API (`--api-url`, `https://api.skilltotal.com` by default) and
  nowhere else. Allow that one host in a network-restricted runner. The key is never printed.

#### What it counts

Each run counts **one CI check** of your organization's plan (a Free org has 1,000 a month), however
many add-ons it reads and however long it waits for scans (at most 30 minutes). The server times a run
from its first call: a run key reused after about 35 minutes is a new run and counts again. A run in a folder with no add-on makes no call
and counts nothing. Past the limit the run ends **neutral**, saying so: never a pass.

### Options

| Option | |
|---|---|
| `skilltotal scan [path]` | The folder to read (default: the current folder). |
| `--api-key <key>` | An organization service key. Prefer `SKILLTOTAL_API_KEY`: a flag shows in process lists. |
| `--api-url <url>` | The SkillTotal API (or `SKILLTOTAL_API_URL`). Must be https; plain http only for localhost. |
| `--json` | Print the answer as JSON instead of the table. |
| `--sarif <file>` | Also write SARIF 2.1.0: one result per add-on that needs a look, with a stable fingerprint. Not written when the run judged nothing (paused, plan limit, scanner down). |
| `--markdown <file>` | Also write the summary as Markdown (the one the Action puts in the job summary). |
| `--no-upload` / `--upload` | Never send an add-on's files / send them even on GitHub Actions. |
| `--wait <seconds>` | How long to wait for scans of new add-ons (default 300, at most 1800). |
| `--fail-on-neutral` | Exit 3 when SkillTotal couldn't gate: checks paused, plan limit, scanner down. |
| `--name <name>` | What scans are labelled with (default: the folder's name). |

### Exit codes

| Code | Meaning |
|---|---|
| 0 | Passed. A warning, `WOULD BLOCK` in warn mode and a neutral run (SkillTotal couldn't gate) are all 0, unless `--fail-on-neutral`. A run neutral only because of `CHECKED` add-ons is 0 even with `--fail-on-neutral`: Checked is never a pass and never a fail. |
| 1 | The policy blocks an add-on. |
| 2 | The CLI is misconfigured: no key, a bad option, a path that isn't a folder, a folder SkillTotal can't read, an `--api-url` that isn't https. |
| 3 | SkillTotal's API couldn't be used: a key it refuses, the CLI not enabled for your organization (404), unreachable, an answer the CLI can't read. And a neutral run with `--fail-on-neutral`. |

### Keys

An organization admin makes a service key on SkillTotal (`POST /v1/orgs/<slug>/keys` while signed in; a Keys page on the organization is still to come). It has one scope,
`ci:run`, belongs to the organization (never to a person), and works only for CI. Store it as a masked
CI variable, never in a repo. The plan limits how many keys an organization has.

### Limits and what it doesn't do (yet)

- Exceptions belong to a protected GitHub repo, so they don't apply to a CLI run. To accept the risk of a
  version, an org admin approves an exception there, or you change the policy.
- A run isn't kept in the organization's Activity: the result is the exit code and the files you ask for.
- A folder larger than 50 MB or 20,000 files is refused (exit 2): scan the folder that holds the add-ons,
  e.g. `skilltotal scan .claude`.

## Where it's published from

Each version is built in SkillTotal's repository and published to npm from the public
[AirSecurity/skilltotal-cli](https://github.com/AirSecurity/skilltotal-cli), so npm's provenance on
it names that commit and run. A new version ships by itself with each SkillTotal release that changes
the CLI, as the next patch; a release that doesn't change it ships nothing. To report a problem or a
wrong verdict, use [skilltotal.com/contact](https://skilltotal.com/contact).

## License

Apache-2.0. Copyright 2026 AIR Security, Inc. See LICENSE and NOTICE.
