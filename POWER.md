---
name: "aws-infrastructure-calculator"
displayName: "AWS Infrastructure Calculator"
description: "Estimate AWS infrastructure costs by analyzing architecture and design documents. Automatically identifies AWS components and uses the AWS Pricing Calculator via browser automation or the BCM Pricing Calculator API."
keywords: ["aws", "infrastructure", "cost", "pricing", "calculator", "architecture", "estimate"]
author: "Kiro Community"
---

# AWS Infrastructure Calculator

## Overview

This power helps you estimate AWS infrastructure costs directly from your architecture and design documents. It reads your project's design files (such as `design.md` or any markdown file you specify), identifies the AWS services referenced in the architecture, and generates a cost estimate.

**Two estimation modes are available:**

1. **Browser mode (Playwright)** — Automates the [AWS Pricing Calculator](https://calculator.aws/) website via browser. Visual, interactive, and produces a shareable URL. No AWS credentials required.
2. **API mode (BCM Pricing Calculator API)** — Uses the [BCM Pricing Calculator API](https://docs.aws.amazon.com/cli/latest/reference/bcm-pricing-calculator/) via AWS CLI. Programmatic, faster, supports discounts and commitments. Requires AWS credentials with appropriate permissions.

The common workflow is:
1. Ask the user to choose estimation mode: Browser (Playwright) or API (BCM Pricing Calculator)
2. Read and parse architecture/design documents
3. Extract and list AWS service components found
4. Let you select which services to estimate and confirm usage parameters
5. Execute the estimate using the chosen mode
6. Present the cost summary with shareable estimate URL/ID — **the URL and ID are mandatory outputs, never skip them**

## MANDATORY Output Requirements

**CRITICAL — Every estimation run MUST end by presenting the following to the user. The estimate is NOT considered complete without these:**

### Browser Mode Output (Required)
- **Estimate URL**: The full shareable URL from the AWS Pricing Calculator (e.g., `https://calculator.aws/estimate?id=XXXXX`)
- **Estimate ID**: The ID extracted from the URL

### API Mode Output (Required)
- **Estimate ID**: The workload estimate UUID returned by `create-workload-estimate`
- **Retrieval command**: The `aws bcm-pricing-calculator get-workload-estimate` command with the estimate ID pre-filled

### Required Output Format

The final output to the user MUST always include this block (adapt values to the mode used):

```
### Estimate Reference
- **Estimate ID:** {id}
- **Estimate URL:** {url or retrieval command}
- **Share this** with your team to review or modify the estimate.
```

**Do NOT present cost results without the estimate URL/ID. If extraction fails, retry. If it still fails, report the failure explicitly.**

## Available Steering Files

- **calculator-workflow** — Step-by-step guide for navigating the AWS Pricing Calculator UI via Playwright (Browser mode)
- **api-workflow** — Step-by-step guide for using the BCM Pricing Calculator API via AWS CLI (API mode)

## Onboarding

### MANDATORY: Mode Selection (Must Be Done First)

**CRITICAL — Before reading any design file, before extracting any components, before doing ANY estimation work, you MUST ask the user which estimation mode they want to use.**

**Do NOT skip this step. Do NOT assume a default mode. Do NOT proceed until the user has explicitly chosen.**

Present the following two options to the user and wait for their choice:

**Option 1: Browser Mode (Playwright)**
- Automates the AWS Pricing Calculator website at https://calculator.aws/
- Visual and interactive — the user can see the browser navigating
- Produces a shareable calculator URL with estimate ID
- No AWS credentials required
- Best for: quick visual estimates, sharing with non-technical stakeholders

**Option 2: API Mode (BCM Pricing Calculator API)**
- Uses the BCM Pricing Calculator API via AWS CLI commands
- Programmatic and faster — no browser needed
- Returns a workload estimate ID queryable via AWS CLI
- Requires AWS credentials with `bcm-pricing-calculator` permissions
- Supports discounts and commitment pricing (Savings Plans, Reserved Instances)
- Best for: automated pipelines, detailed estimates with discounts

**Comparison table for reference:**

| Feature | Browser Mode (Playwright) | API Mode (BCM Pricing Calculator) |
|---------|--------------------------|-----------------------------------|
| **How it works** | Automates the AWS Calculator website | Calls the BCM Pricing Calculator API via AWS CLI |
| **AWS credentials needed** | No | Yes (with `bcm-pricing-calculator` permissions) |
| **Speed** | Slower (UI navigation) | Faster (direct API calls) |
| **Shareable output** | Calculator URL with estimate ID | Workload estimate ID (queryable via API) |
| **Discount support** | On-demand pricing only | Supports discounts and commitments |
| **Visual feedback** | Yes (browser visible) | No (CLI output) |
| **Best for** | Quick visual estimates, sharing with non-technical stakeholders | Automated pipelines, detailed estimates with discounts |

**After the user chooses:**
- If **Browser mode** → Read the `calculator-workflow` steering file for detailed Playwright navigation steps
- If **API mode** → Read the `api-workflow` steering file for detailed AWS CLI command steps
- Then proceed with reading the design file and extracting components

### Prerequisites — Browser Mode (Playwright)

- **Playwright MCP server** must be installed and configured in Kiro
- A browser supported by Playwright (Chromium, Firefox, or Edge)
- Internet access to reach `https://calculator.aws/`

**Playwright MCP Installation:**

Add the following to your MCP configuration at workspace level (`.kiro/settings/mcp.json`) or user level (`~/.kiro/settings/mcp.json`):

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "disabled": false,
      "autoApprove": [
        "browser_snapshot",
        "browser_click",
        "browser_type",
        "browser_navigate",
        "browser_wait_for"
      ]
    }
  }
}
```

**Verification:**
1. Ask Kiro to navigate to `https://calculator.aws/`
2. The browser should open and display the AWS Pricing Calculator homepage
3. If you see the page, Browser mode is ready

### Prerequisites — API Mode (BCM Pricing Calculator)

- **AWS CLI v2** installed and configured with valid credentials
- AWS credentials must have permissions for the `bcm-pricing-calculator` service
- The API endpoint is available in `us-east-1`

**Required IAM permissions:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bcm-pricing-calculator:CreateWorkloadEstimate",
        "bcm-pricing-calculator:CreateWorkloadEstimateUsage",
        "bcm-pricing-calculator:GetWorkloadEstimate",
        "bcm-pricing-calculator:ListWorkloadEstimateUsage",
        "bcm-pricing-calculator:ListWorkloadEstimates",
        "bcm-pricing-calculator:BatchCreateWorkloadEstimateUsage",
        "bcm-pricing-calculator:DeleteWorkloadEstimate"
      ],
      "Resource": "*"
    }
  ]
}
```

**Verification:**
```bash
aws bcm-pricing-calculator list-workload-estimates --region us-east-1
```
If this returns a JSON response (even an empty list), API mode is ready.

## Common Workflows

### Workflow 1: Estimate Costs from a Design Document

This is the primary workflow. The agent reads your design file, extracts AWS components, and runs the estimate.

**How to use:**

Tell the agent something like:
- "Estimate the AWS infrastructure cost for my project based on the design document"
- "Calculate AWS costs from `design.md`"
- "Read `docs/architecture.md` and estimate the AWS infrastructure cost"

**Steps the agent will follow:**

1. **FIRST: Ask for estimation mode** (MANDATORY — see Onboarding section)
   - Present the two options: Browser mode (Playwright) or API mode (BCM Pricing Calculator API)
   - Wait for the user's explicit choice before proceeding
   - Load the corresponding steering file based on their choice

2. **Read the design file**
   - Looks for `design.md` in the current spec directory (`.kiro/specs/{feature}/design.md`)
   - If not found, asks you to specify the file path
   - Parses the document for AWS service references

3. **Extract AWS components**
   - Scans for mentions of AWS services (Lambda, S3, DynamoDB, API Gateway, CloudFront, RDS, EC2, ECS, SQS, SNS, Cognito, etc.)
   - Also detects infrastructure patterns that imply AWS services (e.g., "serverless" implies Lambda + API Gateway, "CDN" implies CloudFront)
   - Presents the list of identified components

4. **User confirmation**
   - Shows the list of AWS services found
   - Lets you select which ones to include in the estimate
   - Lets you add services that weren't detected
   - Lets you specify usage parameters (requests/month, storage size, etc.)

5. **Execute estimate**
   - **Browser mode**: Navigates to `https://calculator.aws/`, adds each service, configures parameters, extracts the shareable URL and estimate ID
   - **API mode**: Creates a workload estimate via `create-workload-estimate`, adds usage via `batch-create-workload-estimate-usage`, retrieves results via `get-workload-estimate`

6. **MANDATORY: Present results with URL and ID**
   - Shows a summary with per-service and total monthly cost
   - **MUST return the shareable estimate URL and estimate ID — this is NOT optional**
   - **Browser mode**: Extract the URL from the calculator (format: `https://calculator.aws/estimate?id=XXXXX`) and the estimate ID
   - **API mode**: Return the workload estimate ID (UUID) and the AWS CLI command to retrieve it
   - The estimate is NOT complete until the URL/ID has been presented to the user

### Workflow 2: Quick Estimate from a Specific File

For when you have a specific markdown file (not necessarily a spec design doc) that describes your architecture.

**How to use:**

- "Estimate AWS costs from `README.md`"
- "Calculate infrastructure costs based on `docs/infra-plan.md`"

The agent will read the specified file and follow the same extraction and calculation flow.

### Workflow 3: Manual Service Selection

For when you want to skip the document parsing and directly specify services.

**How to use:**

- "Calculate AWS costs for: Lambda (1M requests/month), DynamoDB (50GB storage, 100 RCU), S3 (500GB), CloudFront (1TB transfer)"

The agent will ask for mode selection and then configure the specified services directly.

## AWS Service Detection Patterns

The agent looks for these patterns when scanning architecture documents:

| Pattern in Document | AWS Service Detected | BCM Service Code |
|---------------------|---------------------|------------------|
| Lambda, serverless function, function-as-a-service | AWS Lambda | `AWSLambda` |
| S3, object storage, file storage, bucket | Amazon S3 | `AmazonS3` |
| DynamoDB, NoSQL database, document database | Amazon DynamoDB | `AmazonDynamoDB` |
| RDS, relational database, PostgreSQL, MySQL, Aurora | Amazon RDS / Aurora | `AmazonRDS` |
| API Gateway, REST API, HTTP API, WebSocket API | Amazon API Gateway | `AmazonApiGateway` |
| CloudFront, CDN, content delivery | Amazon CloudFront | `AmazonCloudFront` |
| EC2, virtual machine, compute instance, server | Amazon EC2 | `AmazonEC2` |
| ECS, container, Fargate, Docker | Amazon ECS / Fargate | `AmazonECS` |
| SQS, message queue, queue | Amazon SQS | `AmazonSQS` |
| SNS, notification, pub/sub, topic | Amazon SNS | `AmazonSNS` |
| Cognito, authentication, user pool, identity | Amazon Cognito | `AmazonCognito` |
| EventBridge, event bus, event-driven | Amazon EventBridge | `AmazonEventBridge` |
| Step Functions, state machine, workflow orchestration | AWS Step Functions | `AWSStepFunctions` |
| ElastiCache, Redis, Memcached, cache | Amazon ElastiCache | `AmazonElastiCache` |
| Route 53, DNS, domain | Amazon Route 53 | `AmazonRoute53` |
| CloudWatch, monitoring, logging, metrics | Amazon CloudWatch | `AmazonCloudWatch` |
| WAF, firewall, web application firewall | AWS WAF | `awswaf` |
| Secrets Manager, secrets, credentials store | AWS Secrets Manager | `AWSSecretsManager` |
| Parameter Store, SSM, configuration | AWS Systems Manager | `AmazonSSM` |
| KMS, encryption, key management | AWS KMS | `awskms` |
| SES, email service, transactional email | Amazon SES | `AmazonSES` |
| Amplify, frontend hosting | AWS Amplify | `AWSAmplify` |
| AppSync, GraphQL | AWS AppSync | `AWSAppSync` |
| EKS, Kubernetes | Amazon EKS | `AmazonEKS` |
| ECR, container registry | Amazon ECR | `AmazonECR` |
| ALB, load balancer, ELB | Elastic Load Balancing | `AWSELB` |
| NAT Gateway, VPC, networking | Amazon VPC | `AmazonVPC` |

## Default Usage Parameters

When the design document doesn't specify usage details, the agent uses these defaults as starting points (and asks the user to confirm or adjust):

| Service | Default Parameter | Default Value |
|---------|-------------------|---------------|
| Lambda | Requests/month | 1,000,000 |
| Lambda | Avg duration | 200ms |
| Lambda | Memory | 256 MB |
| S3 | Storage | 100 GB |
| S3 | GET requests/month | 100,000 |
| DynamoDB | Storage | 25 GB |
| DynamoDB | Read capacity | 25 RCU |
| DynamoDB | Write capacity | 25 WCU |
| API Gateway | Requests/month | 1,000,000 |
| CloudFront | Data transfer/month | 100 GB |
| RDS | Instance type | db.t3.micro |
| RDS | Storage | 20 GB |
| EC2 | Instance type | t3.micro |
| EC2 | Hours/month | 730 (24/7) |
| SQS | Requests/month | 1,000,000 |
| SNS | Notifications/month | 100,000 |
| Cognito | Monthly active users | 1,000 |

## Troubleshooting

### Browser Mode Issues

#### Browser Won't Open

**Problem:** Playwright fails to launch the browser
**Solutions:**
1. Verify Playwright MCP is configured correctly in your MCP settings
2. Check that a supported browser is installed (Chromium, Edge, or Firefox)
3. Restart Kiro and try again

#### AWS Calculator Page Not Loading

**Problem:** The calculator page loads but shows errors or is blank
**Solutions:**
1. Check your internet connection
2. Try navigating to `https://calculator.aws/` manually
3. The AWS Calculator may be temporarily unavailable — wait and retry

#### Service Not Found in Calculator

**Problem:** A specific AWS service can't be found in the calculator search
**Solutions:**
1. The service name in the calculator may differ from common usage
2. Some newer or niche services may not be in the calculator yet
3. You can skip that service and add it manually later

### API Mode Issues

#### Access Denied

**Problem:** `AccessDeniedException` when calling BCM Pricing Calculator API
**Solutions:**
1. Verify your AWS credentials are configured: `aws sts get-caller-identity`
2. Ensure the IAM user/role has the required `bcm-pricing-calculator` permissions (see Onboarding section)
3. The API is only available in `us-east-1` — ensure you're using `--region us-east-1`

#### Workload Estimate Status INVALID

**Problem:** The workload estimate shows status `INVALID` or `ACTION_NEEDED`
**Solutions:**
1. Check the `failureMessage` in the `get-workload-estimate` response
2. Verify the service codes and usage types are correct
3. Some service/usage type combinations may not be supported — try a different configuration

#### AWS CLI Not Found

**Problem:** `aws` command not recognized
**Solutions:**
1. Install AWS CLI v2: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
2. Verify installation: `aws --version`
3. Configure credentials: `aws configure`

### Common Issues (Both Modes)

#### Incorrect Cost Estimates

**Problem:** The estimated costs seem too high or too low
**Solutions:**
1. Review the usage parameters — defaults may not match your actual usage
2. Check the AWS region selected (prices vary by region)
3. On-demand pricing is used by default — reserved instances or savings plans will be cheaper
4. Some services have free tier allowances that may apply

#### Design Document Not Parsed Correctly

**Problem:** The agent doesn't detect all AWS services from your document
**Solutions:**
1. Ensure AWS service names are mentioned explicitly in the document
2. Use standard AWS service names (e.g., "Amazon S3" instead of just "storage")
3. You can manually add missing services during the confirmation step

## Best Practices

- **Be specific in design documents**: Use explicit AWS service names for better detection
- **Review defaults before calculating**: The default usage parameters are conservative starting points — adjust them to match your expected workload
- **Select the correct region**: AWS pricing varies significantly by region
- **Consider free tier**: For new AWS accounts, many services have a 12-month free tier
- **Iterate on estimates**: Run the calculator multiple times with different parameters to understand cost sensitivity
- **Save and share estimate URLs/IDs**: Always capture the shareable URL or estimate ID for team review
- **Compare architectures**: Save each estimate to compare costs between different architectural approaches
- **Use API mode for automation**: If you need to run estimates frequently or integrate into CI/CD, API mode is more reliable
- **Use Browser mode for stakeholder demos**: The visual calculator is better for presentations and non-technical audiences

## Configuration

### Browser Mode

Requires the Playwright MCP server. Optional browser customization:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--browser", "chromium"],
      "disabled": false
    }
  }
}
```

Supported browsers: `chromium`, `firefox`, `msedge`

### API Mode

Requires AWS CLI v2 with valid credentials. No additional MCP configuration needed — the agent runs AWS CLI commands directly via the shell.

Ensure your AWS profile has access to the BCM Pricing Calculator API in `us-east-1`.

---

**MCP Server:** Playwright (`@playwright/mcp`) — used for Browser mode only

## License and support

This power uses the [Playwright MCP server](https://github.com/microsoft/playwright-mcp) (Apache-2.0) and the [AWS BCM Pricing Calculator API](https://docs.aws.amazon.com/cli/latest/reference/bcm-pricing-calculator/).

- [Privacy Policy](https://aws.amazon.com/privacy/)
- [Support](https://github.com/juancarlos-molina/aws-infrastructure-calculator-power/issues)
