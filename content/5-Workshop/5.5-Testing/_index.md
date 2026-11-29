---
title: "Testing & validation"
date: 2026-11-11
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

# Testing & validation

### Functional test matrix

| Case | How | Expected |
|---|---|---|
| Create/update/delete a note | UI or `POST/PUT/DELETE` | 201 / 200 / 204 |
| Autosave | Type, then pause 0.8s | "Saved" state, version increments |
| Conflict | Two tabs edit, older tab saves last | **409** + latest copy |
| Data isolation | Sign in as two users | Neither sees the other's notes |
| Viewer | Invite a viewer, try to edit | **403 READ_ONLY** |
| Group share | Add a member to a group | The new member sees the note |
| Images | Request presigned URL with size <= 2 MB, then > 2 MB | 200, then **413** |
| Image without cookie | Open `/img/...` directly | **403** |
| Versions | Edit three times, open History | 3 versions, restore creates a new one |
| Rate limit | Send 60 concurrent requests | Some return **503** |

> For images, the `POST /notes/{id}/images` endpoint rejects a declared size
> above 2 MB with **413**. A presigned PUT itself does not enforce size, so if you
> upload a larger file anyway, the later GET/HEAD path returns **413**.

### Automated tests

From the repository root:

```bash
node backend/scripts/smoke-test.mjs
```

The suite signs in with real Cognito users, runs against the real API and cleans
up afterwards: notes, versions, presence, groups, images, permissions, delete.
Target: all PASS. It uses `PASSWORD = "TestPass123"`; create the test users with
the same password.

### Logs

- Log group: `/aws/lambda/<function-name>`; retention **7 days**.
- Git Bash converts `/aws/...` into a Windows path; set this first:

```bash
export MSYS_NO_PATHCONV=1
```

- Read recent errors:

```bash
aws logs filter-log-events --region ap-southeast-1 \
  --log-group-name /aws/lambda/<function-name> \
  --filter-pattern "ERROR" --max-items 20
```

- Logs carry a `requestId` that matches the `x-amzn-RequestId` response header for
  tracing.

### Metrics and alarms

| Alarm | Metric | Meaning |
|---|---|---|
| `Lambda errors` | `AWS/Lambda Errors` | The function threw |
| `Unhandled errors` | log metric filter | Uncaught errors |
| `API 5xx` | `AWS/ApiGateway 5xx` | Server errors (HTTP API metric name) |
| `Lambda latency p95` | `Duration p95` | Unusually slow |
| `DynamoDB throttles` | `ThrottledRequests` | Table throttled |

The `notecollab-dev` dashboard combines requests/4xx/5xx, invocations, duration
and throttles.

### Trigger an alarm

Use the steps in `docs/monitoring-runbook.md`. The short version:

1. Set `FORCE_ERROR=1` on the Lambda environment (console or CLI). If you use the
   CLI, include **all** existing variables, not only `FORCE_ERROR`.
2. Call `/hello` a few times -> the function throws -> the alarm goes `ALARM`.
3. Check the SNS email.
4. Restore the full environment (remove `FORCE_ERROR`) -> the alarm returns to
   `OK`.

> `sam deploy` does **not** set `FORCE_ERROR` by itself; the template does not
> declare that variable. Use the runbook command.

### WAF

- Inspect `BlockedRequests` per rule in CloudWatch.
- Send a payload that matches a managed rule (for example a `<script>` string in
  a query parameter) and check `BlockedRequests` / sampled requests. A random
  "XSS-looking" string is not guaranteed to match.
- Save a note larger than 8 KB -> it must succeed (`SizeRestrictions_BODY` is
  overridden to Count).

### Performance

- Target p95 below 300 ms with small payloads.
- Note the Lambda cold start on the first call after deployment.
