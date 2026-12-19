---
title: "Resource Clean-up (AWS CDK & Local Docker)"
menuTitle: "Resource Clean-up"
date: 2024-10-01
weight: 11
chapter: false
pre: " <b> 5.11. </b> "
---

After finishing testing or live demonstrations, follow this guide to completely tear down all AWS resources and local Docker containers so zero unintended charges remain on your AWS account.

> **Important:** Core stateful resources in our CDK stacks (S3 buckets, DynamoDB tables, KMS CMKs, SQS DLQs, and Secrets Manager) are configured with `RemovalPolicy.RETAIN` to protect production data. Running `cdk destroy --all` only removes compute/stateless resources—you **must** execute **Step 2** below to remove retained resources completely.

---

## Part A — Clean Up AWS Cloud Resources

### Step 1: Destroy All 5 AWS CDK Stacks

```bash
export AWS_DEFAULT_REGION="ap-southeast-1"
export PROJECT="ghn-analytics"
export ENV_NAME="dev"

cd cdk
cdk destroy --all --force -c alert_email="<your-email>"
cd ..
```

*(On Windows PowerShell, use `cdk.cmd` instead of `cdk`.)*

![AWS CloudFormation Stacks Deleted](/images/5-Workshop/aws-console-cleanup-cfn.png)
*All 5 CDK stacks (`base`, `ingestion`, `processing`, `analytics`, `monitoring`) confirmed removed in `ap-southeast-1`.*

---

### Step 2: Remove Retained (`RemovalPolicy.RETAIN`) Resources

#### 2.1. Empty & Delete S3 Buckets (`raw`, `curated`, `athena-results`)

```bash
aws s3 ls | grep "${PROJECT}-${ENV_NAME}"

# For each bucket returned above:
aws s3 rm s3://<BUCKET_NAME> --recursive

# If Versioning is enabled, remove all Object Versions and Delete Markers:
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

#### 2.2. Delete DynamoDB Tables (`orders`, `watchlist`, `recon-state`)

```bash
aws dynamodb list-tables --query "TableNames[?contains(@, '${PROJECT}-${ENV_NAME}')]" --output text
aws dynamodb delete-table --table-name <TABLE_NAME>
```

#### 2.3. Delete SQS Dead-Letter Queues (`ingest-dlq`, `webhook-dlq`, `processing-dlq`)

```bash
aws sqs list-queues --queue-name-prefix "${PROJECT}-${ENV_NAME}" --output text
aws sqs delete-queue --queue-url <QUEUE_URL>
```

#### 2.4. Force-Delete Secrets in AWS Secrets Manager (`$0.40/secret/month`)

```bash
aws secretsmanager list-secrets \
  --query "SecretList[?contains(Name, '${PROJECT}-${ENV_NAME}')].Name" --output text
aws secretsmanager delete-secret --secret-id <SECRET_NAME> --force-delete-without-recovery
```

#### 2.5. Schedule Deletion for AWS KMS CMKs (`$1.00/key/month`)

```bash
aws kms list-aliases --query "Aliases[?contains(AliasName, '${PROJECT}')].[AliasName,TargetKeyId]" --output table
aws kms schedule-key-deletion --key-id <KEY_ID> --pending-window-in-days 7
```

#### 2.6. Remove Glue Database & CloudWatch Log Groups

```bash
aws glue delete-database --name ghn_analytics 2>/dev/null || true

for lg in $(aws logs describe-log-groups \
  --log-group-name-prefix "/aws/lambda/${PROJECT}-${ENV_NAME}" \
  --query "logGroups[].logGroupName" --output text); do
  aws logs delete-log-group --log-group-name "$lg"
done
```

---

### Step 3: Cancel Amazon QuickSight Subscription (If Activated)

Amazon QuickSight (`~$24/Author/month`) is managed outside CDK:
1. Open **Amazon QuickSight Console** → user icon (top-right) → **Manage QuickSight**.
2. Go to **Account settings** → **Manage** → disable *Account termination protection* and select **Delete account** (or downgrade/cancel Author subscription).

---

### Step 4: Verify Zero Residual Cost

Check **AWS Billing & Cost Management → Cost Explorer** after 24 hours to confirm no ongoing charges remain.

![AWS Cost Explorer Post-Cleanup ($0.00 Net Cost)](/images/5-Workshop/aws-console-cleanup-billing.png)
*AWS Cost Explorer confirming `$0.00` net cost across 19 services after teardown.*

![AWS Credits Summary ($1.24 Estimated Used / $198.76 Remaining)](/images/5-Workshop/aws-console-cleanup-credits.jpg)
*AWS Credits Console confirming only `$1.24` estimated credit consumed out of `$200.00` (`$198.76` remaining, `$0.00` billed).*

---

## Part B — Clean Up Local Docker Harness

```bash
# Stop and remove all 4 containers (LocalStack, MinIO, Iceberg REST, Trino) and local volumes
docker compose down -v

# Remove temporary build and test caches
rm -rf build/ cdk.out/ cdk/cdk.out/ .pytest_cache/ coverage.xml
```
