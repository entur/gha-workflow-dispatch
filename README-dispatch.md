# gha-workflow-dispatch

> **Work in progress.** Inputs, names and the dispatcher URL may still change.

Reusable workflow that triggers a workflow in another Entur repository through the
OSS dispatcher (a Cloud Run service). The caller authenticates with its GitHub OIDC
token. The dispatcher sends the event, so the caller needs no PAT or GitHub App.

## Inputs

<!-- AUTO-DOC-INPUT:START - Do not remove or modify this section -->

|                                        INPUT                                        |  TYPE  | REQUIRED | DEFAULT |                      DESCRIPTION                      |
|-------------------------------------------------------------------------------------|--------|----------|---------|-------------------------------------------------------|
|                <a name="input_payload"></a>[payload](#input_payload)                | string |  false   |         |               The JSON payload to send                |
| <a name="input_target_repository"></a>[target_repository](#input_target_repository) | string |   true   |         | The target repository to trigger <br>the workflow in  |
|       <a name="input_workflow_type"></a>[workflow_type](#input_workflow_type)       | string |   true   |         |             The workflow type to trigger              |

<!-- AUTO-DOC-INPUT:END -->

## Outputs

<!-- AUTO-DOC-OUTPUT:START - Do not remove or modify this section -->

|                                       OUTPUT                                       |                  VALUE                   |           DESCRIPTION           |
|------------------------------------------------------------------------------------|------------------------------------------|---------------------------------|
| <a name="output_TRIGGER_RESPONSE"></a>[TRIGGER_RESPONSE](#output_TRIGGER_RESPONSE) | `"${{ jobs.trigger.outputs.response }}"` | Response from dispatch workflow |

<!-- AUTO-DOC-OUTPUT:END -->

## How a request travels from input to target repository

### 1. The caller sets the inputs

```yaml
jobs:
  trigger:
    uses: entur/gha-workflow-dispatch/.github/workflows/dispatch.yml@v1
    permissions:
      id-token: write
    with:
      workflow_type: deploy
      target_repository: entur/example-target
      payload: '{"version": "1.2.3"}' # optional, must be a JSON object
```

### 2. `dispatch.yml` builds and sends the request

1. Fetches an OIDC token from GitHub for the dispatcher's audience. The audience and the
   dispatcher URL come from the variables `WORKFLOW_DISPATCH_AUDIENCE` and
   `WORKFLOW_DISPATCH_URL`. A reusable workflow reads `vars` from the **calling**
   repository, so these must be set as organization variables that the caller can see.
2. Builds the request body. `payload` goes under the key `custom_payload`, and the key
   is left out when no payload is given:

   ```json
   {
     "workflow_type": "deploy",
     "target_repository": "entur/example-target",
     "custom_payload": { "version": "1.2.3" }
   }
   ```

3. POSTs the body to the dispatcher with the token as `Authorization: Bearer`.

### 3. The dispatcher checks the request

| Step | What it checks | Fails with |
|------|----------------|------------|
| Authenticate | The OIDC token is valid. The caller's repository, workflow, event and ref are read from the token. | `401 unauthorized` |
| Parse | The body has only the known keys (`workflow_type`, `target_repository`, `artifact_name`, `custom_payload`), the repository is `entur/<repo>`, and `custom_payload` is a JSON object. | `400 invalid_request` |
| Authorize | The target repository's `.github/dispatch_allowlist.yaml` on its default branch lets this caller trigger this `workflow_type`. | `403 allowlist_not_found`, `403 allowlist_malformed`, `403 forbidden` |
| Dispatch | GitHub accepts the `repository_dispatch` event. | `502 dispatch_failed` |

The response includes a `correlation_id` that matches the dispatcher's log entry,
where the reason for a denial is logged.

### 4. The target repository receives a `repository_dispatch` event

The event type is the `workflow_type`. The dispatcher builds the `client_payload`.
It sets `ref`, `repository` and `run_id` from the caller's token, so callers cannot
fake them, and passes the caller's payload through unchanged:

```json
{
  "ref": "refs/heads/main",
  "repository": "entur/example-source",
  "run_id": "123456789",
  "custom_payload": { "version": "1.2.3" }
}
```

`repository` is the **calling** repository, not the target.

### 5. The target workflow runs

```yaml
on:
  repository_dispatch:
    types: [deploy]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      # Pass client_payload values through env, never straight into run, to avoid script injection
      - env:
          VERSION: ${{ github.event.client_payload.custom_payload.version }}
          SOURCE: ${{ github.event.client_payload.repository }}
        run: echo "Deploying ${VERSION} from ${SOURCE}"
```

## Allowing a caller in the target repository

Add `.github/dispatch_allowlist.yaml` to the target repository's **default branch**:

```yaml
version: 1
workflow_type:
  deploy:
    sources:
      - repository: entur/example-source
        workflow: .github/workflows/ci.yml # optional: the caller's own workflow, not dispatch.yml
        events: [push]
        refs: [refs/heads/main]            # optional, but recommended
```

For example of a triggered repository with the allowlist, check out the test repository https://github.com/entur/gha-workflow-dispatch-test
