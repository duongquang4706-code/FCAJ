---
title: "Clean-up"
date: 2026-11-11
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Clean-up

Order matters: empty buckets before deleting them, and **disable CloudFront before
deleting a distribution**. If CloudFormation deletes an enabled distribution, the
stack deletion can fail with `DistributionNotDisabled`.

> These commands delete the whole project. Do not run them against a stack you
> still need.

### 1. Disable the CloudFront distribution

Get the distribution id from the edge stack:

```bash
DIST_ID=$(aws cloudformation describe-stacks \
  --stack-name notecollab-edge --region us-east-1 \
  --query "Stacks[0].Outputs[?OutputKey=='DistributionId'].OutputValue" --output text)
echo "$DIST_ID"
```

Download the current config, set `Enabled` to `false`, and update it:

```bash
aws cloudfront get-distribution-config --id "$DIST_ID" > dist.json
ETAG=$(python -c "import json;print(json.load(open('dist.json'))['ETag'])")
python - <<'PY'
import json
data = json.load(open("dist.json"))
config = data["DistributionConfig"]
config["Enabled"] = False
json.dump(config, open("dist-off.json", "w"), indent=2)
PY
aws cloudfront update-distribution --id "$DIST_ID" --if-match "$ETAG" \
  --distribution-config file://dist-off.json
aws cloudfront wait distribution-deployed --id "$DIST_ID"
```

### 2. Delete the edge layer

```bash
aws cloudformation delete-stack --stack-name notecollab-edge --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name notecollab-edge --region us-east-1
```

This removes the CloudFront distribution, WAF, function, OAC and key group. If a
bucket policy still references the old distribution, update it afterwards.

If the stack deletion fails, check `DELETE_FAILED` and retry after fixing the
blocking resource.

### 3. Empty the images bucket before deleting the backend

```bash
aws s3 rm s3://<images-bucket> --recursive --region ap-southeast-1
```

CloudFormation cannot delete a bucket that still has objects, so this step is
mandatory. If the bucket has versioning enabled, also delete old versions:

```bash
aws s3api list-object-versions --bucket <images-bucket> --region ap-southeast-1 \
  --query "Versions[].{Key:Key,VersionId:VersionId}" --output table
```

### 4. Delete the backend

```bash
aws cloudformation delete-stack --stack-name notecollab --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name notecollab --region ap-southeast-1
```

This removes API Gateway, Lambda, DynamoDB, Cognito, SNS, alarms, log groups and
roles.

### 5. Delete the frontend bucket and leftovers

```bash
aws s3 rm s3://<frontend-bucket> --recursive --region ap-southeast-1
aws s3 rb s3://<frontend-bucket> --region ap-southeast-1
```

If the bucket is versioned, empty all versions first (same `list-object-versions`
pattern as above). Then check anything created by hand or left behind:

```bash
aws cloudfront list-distributions --query "DistributionList.Items[].[Id,Enabled]" --output table
aws wafv2 list-web-acls --region us-east-1 --scope CLOUDFRONT --query "WebACLs[].Name"
aws cloudfront list-functions --query "FunctionList.Items[].Name"
aws ssm describe-parameters --region ap-southeast-1 --query "Parameters[?starts_with(Name, '/notecollab')].Name"
aws ssm describe-parameters --region us-east-1 --query "Parameters[?starts_with(Name, '/notecollab')].Name"
```

### 6. Delete SSM parameters (and optionally the budget)

```bash
aws ssm delete-parameter --region ap-southeast-1 --name /notecollab/cloudfront-image-signer
aws ssm delete-parameter --region ap-southeast-1 --name /notecollab/edge-public-key
aws ssm delete-parameter --region us-east-1 --name /notecollab/edge-public-key
```

**Keep AWS Budgets** if it is your account-wide guardrail. Delete it only if it was
created solely for this workshop and you no longer need cost alerts:

```bash
aws budgets delete-budget --account-id <account-id> --budget-name "My Monthly Cost Budget"
```

### 7. Final check

```bash
aws cloudformation describe-stacks --region ap-southeast-1 \
  --query "Stacks[].StackName" --output table
aws s3api list-buckets --query "Buckets[?starts_with(Name, 'notecollab')].Name"
aws logs describe-log-groups --region ap-southeast-1 \
  --query "logGroups[?contains(logGroupName, 'notecollab')].logGroupName"
```

Also check for failed stack deletions:

```bash
aws cloudformation list-stacks --region ap-southeast-1 \
  --stack-status-filter DELETE_FAILED --query "StackSummaries[].StackName"
```

Expect: no project stacks, no project buckets, no project log groups. Keep the SAM
CLI artifact bucket if other projects use it; delete it only if it belongs to this
project alone.
