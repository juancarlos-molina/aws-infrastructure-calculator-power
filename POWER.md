---
name: "aws-infrastructure-calculator"
displayName: "AWS Infrastructure Calculator"
description: "Estimate AWS infrastructure costs by analyzing architecture and design documents. Automatically identifies AWS components and uses the AWS Pricing Calculator via browser automation or the BCM Pricing Calculator API."
keywords: ["aws", "infrastructure", "cost", "pricing", "calculator", "architecture", "estimate"]
author: "Kiro Community"
---

# AWS Infrastructure Calculator

## Overview

This power helps you estimate AWS infrastructure costs directly from your architecture and design documents. It reads your project's design files, identifies the AWS services referenced in the architecture, and generates a cost estimate.

**Two estimation modes are available:**

1. **API mode (BCM Pricing Calculator API)** — Uses the BCM Pricing Calculator API via AWS CLI. Programmatic, faster, more reliable. Requires AWS credentials with appropriate permissions. **RECOMMENDED as primary mode.**
2. **Browser mode (Playwright)** — Automates the AWS Pricing Calculator website via browser. Visual, produces a shareable URL. No AWS credentials required. **Use as fallback or for shareable URLs only.**

## CRITICAL RULES — Read Before Any Estimation

### Rule 1: One Service at a Time (MANDATORY)

**NEVER batch all services in a single call.** Add services ONE AT A TIME:

```
FOR EACH service:
  1. Attempt to add (API call or browser action)
  2. IMMEDIATELY verify the result
  3. If SUCCESS → log cost, continue to next service
  4. If FAILURE → retry with alternative parameters (max 2 retries)
  5. If still failing → SKIP, log the failure, continue to next service
```

### Rule 2: Circuit Breaker (MANDATORY)

**Stop and report when things aren't working:**

- **Max 2 retries per service** — after 2 failures, skip and move on
- **Max 5 minutes total** — if estimation exceeds 5 minutes, stop and present partial results
- **If >50% of services fail** — STOP, report what worked, suggest switching modes
- **NEVER loop indefinitely** — the user's time and credits are precious

### Rule 3: Honest Reporting (MANDATORY)

**ALWAYS present results in this format, even if partial:**

```markdown
## Estimation Results

### ✅ Successfully Estimated
| Service | Monthly Cost | Parameters |
|---------|-------------|------------|
| Lambda  | $X.XX       | 1M req, 256MB, 200ms |

### ❌ Failed to Estimate
| Service | Reason | Suggested Action |
|---------|--------|-----------------|
| ElastiCache | Invalid usage type | Add manually in calculator |

### Summary
- Estimated: X of Y services
- Partial Monthly Total: $XX.XX
- Missing services may add $XX-$XX/month (rough estimate)
```

**NEVER:**
- Present $11/month as "complete" when 12 services are missing
- Present $7.5M/month without validating parameters are reasonable
- Silently skip failed services without reporting them

### Rule 4: Parameter Validation (MANDATORY)

Before submitting any service configuration, validate:
- Instance types are reasonable for the workload (not db.m6i.12xlarge for a dev environment)
- Amounts are in the correct unit (hours, GB-seconds, requests)
- Monthly costs per service are within expected ranges:
  - Lambda: $1-$500/month for most workloads
  - EC2: $10-$2,000/month per instance
  - RDS: $15-$5,000/month per instance
  - If a single service exceeds $10,000/month, STOP and confirm with user

### Rule 5: Windows/PowerShell Compatibility (MANDATORY)

**On Windows, ALWAYS:**
1. Write JSON to a temporary file (never pass inline)
2. Use `file://` prefix with AWS CLI to read from file
3. Or use Python subprocess to call AWS CLI
4. NEVER use PowerShell here-strings with AWS CLI — they strip quotes
5. NEVER pass JSON as inline argument in PowerShell — it WILL break

**Correct pattern (file://):**
```bash
# Write JSON to file first, then reference with file://
aws bcm-pricing-calculator batch-create-workload-estimate-usage \
  --workload-estimate-id "ESTIMATE_ID" \
  --usage file://usage.json \
  --region us-east-1
```

**Correct pattern (Python):**
```python
import json, subprocess, os

usage = [{"serviceCode": "AWSLambda", "usageType": "Lambda-GB-Second",
          "operation": "Invoke", "key": "lambda1",
          "usageAccountId": "123456789012", "amount": 400000}]

json_file = os.path.join(os.getcwd(), "temp_usage.json")
with open(json_file, "w") as f:
    json.dump(usage, f)

result = subprocess.run(
    ["aws", "bcm-pricing-calculator", "batch-create-workload-estimate-usage",
     "--workload-estimate-id", estimate_id,
     "--usage", f"file://{json_file}",
     "--region", "us-east-1"],
    capture_output=True, text=True
)
print(result.stdout or result.stderr)
os.remove(json_file)
```

**WRONG patterns (will fail on Windows):**
```powershell
# ❌ WRONG - PowerShell strips quotes from JSON
$usage = @'[{"serviceCode": "AWSLambda"}]'@
aws bcm-pricing-calculator ... --usage $usage

# ❌ WRONG - Inline JSON in PowerShell
aws bcm-pricing-calculator ... --usage '[{"serviceCode": "AWSLambda"}]'

# ❌ WRONG - Get-Content without file:// prefix
aws bcm-pricing-calculator ... --usage (Get-Content file.json -Raw)

# ❌ WRONG - ConvertTo-Json strips quotes when passed to external commands
$obj | ConvertTo-Json | aws bcm-pricing-calculator ...
```

### Rule 6: Mode Fallback Strategy

```
IF API Mode fails on >3 services:
  → Ask user: "API mode is having issues. Switch to Browser mode 
     for remaining services, or generate manual instructions?"

IF Browser Mode fails on >3 services:
  → STOP. Generate a manual instruction document with:
     - Services that were estimated (with costs)
     - Step-by-step instructions for adding remaining services manually
     - Pre-filled parameter values for each service
  → Do NOT keep retrying indefinitely
```

---

## MANDATORY Output Requirements

**Every estimation run MUST end with:**

### API Mode Output
- **Estimate ID**: The workload estimate UUID
- **Retrieval command**: Pre-filled `aws bcm-pricing-calculator get-workload-estimate` command
- **Per-service breakdown**: Cost for each successfully added service
- **Failure report**: Which services failed and why

### Browser Mode Output
- **Estimate URL**: The shareable URL (format: `https://calculator.aws/#/estimate?id=XXXXX`)
- **Per-service breakdown**: Cost for each successfully added service
- **Failure report**: Which services failed and why

---

## Available Steering Files

- **api-workflow** — Step-by-step guide for BCM Pricing Calculator API with validated usage types (RECOMMENDED)
- **calculator-workflow** — Step-by-step guide for Playwright browser automation (FALLBACK)

---

## Onboarding

### Mode Selection

Present both options and recommend API mode:

| Feature | API Mode (RECOMMENDED) | Browser Mode |
|---------|----------------------|--------------|
| Reliability | ★★★★★ | ★★☆☆☆ |
| Speed | ★★★★★ | ★★☆☆☆ |
| Shareable URL | ❌ (ID only) | ✅ |
| AWS credentials | Required | Not required |
| Windows compatible | ✅ (with file:// pattern) | ⚠️ (fragile) |
| Cost accuracy | ★★★★★ | ★★★☆☆ |

### Prerequisites — API Mode (RECOMMENDED)

- **AWS CLI v2** installed and configured
- IAM permissions for `bcm-pricing-calculator` service
- API endpoint: `us-east-1` only

**Required IAM permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["bcm-pricing-calculator:*"],
    "Resource": "*"
  }]
}
```

**Verification:**
```bash
aws bcm-pricing-calculator list-workload-estimates --region us-east-1
```

### Prerequisites — Browser Mode

**⚠️ MANDATORY PRE-CHECK: Before attempting ANY browser automation, you MUST verify that the Playwright MCP server is running and responsive. Do NOT proceed with browser mode if this check fails.**

**Step 1: Verify Playwright MCP is connected**

Before doing anything else, attempt a simple navigation test:
```
browser_navigate to https://example.com
```

- If this succeeds → Playwright is working, proceed with browser mode
- If this fails with "Failed to call MCP tool" or connection error → **STOP. Playwright is NOT available.**

**Step 2: If Playwright is NOT available, inform the user:**

```
⚠️ Playwright MCP server is not connected or not responding.

Browser mode requires a working Playwright MCP connection. Please:

1. Check MCP server status in Kiro's MCP panel (look for "playwright" server)
2. If disconnected: Use Command Palette → "Reconnect MCP Servers" → select "playwright"
3. If not configured: Add this to your MCP settings (.kiro/settings/mcp.json or ~/.kiro/settings/mcp.json):

{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "msedge"],
      "disabled": false
    }
  }
}

4. After configuring, restart Kiro or reconnect MCP servers
5. Then try again

Alternative: Use API mode instead (recommended — more reliable, no browser needed)
```

**Do NOT attempt browser_navigate, browser_click, browser_snapshot, or any other Playwright tool until the pre-check passes. Attempting browser automation without a working MCP connection wastes time and credits.**

**Required infrastructure:**
- Playwright MCP server configured and connected (verified via pre-check above)
- Supported browser installed (Chromium, Edge, or Firefox)
- Internet access to `https://calculator.aws/`

**Playwright MCP config:**
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "msedge"],
      "disabled": false
    }
  }
}
```

---

## Common Workflows

### Workflow 1: Estimate from Design Document

1. Ask user for estimation mode (recommend API)
2. Read design/architecture document
3. Extract AWS services (see detection patterns below)
4. Present list to user for confirmation and parameter adjustment
5. Add services ONE AT A TIME with validation
6. Present results with honest reporting (successes AND failures)

### Workflow 2: Multi-Environment Estimation

For Dev/QA/Staging/Production estimates:

**STRATEGY: Estimate Production first, then derive others with a scaling table.**

```
- Production: Full parameters (from design doc or user input)
- Staging: 50-75% of Production compute, same storage
- QA: 25-50% of Production compute, reduced storage
- Dev: 10-25% of Production (smallest viable instance types)
```

**Do NOT create 4 separate API estimates.** Create one Production estimate and present a scaling table:

```markdown
| Environment | Scaling Factor | Estimated Monthly Cost |
|-------------|---------------|----------------------|
| Production  | 100%          | $X,XXX               |
| Staging     | 60%           | $X,XXX               |
| QA          | 35%           | $XXX                 |
| Dev         | 15%           | $XXX                 |
| **Total**   |               | **$X,XXX**           |
```

### Workflow 3: Quick Manual Selection

User specifies services directly. Skip document parsing, go straight to estimation.

---

## AWS Service Detection Patterns

| Pattern in Document | AWS Service | BCM Service Code |
|---------------------|-------------|------------------|
| Lambda, serverless function | AWS Lambda | `AWSLambda` |
| S3, object storage, bucket | Amazon S3 | `AmazonS3` |
| DynamoDB, NoSQL | Amazon DynamoDB | `AmazonDynamoDB` |
| RDS, relational database, Aurora | Amazon RDS | `AmazonRDS` |
| API Gateway, REST API | Amazon API Gateway | `AmazonApiGateway` |
| CloudFront, CDN | Amazon CloudFront | `AmazonCloudFront` |
| EC2, virtual machine, server | Amazon EC2 | `AmazonEC2` |
| ECS, Fargate, container | Amazon ECS | `AmazonECS` |
| SQS, message queue | Amazon SQS | `AmazonSQS` |
| SNS, notification, pub/sub | Amazon SNS | `AmazonSNS` |
| Cognito, authentication | Amazon Cognito | `AmazonCognito` |
| ElastiCache, Redis | Amazon ElastiCache | `AmazonElastiCache` |
| Route 53, DNS | Amazon Route 53 | `AmazonRoute53` |
| CloudWatch, monitoring | Amazon CloudWatch | `AmazonCloudWatch` |
| WAF, firewall | AWS WAF | `awswaf` |
| Secrets Manager | AWS Secrets Manager | `AWSSecretsManager` |
| ALB, NLB, load balancer | Elastic Load Balancing | `AWSELB` |
| VPC, NAT Gateway | Amazon VPC | `AmazonVPC` |

---

## Default Usage Parameters

| Service | Parameter | Default | Unit |
|---------|-----------|---------|------|
| Lambda | Requests/month | 1,000,000 | requests |
| Lambda | Duration | 200 | ms |
| Lambda | Memory | 256 | MB |
| EC2 | Instance type | t3.medium | - |
| EC2 | Hours/month | 730 | hours (24/7) |
| RDS | Instance type | db.t3.medium | - |
| RDS | Storage | 100 | GB |
| S3 | Storage | 100 | GB |
| API Gateway | Requests/month | 1,000,000 | requests |
| ElastiCache | Node type | cache.t3.medium | - |
| CloudWatch | Log ingestion | 50 | GB/month |

---

## Troubleshooting

### API Mode: "No matching usage found"

This is the most common error. It means the `serviceCode + usageType + operation` combination is invalid.

**Recovery strategy:**
1. Check the validated reference in the `api-workflow` steering file
2. Use the discovery command: `aws pricing get-products --service-code SERVICE --region us-east-1`
3. If still failing after 2 attempts, SKIP the service and report it
4. NEVER retry the same invalid combination more than once

### Browser Mode: Elements not clickable

**Recovery strategy:**
1. Always dismiss cookie/consent dialogs FIRST (look for "Dismiss", "Accept", or overlay elements)
2. Use `browser_snapshot` before EVERY interaction
3. If element not found after 2 attempts, SKIP and report
4. NEVER click without verifying the target element text matches expected service

### Browser Mode: Wrong service clicked

**Recovery strategy:**
1. Navigate back immediately
2. Use full service name in search (e.g., "AWS Lambda" not just "Lambda")
3. Verify service name in snapshot BEFORE clicking "Configure"
4. If wrong service clicked twice, SKIP and report

### Cost seems unreasonable

**Sanity check ranges (monthly, per service):**
- Lambda: $1-$500
- EC2 (single instance): $10-$2,000
- RDS (single instance): $15-$5,000
- ElastiCache: $15-$1,000
- API Gateway: $3-$500
- S3: $2-$200
- CloudWatch: $5-$500
- Route 53: $1-$50
- **Total for typical production workload: $200-$10,000/month**

If a single service exceeds $10,000/month or total exceeds $50,000/month, STOP and validate with user before presenting.

---

## Best Practices

- **Always recommend API mode first** — it's 5x more reliable than browser mode
- **Add services one at a time** — never batch, always verify each one
- **Use file:// for JSON on Windows** — PowerShell WILL break inline JSON
- **Validate parameters before submitting** — catch errors early
- **Report honestly** — partial results with clear failure reporting > fake "complete" results
- **Respect the circuit breaker** — stop after 2 retries, never loop forever
- **Sanity-check costs** — if a single service costs more than the user's entire budget, something is wrong
- **For multi-environment** — estimate Production once, derive others with scaling factors

---

**MCP Server:** Playwright (`@playwright/mcp`) — used for Browser mode only
