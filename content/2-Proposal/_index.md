---
title: "Proposal"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# NoteCollab
## A Serverless Collaborative Note-Taking Application on AWS

### 1. Problem Overview & Solution

NoteCollab is a web note-taking application for small teams (5–50 people), built
entirely on AWS serverless services. Users sign in with their own account, create
rich-text notes, share them with teammates as *viewer* or *editor*, attach images,
browse version history, and share notes through groups.

**The problem.** Small teams need one shared place for notes, but three things are
usually done badly: (1) when two people edit at the same time, the last save
silently overwrites the other; (2) documents are shared as a whole, so per-note
permissions are coarse and hard to revoke; (3) data lives in a third-party SaaS,
so the organisation does not control its lifecycle.

**The solution.** A working prototype that addresses those three points on the
server side:

- **No silent overwrite**: every note carries a `version`; clients send
  `expectedVersion` and DynamoDB enforces it with `ConditionExpression`. A
  mismatch returns **409 Conflict** with the latest copy so the user can decide.
- **Per-note permissions**: `viewer`/`editor` per person, plus group roles.
  Authorisation is checked **inside Lambda** on every write, not just hidden in
  the UI.
- **Data stays in the organisation's account**: everything lives in the DynamoDB
  table and S3 buckets of the deploying AWS account. Infrastructure is code:
  the backend in SAM and the edge layer (CloudFront, WAF, function, OAC, key
  group) in a CloudFormation stack, so it can be rebuilt with two commands.

The current build also includes: 30-version history with restore, image
attachments (max 2 MB), shared groups, and presence via 10-second polling (who has
the note open — not realtime).

### 2. Goals & Scope

#### Goals

| Area | Goal |
|---|---|
| Functional | Note CRUD; autosave; conflict detection; viewer/editor sharing; groups; images; version history |
| Technical | Pure serverless (nothing runs 24/7); infrastructure as code; every write authorised server-side |
| Operations | CloudWatch monitoring (5 alarms); 7-day log retention; budget and WAF in place |
| Learning | Full lifecycle: design → build → test → operate → cost control |

#### In scope

- Web app for desktop/mobile browsers; a single region, `ap-southeast-1`.
- Cognito sign-in (Hosted UI, authorisation code + PKCE).
- Sharing by email and by group; two roles, viewer and editor.
- Image attachments stored in a private S3 bucket and served through CloudFront.

#### Out of scope (considered, deliberately excluded)

- Realtime collaboration over WebSocket/CRDT — presence is polling; autosave plus
  409 is enough to keep data safe.
- Native mobile apps, email/push notifications.
- Multi-tenancy, enterprise SSO, department-level permissions.
- Offline editing and two-way sync.

#### Success criteria

| Metric | Target |
|---|---|
| API latency (p95) | < 300 ms |
| Error rate (5xx) | < 1% |
| Monthly infrastructure cost | < 15 USD (including ~9 USD WAF) |
| Cross-user data leaks | 0 |
| Time to rebuild the whole stack from template | < 15 minutes |

### 3. Problems to Solve

#### 3.1 Two people editing the same note

The easy option is "last write wins", which silently loses data. NoteCollab uses
**optimistic concurrency**: each save carries `expectedVersion`, and DynamoDB
rejects the write if the version changed. The client receives 409, shows the
latest copy, and the user chooses which version to keep.

#### 3.2 Sharing and revoking access

Sharing a whole document cannot be revoked per section. NoteCollab attaches
permissions to **each note** (by email) and **each group**; authorisation is
enforced server-side, so calling the API directly does not bypass it. Group access
is dynamic: adding a member grants access to every note shared with the group
immediately, without touching each note.

#### 3.3 Data owned by the organisation

For teams whose policy forbids storing data in external SaaS, NoteCollab keeps
everything inside the deploying account: DynamoDB and S3 in `ap-southeast-1`, no
third-party storage. The organisation backs up, deletes and exports on its own
terms. (CloudFront caches static content and images at the edge briefly — that is
a cache, not a storage location.)

#### 3.4 Images inside notes

Embedding base64 would inflate a DynamoDB item (400 KB limit). Images go to a
private S3 bucket: the browser requests a presigned URL to upload, and views them
through CloudFront with a signed cookie. Without the cookie the request is 403.

#### Stakeholders

| Stakeholder | Concern |
|---|---|
| Team members | Fast writing, no data loss |
| Team lead | Knows who can read or edit what |
| Administrator | Simple infrastructure, alerts, no servers to patch |
| Organisation | Data stays in its own AWS account |

### 4. Solution Architecture (Preliminary)

![NoteCollab architecture](/images/2-Proposal/notecollab-architecture.png)

> Drawn in draw.io with the official AWS icon set, stored at
> `static/images/2-Proposal/notecollab-architecture.png`.

#### AWS services

| Service | Role | Why |
|---|---|---|
| **CloudFront** | CDN + HTTPS; three behaviours: static, `/api/*`, `/img/*` | Edge cache, free TLS, OAC, WAF attachment |
| **AWS WAF** | Block bots, scans, brute force at the edge | Managed rule groups + per-IP rate limit |
| **Amazon S3** | Static frontend (`out/`) and image attachments | Cheap, durable, private bucket + OAC |
| **Amazon Cognito** | Sign-up/sign-in, issues JWTs | No custom auth to build |
| **API Gateway (HTTP API)** | API entry point, JWT authorizer, throttling | Cheaper than REST API, built-in authorizer |
| **AWS Lambda** | Business logic (single router) | Scale to zero |
| **Amazon DynamoDB** | Notes, members, groups, versions, presence | On-demand, single table, TTL |
| **CloudWatch** | Logs, metrics, 5 alarms | Built-in integration |
| **AWS Budgets** | Cost alerting | Budget guardrail |
| **AWS SAM + CloudFormation** | Infrastructure as code | `sam deploy` (backend) + `notecollab-edge` stack (CloudFront/WAF) |

Region: **`ap-southeast-1`** (Singapore). CloudFront is global and has no region.

#### Data model (single table)

| Item | PK | SK |
|---|---|---|
| Note (with HTML content) | `NOTE#<id>` | `META` |
| Direct member | `NOTE#<id>` | `MEMBER#<email>` |
| "Shared with me" index | `USER#<email>` | `SHARE#<id>` |
| Version | `NOTE#<id>` | `VER#<6 digits>` |
| Presence (TTL) | `NOTE#<id>` | `PRESENCE#<email>` |
| Group / member / group note | `GROUP#<gid>` | `META` / `MEMBER#` / `NOTE#` |
| "My groups" index | `USER#<email>` | `GROUP#<gid>` |

GSI1 (`OWNER#<sub>` + `updatedAt#<id>`) lists a user's notes without a scan.

#### Main flows

1. Open the site → CloudFront serves `index.html` from S3 (OAC).
2. Sign in → Cognito Hosted UI → callback with `code` → exchange for `id_token` (PKCE).
3. All note operations call `https://<cloudfront>/api/...` with a Bearer token;
   CloudFront adds the `X-Origin-Verify` header when forwarding to API Gateway.
4. API Gateway validates the JWT (missing/invalid → 401, never reaches Lambda);
   Lambda checks the caller's role on the note, then reads/writes DynamoDB.
5. Images: request a presigned URL → upload directly to S3; view via `/img/...`
   with a signed cookie.
6. Lambda writes logs/metrics; alarms cover 5xx, function errors, latency and
   throttles.

#### Security

- S3 **blocks all public access**; only CloudFront reads through OAC +
  `AWS:SourceArn`.
- JWT is validated at API Gateway; `ownerId` comes from the `sub` claim, never
  from client input.
- Note permissions are enforced in Lambda (owner → direct member → group).
- Images: private bucket, signed cookie (key group), 2 MB cap, content-type
  allowlist.
- **WAF**: three managed rule groups + 300 requests/5 min/IP rate limit;
  `SizeRestrictions_BODY` is overridden to Count so large note saves are not
  blocked.
- Direct calls to `execute-api` are rejected by the `X-Origin-Verify` header
  (a shared secret between CloudFront and the backend).
- Content limits: title ≤ 200 chars, content ≤ 100 KB; API Gateway throttles at
  10 req/s.

#### Scalability

Lambda and on-demand DynamoDB scale with traffic; CloudFront absorbs reads. The
first limits are the account's default concurrency (1,000) and logging cost —
both far away at small-team scale.

### 5. Plan & Timeline

| Week | Milestone | Deliverable |
|---|---|---|
| 1 | M0 | Safe account, CLI, `GET /hello` in the cloud |
| 2 | M1 | DynamoDB + Lambda + HTTP API, note CRUD |
| 3 | M2 | Static frontend on CloudFront calling the API |
| 4 | M3 | Cognito + JWT authorizer, user isolation |
| 5–6 | M4 | Editor, autosave, 409 handling |
| 7 | M5 | Viewer/editor sharing, server-side authorisation |
| 8 | M6a | Presence polling, version history + restore |
| 9–10 | M8 | Image attachments, shared groups |
| 11 | M7 | CloudWatch alarms, log retention, rate limit, budget |
| 12 | — | WAF, signed cookies, final report, demo |

Dependencies: M2 needs M1; M3 needs M2; M4 needs M3. M6a and M8 can be reordered.
One week of buffer is reserved; if time runs short, M6a is dropped first.

### 6. Budget & Cost Estimation

Assumptions: 50 active users, 10,000 API requests/month, 200 MB of note data,
2 GB egress through CloudFront.

| Service | Basis | Monthly cost |
|---|---|---|
| **AWS WAF** | 1 web ACL (5 USD) + 4 rules (4 USD) | **9.00 USD** |
| API Gateway | 10,000 requests | 0.01 USD |
| Lambda | 10,000 requests, 256 MB | ~0.00 USD (free tier) |
| DynamoDB | on-demand, < 1 GB | ~0.00–0.01 USD |
| S3 (frontend + images) | 0.3 GB + requests | ~0.01 USD |
| CloudFront | 2 GB egress, < 10M requests | 0.00 USD (free tier) |
| CloudWatch Logs | ~100 MB, 7-day retention | 0.00–0.05 USD |
| CloudWatch Alarms | 5 alarms | 0.00 USD (first 10 free) |
| Cognito | < 10,000 MAU | 0.00 USD |
| AWS Budgets | 1 budget | 0.00 USD |
| **Total** | | **≈ 9.05–9.15 USD** |

Notes:

- **WAF is the largest fixed cost** and accounts for almost the entire bill —
  exactly the "fixed cost dominates at small scale" effect.
- The budget is set to **15 USD** for headroom; crossing it can trigger
  budget-linked guardrails (SCPs) that affect Lambda.
- From 1 Feb 2027 WAF moves to resource-based pricing (~7.30 USD/month) plus
  requests, slightly lowering the total.

**Development cost:** infrastructure during development stays inside the free
tier (~0 USD); tooling (VS Code, draw.io, Git) 0 USD; optional custom domain
~12 USD/year.

**Cost optimisation:** request-priced services only; 7-day log retention; no NAT
Gateway, RDS or ECS; delete unused resources after each experiment.

### 7. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Overspending by enabling an expensive service (NAT, RDS) | Low | High | Budget + invoice checks; deny-list of expensive services |
| Budget guardrail blocks Lambda near the threshold | Medium | High | 15 USD budget; watch the forecast before demos |
| WAF blocks legitimate traffic (large bodies, false positives) | Medium | High | Override `SizeRestrictions_BODY` to Count; re-test note saves > 8 KB after rule changes |
| CloudFront/WAF misconfiguration returns 403 | Medium | High | Pre-demo checklist; read `X-Cache` and `x-amzn-*` headers |
| Conflicts not detected | Low | Medium | `ConditionExpression` in DynamoDB, not in app code |
| Cognito callback/PKCE misconfiguration | Medium | Medium | Declare both callback URLs with and without trailing slash |
| Cross-user data leak through a logic bug | Low | High | Two-account tests before each release; every query scoped to owner/permission |
| Schedule slip while learning new tools | Medium | Medium | Milestones have exit criteria; drop M6a first |

**Fallback:** rebuild the stack with `sam deploy` from the template; if cost looks
abnormal, delete the stack (demo data is recreatable); if time runs short,
prioritise M0–M5 (enough for a complete demo).
