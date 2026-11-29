---
title: "Architecture & data flow"
date: 2026-11-11
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### Diagram

![Kiến trúc NoteCollab](/images/2-Proposal/notecollab-architecture.png)

### Services and why

| Service                  | Role                                       | Why                                        |
| ------------------------ | ------------------------------------------ | ------------------------------------------ |
| AWS WAF                  | Block bots/scans, per-IP rate limit        | Managed rules, attaches to CloudFront      |
| CloudFront               | CDN, HTTPS, routes 3 paths                 | Free TLS, edge cache, OAC, WAF             |
| Amazon S3                | Static frontend and images                 | Cheap, durable, private + OAC              |
| Amazon Cognito           | Sign-in, issues JWTs                       | No custom auth, Hosted UI                  |
| API Gateway (HTTP API)   | API entry, JWT authorizer, throttling      | Cheaper than REST API, built-in authorizer |
| AWS Lambda               | Business logic (one router)                | Scale to zero                              |
| Amazon DynamoDB          | Notes, members, groups, versions, presence | On-demand, one table, TTL                  |
| CloudWatch               | Logs, metrics, alarms, dashboard           | Built-in, no agent                         |
| AWS Budgets              | Cost alerts                                | Budget guardrail                           |
| AWS SAM + CloudFormation | Infrastructure as code                     | Backend and edge are reproducible          |

### Data flow

**1. Static page**

`/` → CloudFront (after WAF) → S3 `index.html` via OAC. The `viewer-request`
function appends `index.html` to directory-style paths and strips the `/api` and
`/img` prefixes.

**2. Sign-in**

Click sign in → Cognito Hosted UI → back to `/auth/callback` with `code` →
exchange for `id_token` using PKCE (no client secret).

**3. API calls**

The browser calls `https://<cloudfront>/api/...` with `Authorization: Bearer`.
CloudFront adds `X-Origin-Verify` and forwards to API Gateway, which validates the
JWT (missing/invalid → 401, never reaches Lambda). Lambda checks the note
permission, then reads/writes DynamoDB.

**4. Images**

`POST /notes/{id}/images` → presigned PUT (5 minutes) → the browser uploads
directly to S3. Viewing goes through `GET /img/<noteId>/<file>`; without a signed
cookie CloudFront returns 403.

**5. Operations**

Lambda writes logs/metrics; five alarms cover errors, latency and throttles; WAF
emits per-rule metrics.

### Data model (single table)

| Item                        | PK             | SK                           |
| --------------------------- | -------------- | ---------------------------- |
| Note (with HTML)            | `NOTE#<id>`    | `META`                       |
| Direct member               | `NOTE#<id>`    | `MEMBER#<email>`             |
| "Shared with me" index      | `USER#<email>` | `SHARE#<id>`                 |
| Version                     | `NOTE#<id>`    | `VER#<6 digits>`             |
| Presence (TTL 45s)          | `NOTE#<id>`    | `PRESENCE#<email>`           |
| Group / member / group note | `GROUP#<gid>`  | `META` / `MEMBER#` / `NOTE#` |
| "My groups" index           | `USER#<email>` | `GROUP#<gid>`                |

GSI1 (`OWNER#<sub>` + `updatedAt#<id>`) lists a user's notes without a scan.

### Security mechanisms

- S3 blocks public access; only CloudFront reads via OAC with `AWS:SourceArn`.
- JWT validated at the edge; `ownerId` comes from `sub`, never from the client.
- Note permissions: owner → direct member → group (highest role wins).
- Images: signed cookie (key group), 2 MB cap, content-type allowlist.
- WAF: three managed rule groups + rate limit; `SizeRestrictions_BODY` overridden
  to Count so large note saves are not blocked.
- Direct `execute-api` calls are rejected by the `X-Origin-Verify` header.
- Limits: title 200 chars, content 100 KB, gateway 10 req/s (burst 20).
