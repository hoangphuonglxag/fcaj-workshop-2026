---
title: "Dọn Dẹp Tài Nguyên (AWS CDK & Local Docker)"
menuTitle: "Dọn Dẹp Tài Nguyên"
date: 2024-10-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

Sau khi hoàn thành kiểm thử hoặc kết thúc phiên demo, thực hiện đầy đủ các bước dưới đây để thu hồi triệt để toàn bộ tài nguyên trên **AWS** và **Local Docker**, tránh phát sinh chi phí ngoài ý muốn.

> **Lưu ý quan trọng:** Các tài nguyên lưu trữ dữ liệu cốt lõi trong CDK (S3 Buckets, DynamoDB Tables, KMS CMKs, SQS DLQs và Secrets Manager) được cấu hình `RemovalPolicy.RETAIN` để bảo vệ dữ liệu production. Do đó, chạy `cdk destroy --all` chỉ xóa phần tính toán — bạn **bắt buộc** thực hiện thêm **Bước 2** để dọn sạch các tài nguyên giữ lại.

---

## Phần A — Dọn Dẹp Tài Nguyên Trên AWS

### Bước 1: Hủy Toàn Bộ 5 AWS CDK Stacks

```bash
export AWS_DEFAULT_REGION="ap-southeast-1"
export PROJECT="ghn-analytics"
export ENV_NAME="dev"

cd cdk
cdk destroy --all --force -c alert_email="<your-email>"
cd ..
```

*(Nếu dùng PowerShell trên Windows, thay `cdk` bằng `cdk.cmd`.)*

![AWS CloudFormation 5 Stacks Đã Xóa](/images/5-Workshop/aws-console-cleanup-cfn.png)
*Xác nhận toàn bộ 5 CDK stacks (`base`, `ingestion`, `processing`, `analytics`, `monitoring`) đã được dọn sạch tại `ap-southeast-1`.*

---

### Bước 2: Xóa Các Tài Nguyên Có `RemovalPolicy.RETAIN`

#### 2.1. Làm rỗng và xóa S3 Buckets (`raw`, `curated`, `athena-results`)

```bash
aws s3 ls | grep "${PROJECT}-${ENV_NAME}"

# Với mỗi bucket trả về:
aws s3 rm s3://<BUCKET_NAME> --recursive

# Nếu bucket có bật Versioning, xóa sạch Object Versions và Delete Markers:
aws s3api delete-objects \
  --bucket <BUCKET_NAME> \
  --delete "$(aws s3api list-object-versions --bucket <BUCKET_NAME> \
  --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)" 2>/dev/null || true

aws s3api delete-objects \
  --bucket <BUCKET_NAME> \
  --delete "$(aws s3api list-object-versions --bucket <BUCKET_NAME> \
  --query '{Objects: DeleteMarkers[].{Key:Key,VersionId:VersionId}}' --output json)" 2>/dev/null || true

aws s3 rb s3://<BUCKET_NAME> --force
```

#### 2.2. Xóa các bảng DynamoDB (`orders`, `watchlist`, `recon-state`)

```bash
aws dynamodb list-tables --query "TableNames[?contains(@, '${PROJECT}-${ENV_NAME}')]" --output text
aws dynamodb delete-table --table-name <TABLE_NAME>
```

#### 2.3. Xóa các SQS Dead-Letter Queues (`ingest-dlq`, `webhook-dlq`, `processing-dlq`)

```bash
aws sqs list-queues --queue-name-prefix "${PROJECT}-${ENV_NAME}" --output text
aws sqs delete-queue --queue-url <QUEUE_URL>
```

#### 2.4. Xóa Secrets trong AWS Secrets Manager (`$0.40/secret/tháng`)

```bash
aws secretsmanager list-secrets \
  --query "SecretList[?contains(Name, '${PROJECT}-${ENV_NAME}')].Name" --output text
aws secretsmanager delete-secret --secret-id <SECRET_NAME> --force-delete-without-recovery
```

#### 2.5. Lên lịch xóa khóa AWS KMS CMK (`$1.00/key/tháng`)

```bash
aws kms list-aliases --query "Aliases[?contains(AliasName, '${PROJECT}')].[AliasName,TargetKeyId]" --output table
aws kms schedule-key-deletion --key-id <KEY_ID> --pending-window-in-days 7
```

#### 2.6. Xóa AWS Glue Database & CloudWatch Log Groups

```bash
aws glue delete-database --name ghn_analytics 2>/dev/null || true

for lg in $(aws logs describe-log-groups \
  --log-group-name-prefix "/aws/lambda/${PROJECT}-${ENV_NAME}" \
  --query "logGroups[].logGroupName" --output text); do
  aws logs delete-log-group --log-group-name "$lg"
done
```

---

### Bước 3: Hủy Amazon QuickSight (Nếu Đã Kích Hoạt Cho Demo)

Amazon QuickSight (`~$24/Author/tháng`) không nằm trong CDK stack:
1. Mở **Amazon QuickSight Console** → biểu tượng tài khoản góc trên bên phải → **Manage QuickSight**.
2. Vào **Account settings** → **Manage** → tắt *Account termination protection* và chọn **Delete account** (hoặc hủy gói Author).

---

### Bước 4: Kiểm Tra Lại Trên AWS Billing & Cost Explorer

Sau 24 giờ, mở **AWS Billing & Cost Management → Cost Explorer** để xác nhận không còn chi phí phát sinh.

![AWS Cost Explorer Sau Khi Dọn Dẹp ($0.00 Net Cost)](/images/5-Workshop/aws-console-cleanup-billing.png)
*AWS Cost Explorer xác nhận chi phí thực trả `$0.00` trên toàn bộ 19 dịch vụ sau khi dọn dẹp.*

![AWS Credits Summary ($1.24 Ước Tính / Còn $198.76)](/images/5-Workshop/aws-console-cleanup-credits.jpg)
*AWS Credits Console xác nhận tổng chi phí ước tính toàn đợt triển khai chỉ hết `$1.24` trên hạn mức `$200.00` credit (còn `$198.76`, thực trả `$0.00`).*

---

## Phần B — Dọn Dẹp Môi Trường Local Docker

```bash
# Dừng và xóa toàn bộ 4 container (LocalStack, MinIO, Iceberg REST, Trino) kèm volume dữ liệu tạm
docker compose down -v

# Xóa thư mục build tạm và cache kiểm thử
rm -rf build/ cdk.out/ cdk/cdk.out/ .pytest_cache/ coverage.xml
```
