# SkillTotal in GitLab CI

Check the agent add-ons in a project on every merge request, with an organization service key.

1. On SkillTotal, an org admin makes a **service key** (`POST /v1/orgs/<slug>/keys` while signed in; a Keys page on the organization is still to come). Copy it once.
2. In the GitLab project: **Settings > CI/CD > Variables**, add `SKILLTOTAL_API_KEY` with that key,
   **masked** (and **protected** if you only run on protected branches). Never put it in `.gitlab-ci.yml`.
3. Add a job:

```yaml
skilltotal:
  stage: test
  image: node:22-alpine
  before_script:
    - apk add --no-cache git        # lets the CLI read the files git tracks; without it, it walks the folder
  script:
    - npx --yes @air-security/skilltotal scan --sarif skilltotal.sarif --markdown skilltotal.md
  artifacts:
    when: always
    paths:
      - skilltotal.sarif
      - skilltotal.md
    expire_in: 30 days
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  # Exit 3 means SkillTotal's API couldn't be used (an outage, a plan limit with --fail-on-neutral):
  # don't block merges on it. Exit 1 (the policy blocks an add-on) and 2 (misconfigured) fail the job.
  allow_failure:
    exit_codes: 3
```

The job fails (exit 1) when your policy blocks an add-on the project holds. A new organization starts in
warn mode, where the job passes and the table says `WOULD BLOCK`: add `.skilltotal.yml` to the project to
block from now on.

```yaml
# .skilltotal.yml
version: 1
mode: block
```

## Behind a proxy or an allowlist

The CLI calls one host, `api.skilltotal.com`, over https. It sends add-on identities, and (when your
policy lets SkillTotal scan an add-on it has no report for) that add-on's own files, without MCP `env`
or `headers`. `--no-upload` never sends a file.

## Reading the result

- The job log shows the table: `BLOCK`, `WOULD BLOCK`, `UNKNOWN` (no report yet), `WARN`, `PASS`, `NOT SCANNED`, `CHECKED` (SkillTotal's own checks found no risk, but no scan read it: neutral, never a pass).
- `skilltotal.md` is the same summary as Markdown. Post it on the merge request with GitLab's API, or
  keep it as the job's artifact.
- `skilltotal.sarif` is SARIF 2.1.0 with a stable fingerprint per add-on version. GitLab doesn't read it
  as a report; keep it as an artifact, or upload it to a tool that does.

Every run counts one CI check of your organization's plan. See the [CLI README](../README.md) for all
options, exit codes and what is sent.
