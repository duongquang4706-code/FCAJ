---
title: "Step-by-step lab guide"
date: 2026-11-11
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# Step-by-step lab guide

The order below has one loop: the backend needs the CloudFront domain for Cognito
callbacks, while the edge layer needs the API domain. Deploy the backend with a
temporary domain first, create the edge, then update the backend.

> **Before you start:** use a dedicated AWS account or a fresh stack name. Do not
> run these commands against an existing deployment you want to keep.

### Step 1 — Get the code and configure

```bash
git clone <repo-url> notecollab
cd notecollab
aws configure set region ap-southeast-1
aws sts get-caller-identity
```

### Step 2 — First backend deploy

```bash
cd backend
sam build
sam deploy --guided
```

Parameters:

| Parameter | Value |
|---|---|
| Stack Name | `notecollab` |
| AWS Region | `ap-southeast-1` |
| Stage | `dev` |
| FrontendUrl | `https://example.com` (temporary, replaced in Step 6) |
| AlertEmail | your alert email |
| OriginVerify | a secret string of your choice — remember it |
| ImageCookieKeyPairId | `temporary-key-id` (replaced in Step 6) |

> `ImageCookieKeyPairId` only needs to be syntactically valid for the first
> deploy. The real value is the `PublicKeyId` output of the edge stack in Step 4.

Note the outputs: `ApiUrl`, `TableName`, `UserPoolId`, `UserPoolClientId`,
`ImagesBucket`, `CognitoHostedUiDomain`.

Verify:

```bash
curl -s -o /dev/null -w "%{http_code}\n" <ApiUrl>/hello
```

### Step 3 — Create the image signing key

```bash
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem

# public key (String) — must exist in both regions
aws ssm put-parameter --region ap-southeast-1 --name /notecollab/edge-public-key \
  --type String --value "$(cat public.pem)"
aws ssm put-parameter --region us-east-1 --name /notecollab/edge-public-key \
  --type String --value "$(cat public.pem)"

# private key (SecureString, base64 of the PEM)
# Linux / Git Bash:
base64 -w0 private.pem > private.b64
# macOS: base64 -i private.pem -o private.b64
aws ssm put-parameter --region ap-southeast-1 --name /notecollab/cloudfront-image-signer \
  --type SecureString --value "$(cat private.b64)"
```

Delete `private.pem` and `private.b64` from disk afterwards.

### Step 4 — Deploy the edge layer (CloudFront + WAF)

```bash
aws cloudformation deploy \
  --template-file infra/edge.template.yaml \
  --stack-name notecollab-edge \
  --region us-east-1 \
  --parameter-overrides \
    ApiDomain=<ApiUrl host without https://> \
    OriginVerify=<same secret from Step 2>
```

If your S3 bucket names differ from the defaults, add:

```bash
    FrontendBucket=<frontend-bucket> \
    ImagesBucket=<images-bucket>
```

Read the outputs:

```bash
aws cloudformation describe-stacks --stack-name notecollab-edge --region us-east-1 \
  --query "Stacks[0].Outputs" --output table
```

You need: `DistributionId`, `DistributionDomainName`, `PublicKeyId`.

### Step 5 — Grant the new distribution access to the buckets

```bash
python infra/update_bucket_policies.py <DistributionId>
```

When migrating from an old distribution, pass its id too so the site stays up:

```bash
python infra/update_bucket_policies.py <new-id> <old-id>
```

### Step 6 — Update the backend with the real domain

```bash
cd backend
sam deploy --parameter-overrides \
  FrontendUrl=https://<DistributionDomainName> \
  ImageCookieKeyPairId=<PublicKeyId>
```

This updates the Cognito callback, CORS and the CloudFront key pair used to sign
image cookies. If you changed `OriginVerify` or other parameters in Step 2, pass
the same values again so the stack does not drift.

### Step 7 — Build and deploy the frontend

Edit `collaborative-note/.env.production`:

```text
NEXT_PUBLIC_API_URL=https://<DistributionDomainName>/api
NEXT_PUBLIC_ASSET_BASE=https://<DistributionDomainName>
NEXT_PUBLIC_COGNITO_DOMAIN=https://<CognitoHostedUiDomain>
NEXT_PUBLIC_COGNITO_CLIENT_ID=<UserPoolClientId>
```

Update the bucket and distribution in `collaborative-note/scripts/deploy.sh`, then:

```bash
cd collaborative-note
# Git Bash: npm install
# PowerShell: npm.cmd install
npm install
npm run build
bash scripts/deploy.sh
```

### Step 8 — Create test users

```bash
aws cognito-idp admin-create-user --user-pool-id <UserPoolId> \
  --username alice@example.com \
  --user-attributes Name=email,Value=alice@example.com Name=email_verified,Value=true \
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password --user-pool-id <UserPoolId> \
  --username alice@example.com --password 'TestPass123' --permanent
```

Repeat for `bob@example.com`. Use the same password as `PASSWORD` in
`backend/scripts/smoke-test.mjs` (currently `TestPass123`).

### Step 9 — Open the app

Open `https://<DistributionDomainName>/` and sign in. If the page is blank or
returns 403, check WAF/behaviours and the bucket policy before debugging code.

### Step 10 — Run the automated tests

From the repository root:

```bash
cd ../..
node backend/scripts/smoke-test.mjs
```

Update the constants at the top (`API`, `CF`, `CLIENT_ID`) to match your stack.
Expected result: every assertion passes.
