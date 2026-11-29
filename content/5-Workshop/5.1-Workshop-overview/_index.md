---
title: "Workshop overview"
date: 2026-11-11
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Workshop overview

### What you will build

A working collaborative note-taking app on AWS: Cognito sign-in, rich-text notes
with autosave, conflict detection, per-note and per-group sharing, image
attachments and version history.

Everything runs on serverless services: nothing runs 24/7, cost follows usage, and
the infrastructure can be rebuilt from code.

### What you will learn

- Wiring a static SPA to a serverless backend through CloudFront (3 behaviours).
- Cognito Hosted UI + PKCE and a JWT authorizer at API Gateway.
- A single-table DynamoDB design with a GSI and TTL.
- Conflict handling with `version` + `ConditionExpression` (409).
- Per-note and per-group permissions enforced on the server.
- Images: presigned URL to upload, signed cookie to view.
- Monitoring with CloudWatch (logs, metrics, 5 alarms) and abuse control with WAF.

### Architecture in one paragraph

Users hit CloudFront (after WAF). Static pages come from a private S3 bucket via
OAC; `/api/*` goes to API Gateway, where the JWT is validated before Lambda;
data lives in DynamoDB. Images take a separate path: direct upload with a
presigned URL, viewed through `/img/*` with a signed cookie.

### Duration and approach

- About **2–3 hours** end to end, excluding CloudFront wait time.
- Follow the order: prerequisites → architecture → lab → testing → cleanup.
- Every step has a verification command; do not move on until it passes.

### Cost

With the configuration in this workshop (WAF enabled), the cost is about
**9 USD/month**, mostly WAF. Without WAF (local learning only) it is a few cents.
See the Cost section of the Proposal for details.

### Out of scope

- Realtime collaboration over WebSocket/CRDT (presence is 10-second polling).
- Native mobile apps and push notifications.
- Multi-tenancy, enterprise SSO, multi-region.
