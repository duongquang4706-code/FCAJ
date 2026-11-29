---
title: "Dọn dẹp tài nguyên"
date: 2026-11-11
weight: 6
chapter: false
pre: " <b> 5.6. </b> "
---

# Dọn dẹp tài nguyên

Thứ tự quan trọng: bucket phải rỗng trước khi xoá, và **phải disable CloudFront
trước khi xoá distribution**. Nếu CloudFormation xoá distribution đang bật, stack
delete có thể fail với `DistributionNotDisabled`.

> Các lệnh này xoá toàn bộ project. Không chạy lên stack bạn còn cần.

### 1. Disable CloudFront distribution

Lấy distribution id từ edge stack:

```bash
DIST_ID=$(aws cloudformation describe-stacks \
  --stack-name notecollab-edge --region us-east-1 \
  --query "Stacks[0].Outputs[?OutputKey=='DistributionId'].OutputValue" --output text)
echo "$DIST_ID"
```

Tải config hiện tại, đặt `Enabled` thành `false`, rồi update:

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

### 2. Xoá lớp edge

```bash
aws cloudformation delete-stack --stack-name notecollab-edge --region us-east-1
aws cloudformation wait stack-delete-complete --stack-name notecollab-edge --region us-east-1
```

Stack này xoá CloudFront distribution, WAF, function, OAC và key group. Nếu bucket
policy còn trỏ distribution cũ, cập nhật lại sau khi xoá.

Nếu stack delete fail, kiểm tra `DELETE_FAILED` và xử lý resource đang chặn rồi
thử lại.

### 3. Làm rỗng bucket ảnh trước khi xoá backend

```bash
aws s3 rm s3://<images-bucket> --recursive --region ap-southeast-1
```

CloudFormation không xoá được bucket còn object, nên bước này bắt buộc. Nếu bucket
bật versioning, phải xoá cả old versions:

```bash
aws s3api list-object-versions --bucket <images-bucket> --region ap-southeast-1 \
  --query "Versions[].{Key:Key,VersionId:VersionId}" --output table
```

### 4. Xoá backend

```bash
aws cloudformation delete-stack --stack-name notecollab --region ap-southeast-1
aws cloudformation wait stack-delete-complete --stack-name notecollab --region ap-southeast-1
```

Stack này xoá API Gateway, Lambda, DynamoDB, Cognito, SNS, alarm, log group và
role.

### 5. Xoá bucket frontend và tài nguyên còn lại

```bash
aws s3 rm s3://<frontend-bucket> --recursive --region ap-southeast-1
aws s3 rb s3://<frontend-bucket> --region ap-southeast-1
```

Nếu bucket bật versioning, xoá hết versions trước (dùng mẫu
`list-object-versions` ở trên). Sau đó kiểm tra các thứ tạo tay hoặc còn sót:

```bash
aws cloudfront list-distributions --query "DistributionList.Items[].[Id,Enabled]" --output table
aws wafv2 list-web-acls --region us-east-1 --scope CLOUDFRONT --query "WebACLs[].Name"
aws cloudfront list-functions --query "FunctionList.Items[].Name"
aws ssm describe-parameters --region ap-southeast-1 --query "Parameters[?starts_with(Name, '/notecollab')].Name"
aws ssm describe-parameters --region us-east-1 --query "Parameters[?starts_with(Name, '/notecollab')].Name"
```

### 6. Xoá tham số SSM (và budget nếu thật sự cần)

```bash
aws ssm delete-parameter --region ap-southeast-1 --name /notecollab/cloudfront-image-signer
aws ssm delete-parameter --region ap-southeast-1 --name /notecollab/edge-public-key
aws ssm delete-parameter --region us-east-1 --name /notecollab/edge-public-key
```

**Giữ AWS Budgets** nếu đó là guardrail chung của account. Chỉ xoá khi budget được
tạo riêng cho workshop này và bạn không cần cảnh báo chi phí nữa:

```bash
aws budgets delete-budget --account-id <account-id> --budget-name "My Monthly Cost Budget"
```

### 7. Kiểm tra lần cuối

```bash
aws cloudformation describe-stacks --region ap-southeast-1 \
  --query "Stacks[].StackName" --output table
aws s3api list-buckets --query "Buckets[?starts_with(Name, 'notecollab')].Name"
aws logs describe-log-groups --region ap-southeast-1 \
  --query "logGroups[?contains(logGroupName, 'notecollab')].logGroupName"
```

Kiểm tra cả stack xoá lỗi:

```bash
aws cloudformation list-stacks --region ap-southeast-1 \
  --stack-status-filter DELETE_FAILED --query "StackSummaries[].StackName"
```

Mong đợi: không còn stack của dự án, không còn bucket do dự án tạo, không còn log
group. Giữ lại bucket artifact của SAM CLI nếu còn project khác dùng; chỉ xoá khi
chắc chắn nó thuộc riêng project này.
