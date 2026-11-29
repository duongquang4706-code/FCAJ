---
title: "Prerequisites"
date: 2026-11-11
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Prerequisites

### AWS account

- An AWS account (Free or Paid plan both work).
- Backend region: **`ap-southeast-1`** (Singapore). The edge layer (CloudFront +
  WAF) is created in **`us-east-1`** because WAF scope `CLOUDFRONT` requires it.
- Permissions needed: CloudFormation, IAM, Lambda, API Gateway, DynamoDB, S3,
  CloudFront, Cognito, CloudWatch, SNS, WAF, SSM, Budgets.
  `AdministratorAccess` on a learning account is enough; do not use root.
- Enable **MFA** on root and create a separate admin user.

### Local tools

| Tool | Version | Purpose |
|---|---|---|
| AWS CLI v2 | latest | create and inspect resources |
| AWS SAM CLI | latest | build and deploy the backend |
| Node.js | 22.x | Lambda runtime and frontend |
| npm | bundled | install dependencies, build |
| Git | any | get the source |
| Docker | optional | DynamoDB Local for offline work |
| Bash or PowerShell | — | run commands |

Quick check:

```bash
aws --version
sam --version
node -v
npm -v
aws sts get-caller-identity
```

### Configure the CLI

```bash
aws configure set region ap-southeast-1
aws configure list
```

If a new account is blocked by an SCP, check your organisation policy first; the
error contains `explicit deny in a service control policy`.

### Cost and budget

- Set up **AWS Budgets** before deploying. WAF costs about 9 USD/month.
- Use a low threshold (e.g. 15 USD) to get early warning.
- Everything can be removed in the Clean-up section; do not leave resources behind.

### Test accounts

After deployment, create **two users** in Cognito (e.g. `alice@example.com` and
`bob@example.com`) to test sharing and data isolation. Do not use real email
addresses if you plan to publish the report.

### Wait times

- First CloudFront distribution: **5–10 minutes**.
- After changing a function or behaviour: a few minutes to reach `Deployed`.
- New Cognito users are usable immediately; sign in again after a password change.
