# Review: `.github/workflows/dispatcher.yaml`


## Bug

### 1. The `TRIGGER_RESPONSE` output is always empty

`dispatcher.yaml:21` and `:35`. The output points to `steps.trigger.outputs.response`, but nothing in the step writes to `$GITHUB_OUTPUT`. The response from the Cloud Run `curl` only goes to the log.

To fix it, save the response and write it out with a heredoc delimiter, since the response may be more than one line:

```bash
response="$(curl -sS --fail-with-body ...)"
{ echo "response<<EOF"; echo "$response"; echo "EOF"; } >> "$GITHUB_OUTPUT"
```

## What the style guide flags

### 2. Environment variable names don't use the prefix

The guide says every env var a reusable workflow creates must be named `GHA_$COLLECTION_$WORKFLOWNAME_$VARIABLE`. Right now they're called `WORKFLOW_TYPE`, `TARGET_REPOSITORY`, `PAYLOAD`, `AUDIENCE` and `CLOUD_RUN_URL`. With the workflow renamed as in point 4, they would become `GHA_OSS_TRIGGER_DISPATCH_WORKFLOW_TYPE` and so on.

### 3. Inputs should be mapped in job-level `env:` and read through `env.*`

The guide's example sets `env:` on the job, so later steps and any `set-$input` steps for dynamic defaults can use the values. This workflow maps the inputs in the step's `env:` instead.


### 5. Step keys are in the wrong order

The guide's order is `if → name → id → (env) → shell → run`. This step has `id → name → shell → env → run`.

### 6. Most of the required files are missing

The only file in git is the workflow. The guide also requires:

- [ ] `.github/README.md`, starting with `# gha-oss-trigger`, then CI and license badges, then `## Golden Path` as the first header
- [ ] `.github/workflows/ci.yml`, which tests the golden path and runs `entur/gha-meta/.github/workflows/auto-doc.yml`
- [ ] `.github/workflows/cd.yml`, which calls `entur/gha-meta/.github/workflows/release.yml`
- [ ] `.github/CODEOWNERS`
- [ ] `.github/CONTRIBUTING.md`
- [ ] `.github/dependabot.yml`
- [ ] `fixture/` for test data
- [ ] `LICENSE` (EUPL 1.2)

Repo settings to change:

- [ ] Allow access from repositories in the `entur` organization (`Settings → Actions`)
- [ ] Give Dependabot read access to the repo

## Security: already done right

- `${{ inputs.* }}` values go through intermediate env vars and are always double-quoted.
- `permissions:` is set on the job, not the whole workflow.
- `id-token: write` is used carefully: the token is limited to the `entur-oss-dispatcher` audience and masked.

## Smaller things

- **Inconsistent indentation:** `outputs:` contents are indented 8 spaces, `jobs:` 4, and the steps 2. It's valid YAML, but `yamllint` will complain.
- **Hardcoded URL:** the Cloud Run URL, which includes the project number, is written into the file. Moving it to `vars.*` or an input would make it easier to change. The guide prefers `vars.VARIABLE` for values like this.
- **Missing token not caught:** if the token response has no `.value`, `jq -r` returns the string `null` and the request goes out with `Bearer null`. Using `jq -er` would make the step fail instead.
- **Mixed quotes:** descriptions use both `'...'` and `"..."`.
