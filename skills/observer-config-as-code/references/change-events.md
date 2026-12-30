# Change events (deploy markers)

`createChangeEvent` records that something changed. Incident impact
(`getIncidentImpact`) and the signed evidence export list the changes recorded
around an incident's window. They are matched by timing only and never shown
as a cause.

Scope: `write:change_events`. A client that signed in with OAuth has it unless
the user switched it off; a key from the device flow does not have it. For CI
the user creates a key with it under Developers > API keys.

## Fields

| Field | Notes |
|---|---|
| `kind` | `deploy` (default), `commit`, `release`, `k8s_event`, `other`. An unknown value is recorded as `deploy` |
| `source` | Where it came from, for example `ci`; defaults to `generic`, cut to 64 characters |
| `ref` | Commit SHA, tag or version |
| `title` | Short description |
| `url` | Link to the run or release; a URL that is not http or https is dropped |
| `service` | Service name to scope the change to |
| `service_id` | Service id (a UUID, else 422 `invalid_change_event`); wins over `service`. An unknown id or name is ignored |
| `occurred_at` | ISO 8601 time; defaults to now |
| `dedupe_key` | Idempotency key: a retry with the same key is recorded once and returns `deduped: true` |

## From an agent

Confirm the service with `listServices`, then call `createChangeEvent`, for
example `{ "kind": "deploy", "source": "manual", "ref": "v2.4.1",
"service": "Checkout", "title": "Checkout v2.4.1" }`.

## From CI

```yaml
- name: Record deploy in Observer
  if: success()
  run: |
    curl -fsS -X POST https://use.observer/api/v1/change-events \
      -H "Authorization: Bearer YOUR_API_KEY" \
      -H "Content-Type: application/json" \
      -d "{\"kind\":\"deploy\",\"source\":\"github-actions\",\"ref\":\"$GITHUB_SHA\",\"service\":\"Checkout\",\"url\":\"$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID\",\"dedupe_key\":\"$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT\"}"
```

`YOUR_API_KEY` stands for the key: never put the key itself in the workflow
file. Store it as a secret in the CI system (in GitHub Actions, a repository
or environment secret) and reference that secret here. Use a key that holds
only `write:change_events` for this step.
