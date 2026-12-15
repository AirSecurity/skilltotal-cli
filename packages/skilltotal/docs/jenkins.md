# SkillTotal in Jenkins

Check the agent add-ons in a repository on every build, with an organization service key.

1. On SkillTotal, an org admin makes a **service key** (`POST /v1/orgs/<slug>/keys` while signed in; a Keys page on the organization is still to come). Copy it once.
2. In Jenkins, add it as a **Secret text** credential with the id `skilltotal-key`.
3. Add a stage to the `Jenkinsfile`. The agent needs Node 20 or newer (the NodeJS plugin's tool, or a
   container with Node):

```groovy
pipeline {
  agent { docker { image 'node:22' } }
  stages {
    stage('SkillTotal') {
      steps {
        withCredentials([string(credentialsId: 'skilltotal-key', variable: 'SKILLTOTAL_API_KEY')]) {
          script {
            // 0 passed, 1 the policy blocks an add-on, 2 misconfigured, 3 SkillTotal's API couldn't be used.
            def code = sh(
              returnStatus: true,
              script: 'npx --yes @air-security/skilltotal scan --sarif skilltotal.sarif --markdown skilltotal.md'
            )
            if (code == 1) { error('SkillTotal: the policy blocks an agent add-on in this build') }
            if (code == 2) { error('SkillTotal: the CLI is misconfigured (see the log)') }
            if (code == 3) { unstable('SkillTotal could not check this build (see the log)') }
          }
        }
      }
      post {
        always { archiveArtifacts artifacts: 'skilltotal.sarif, skilltotal.md', allowEmptyArchive: true }
      }
    }
  }
}
```

`withCredentials` masks the key in the log, and the CLI never prints it. `unstable` marks the build
yellow rather than red when SkillTotal's API is down; use `error` there to make an outage fail builds.

A new organization starts in warn mode, where the stage passes and the table says `WOULD BLOCK`. To
block from now on, add `.skilltotal.yml` to the repository:

```yaml
version: 1
mode: block
```

## What is sent

One call to `api.skilltotal.com` over https: each add-on's type, path, name and version identity, and
`.skilltotal.yml`. When your policy lets SkillTotal scan an add-on it has no report for, a second call
carries that add-on's own files, without MCP `env` or `headers`. `--no-upload` never sends a file.

## Reading the result

The console shows the table (`BLOCK`, `WOULD BLOCK`, `UNKNOWN`, `WARN`, `PASS`, `NOT SCANNED`, `CHECKED`).
`skilltotal.md` is the same summary as Markdown, and `skilltotal.sarif` is SARIF 2.1.0 with a stable
fingerprint per add-on version, for any tool that reads it. Every run counts one CI check of your
organization's plan. See the [CLI README](../README.md) for all options and exit codes.
