# BCM Pricing Calculator API — Workflow Guide

This steering file provides step-by-step instructions for estimating AWS infrastructure costs using the BCM Pricing Calculator API via AWS CLI.

---

## Table of Contents

- [Overview](#overview)
- [API Flow Summary](#api-flow-summary)
- [Step 1: Verify AWS CLI Access](#step-1-verify-aws-cli-access)
- [Step 2: Create a Workload Estimate](#step-2-create-a-workload-estimate)
- [Step 3: Add Service Usage](#step-3-add-service-usage)
- [Step 4: Retrieve the Estimate](#step-4-retrieve-the-estimate)
- [Step 5: Present Results](#step-5-present-results)
- [Service Code Reference](#service-code-reference)
- [Common Usage Types by Service](#common-usage-types-by-service)
- [Error Handling](#error-handling)
- [Cleanup](#cleanup)

---

## Overview

The BCM Pricing Calculator API (`bcm-pricing-calculator`) allows programmatic creation of cost estimates. The API is available at `https://bcm-pricing-calculator.us-east-1.api.aws` and all commands must use `--region us-east-1`.

**Key concepts:**
- **Workload Estimate**: A container for one or more service usage entries. Has a unique ID (UUID format).
- **Usage Entry**: A specific service usage configuration (e.g., 1M Lambda requests/month).
- **Rate Type**: Pricing model — `BEFORE_DISCOUNTS`, `AFTER_DISCOUNTS`, or `AFTER_DISCOUNTS_AND_COMMITMENTS`.

---

## API Flow Summary

```
1. create-workload-estimate          → Get workload estimate ID
2. batch-create-workload-estimate-usage  → Add service usage entries
3. get-workload-estimate             → Retrieve total cost and status
4. list-workload-estimate-usage      → Get per-service cost breakdown
5. Present results with estimate ID
```

---

## Step 1: Verify AWS CLI Access

Before starting, verify the user has access:

```bash
aws bcm-pricing-calculator list-workload-estimates --region us-east-1
```

**If this fails:**
- `AccessDeniedException` → User needs IAM permissions for `bcm-pricing-calculator`
- `command not found` → AWS CLI not installed or outdated
- `InvalidClientTokenId` → AWS credentials not configured

**If successful:** Proceed to Step 2.

---

## Step 2: Create a Workload Estimate

Create a new workload estimate container:

```bash
aws bcm-pricing-calculator create-workload-estimate \
  --name "{estimate-name}" \
  --rate-type BEFORE_DISCOUNTS \
  --region us-east-1
```

**Parameters:**
- `--name`: Descriptive name using `[a-zA-Z0-9-]+` pattern, max 64 chars. Generate from the project name (e.g., `my-project-infra-estimate`)
- `--rate-type`: Choose based on user preference:
  - `BEFORE_DISCOUNTS` — Standard on-demand pricing (default, recommended)
  - `AFTER_DISCOUNTS` — Includes negotiated discounts
  - `AFTER_DISCOUNTS_AND_COMMITMENTS` — Includes Savings Plans and Reserved Instances

**Expected output:**
```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "my-project-infra-estimate",
  "createdAt": "2025-01-15T10:30:00Z",
  "expiresAt": "2025-04-15T10:30:00Z",
  "rateType": "BEFORE_DISCOUNTS",
  "status": "UPDATING",
  "totalCost": 0.0,
  "costCurrency": "USD"
}
```

**Save the `id` value** — this is the workload estimate ID needed for all subsequent calls.

---

## Step 3: Add Service Usage

Use `batch-create-workload-estimate-usage` to add service usage entries. You can add up to 25 entries per call.

**Important:** You need the user's AWS account ID for the `usageAccountId` field. Get it with:

```bash
aws sts get-caller-identity --query Account --output text
```

### General Command Structure

```bash
aws bcm-pricing-calculator batch-create-workload-estimate-usage \
  --workload-estimate-id "{workload-estimate-id}" \
  --usage '[
    {
      "serviceCode": "{service-code}",
      "usageType": "{usage-type}",
      "operation": "{operation}",
      "key": "{unique-key}",
      "usageAccountId": "{account-id}",
      "amount": {amount}
    }
  ]' \
  --region us-east-1
```

**Field descriptions:**
- `serviceCode`: AWS service identifier (e.g., `AWSLambda`, `AmazonS3`)
- `usageType`: Specific usage metric (e.g., `Lambda-GB-Second`, `TimedStorage-ByteHrs`)
- `operation`: The operation type (e.g., `Invoke`, `GetObject`)
- `key`: Unique identifier for this entry within the batch (alphanumeric, max 10 chars)
- `usageAccountId`: 12-digit AWS account ID
- `amount`: Numeric usage amount

### Example: Adding Multiple Services

```bash
aws bcm-pricing-calculator batch-create-workload-estimate-usage \
  --workload-estimate-id "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" \
  --usage '[
    {
      "serviceCode": "AWSLambda",
      "usageType": "Lambda-GB-Second",
      "operation": "Invoke",
      "key": "lambda1",
      "usageAccountId": "123456789012",
      "amount": 400000
    },
    {
      "serviceCode": "AmazonS3",
      "usageType": "TimedStorage-ByteHrs",
      "operation": "StandardStorage",
      "key": "s3stor1",
      "usageAccountId": "123456789012",
      "amount": 107374182400
    },
    {
      "serviceCode": "AmazonDynamoDB",
      "usageType": "ReadCapacityUnit-Hrs",
      "operation": "CommittedThroughput",
      "key": "ddb1",
      "usageAccountId": "123456789012",
      "amount": 18250
    }
  ]' \
  --region us-east-1
```

**Expected output:**
```json
{
  "items": [
    {
      "serviceCode": "AWSLambda",
      "usageType": "Lambda-GB-Second",
      "operation": "Invoke",
      "key": "lambda1",
      "id": "usage-id-1",
      "status": "VALID",
      "cost": 6.67
    }
  ],
  "errors": []
}
```

**Check the `errors` array** — if any entries failed, they'll be listed with error details.

---

## Step 4: Retrieve the Estimate

After adding all usage entries, retrieve the estimate to get the total cost:

```bash
aws bcm-pricing-calculator get-workload-estimate \
  --identifier "{workload-estimate-id}" \
  --region us-east-1
```

**Expected output:**
```json
{
  "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "name": "my-project-infra-estimate",
  "status": "VALID",
  "totalCost": 45.67,
  "costCurrency": "USD",
  "rateType": "BEFORE_DISCOUNTS",
  "createdAt": "2025-01-15T10:30:00Z",
  "expiresAt": "2025-04-15T10:30:00Z"
}
```

**Status values:**
- `VALID` — Estimate is complete and ready
- `UPDATING` — Still processing, wait and retry
- `INVALID` — Error occurred, check `failureMessage`
- `ACTION_NEEDED` — Requires user intervention

**If status is `UPDATING`:** Wait 5-10 seconds and retry the `get-workload-estimate` call.

### Get Per-Service Breakdown

To get the cost breakdown by service:

```bash
aws bcm-pricing-calculator list-workload-estimate-usage \
  --workload-estimate-id "{workload-estimate-id}" \
  --region us-east-1
```

This returns all usage entries with their individual costs.

---

## Step 5: Present Results

Present the results to the user in this format:

```
## AWS Infrastructure Cost Estimate

| Service | Usage | Monthly Cost |
|---------|-------|-------------|
| AWS Lambda | 1M requests, 256MB, 200ms | $X.XX |
| Amazon S3 | 100 GB storage | $X.XX |
| Amazon DynamoDB | 25 RCU, 25 WCU, 25 GB | $X.XX |
| ... | ... | ... |
| **Total** | | **$XX.XX** |

**Pricing model:** On-Demand (Before Discounts)
**Region:** US East (N. Virginia)
**Currency:** USD

### Estimate Reference

- **Estimate ID:** xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
- **Estimate Name:** my-project-infra-estimate
- **Created:** 2025-01-15
- **Expires:** 2025-04-15

To retrieve this estimate later:
```bash
aws bcm-pricing-calculator get-workload-estimate \
  --identifier "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx" \
  --region us-east-1
```

Note: This estimate uses on-demand pricing. Use --rate-type AFTER_DISCOUNTS_AND_COMMITMENTS for pricing with Savings Plans and Reserved Instances.
```

**Always include the estimate ID and retrieval command** so the user can access it later or share it with their team.

**CRITICAL — The estimate is NOT complete until the estimate ID and retrieval command have been presented to the user. Never present cost results without the estimate ID. If the API call to create the estimate failed, report the failure explicitly — do NOT silently skip the ID.**

---

## Service Code Reference

These are the `serviceCode` values used in the BCM Pricing Calculator API:

| AWS Service | Service Code |
|-------------|-------------|
| AWS Lambda | `AWSLambda` |
| Amazon S3 | `AmazonS3` |
| Amazon DynamoDB | `AmazonDynamoDB` |
| Amazon RDS | `AmazonRDS` |
| Amazon API Gateway | `AmazonApiGateway` |
| Amazon CloudFront | `AmazonCloudFront` |
| Amazon EC2 | `AmazonEC2` |
| Amazon ECS | `AmazonECS` |
| Amazon SQS | `AmazonSQS` |
| Amazon SNS | `AmazonSNS` |
| Amazon Cognito | `AmazonCognito` |
| Amazon EventBridge | `AmazonEventBridge` |
| AWS Step Functions | `AWSStepFunctions` |
| Amazon ElastiCache | `AmazonElastiCache` |
| Amazon Route 53 | `AmazonRoute53` |
| Amazon CloudWatch | `AmazonCloudWatch` |
| AWS WAF | `awswaf` |
| AWS Secrets Manager | `AWSSecretsManager` |
| AWS Systems Manager | `AmazonSSM` |
| AWS KMS | `awskms` |
| Amazon SES | `AmazonSES` |
| AWS Amplify | `AWSAmplify` |
| AWS AppSync | `AWSAppSync` |
| Amazon EKS | `AmazonEKS` |
| Amazon ECR | `AmazonECR` |
| Elastic Load Balancing | `AWSELB` |
| Amazon VPC | `AmazonVPC` |

---

## Common Usage Types by Service

### AWS Lambda
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `Lambda-GB-Second` | `Invoke` | GB-seconds/month | 400000 (1M req × 256MB × 200ms) |
| `Request` | `Invoke` | Requests/month | 1000000 |

### Amazon S3
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `TimedStorage-ByteHrs` | `StandardStorage` | Byte-hours/month | 107374182400 (100GB) |
| `Requests-Tier1` | `PutObject` | Requests/month | 10000 |
| `Requests-Tier2` | `GetObject` | Requests/month | 100000 |

### Amazon DynamoDB
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `ReadCapacityUnit-Hrs` | `CommittedThroughput` | RCU-hours/month | 18250 (25 RCU × 730 hrs) |
| `WriteCapacityUnit-Hrs` | `CommittedThroughput` | WCU-hours/month | 18250 (25 WCU × 730 hrs) |
| `TimedStorage-ByteHrs` | `DynamoDB` | GB-hours/month | 18250 (25 GB × 730 hrs) |

### Amazon API Gateway
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `ApiGatewayRequest` | `ApiGatewayHttpApi` | Requests/month | 1000000 |

### Amazon EC2
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `BoxUsage:t3.micro` | `RunInstances` | Hours/month | 730 |
| `EBS:VolumeUsage.gp3` | `CreateVolume` | GB-hours/month | 14600 (20GB × 730 hrs) |

### Amazon CloudFront
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `DataTransfer-Out-Bytes` | `CloudFront` | GB/month | 100 |
| `Requests-Tier1` | `CloudFront` | Requests/month | 1000000 |

### Amazon SQS
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `Requests` | `SendMessage` | Requests/month | 1000000 |

### Amazon SNS
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `Requests-Tier1` | `Publish` | Requests/month | 100000 |
| `DeliveryAttempts-HTTP` | `Publish` | Notifications/month | 100000 |

### Amazon Cognito
| Usage Type | Operation | Unit | Example Amount |
|-----------|-----------|------|---------------|
| `CognitoUserPoolMAU` | `UserPool` | MAUs/month | 1000 |

---

## Error Handling

### Common API Errors

| Error | Cause | Solution |
|-------|-------|---------|
| `AccessDeniedException` | Missing IAM permissions | Add `bcm-pricing-calculator` permissions to IAM policy |
| `ValidationException` | Invalid parameters | Check service codes, usage types, and amount values |
| `ServiceQuotaExceededException` | Too many estimates | Delete old estimates with `delete-workload-estimate` |
| `ResourceNotFoundException` | Invalid estimate ID | Verify the workload estimate ID is correct |
| `ThrottlingException` | Too many API calls | Wait and retry with exponential backoff |

### Handling Batch Errors

When `batch-create-workload-estimate-usage` returns errors for some entries:

```json
{
  "items": [...],
  "errors": [
    {
      "key": "lambda1",
      "errorCode": "BAD_REQUEST",
      "errorMessage": "Invalid usage type for service"
    }
  ]
}
```

**Recovery strategy:**
1. Log the failed entries
2. Try alternative usage types for the failed services
3. Report to the user which services couldn't be estimated
4. Continue with the successful entries

---

## Cleanup

Workload estimates expire automatically (typically after 90 days). To delete an estimate manually:

```bash
aws bcm-pricing-calculator delete-workload-estimate \
  --identifier "{workload-estimate-id}" \
  --region us-east-1
```

Only suggest cleanup if the user explicitly asks or if you're creating temporary estimates for comparison.
