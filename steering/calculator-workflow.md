# AWS Pricing Calculator — Navigation Workflow

This steering file provides step-by-step instructions for automating the AWS Pricing Calculator website using Playwright browser tools.

---

## Table of Contents

- [General Navigation Flow](#general-navigation-flow)
- [Step 1: Open the Calculator](#step-1-open-the-calculator)
- [Step 2: Create an Estimate](#step-2-create-an-estimate)
- [Step 3: Add a Service](#step-3-add-a-service)
- [Step 4: Configure Service Parameters](#step-4-configure-service-parameters)
- [Step 5: Review and Extract Costs](#step-5-review-and-extract-costs)
- [Service-Specific Configuration Guides](#service-specific-configuration-guides)
- [Handling Dynamic UI Elements](#handling-dynamic-ui-elements)
- [Error Recovery Patterns](#error-recovery-patterns)

---

## General Navigation Flow

The AWS Pricing Calculator at `https://calculator.aws/` is a single-page application. The general flow for adding services is:

```
Open Calculator → Create Estimate → Search Service → Configure → Add to Estimate → Repeat → Review Total
```

**Important notes about the calculator UI:**
- The page is JavaScript-heavy; always use `browser_snapshot` to read the current state before interacting
- Wait for elements to load after navigation or clicks using `browser_wait_for`
- The calculator uses dynamic forms that change based on selections
- Always take a snapshot after each action to verify the result

---

## Step 1: Open the Calculator

```
1. Use browser_navigate to go to https://calculator.aws/
2. Wait for the page to load (look for "AWS Pricing Calculator" text)
3. Take a snapshot to verify the page loaded correctly
```

**Expected state after this step:**
- The AWS Pricing Calculator homepage is visible
- You should see a "Create estimate" button or similar entry point

---

## Step 2: Create an Estimate

```
1. Take a snapshot to find the "Create estimate" button
2. Click the "Create estimate" button
3. Wait for the estimate builder page to load
4. Take a snapshot to verify you're on the estimate configuration page
```

**Expected state after this step:**
- You should see a search bar or service selection interface
- The estimate is empty with $0.00 total

---

## Step 3: Add a Service

For each AWS service the user wants to estimate:

```
1. Take a snapshot to find the search input field
2. Type the service name in the search field (e.g., "Lambda", "S3", "DynamoDB")
3. Wait for search results to appear
4. Take a snapshot to see the search results
5. Click on the correct service from the results
6. Wait for the service configuration page to load
7. Take a snapshot to see the configuration options
```

**Tips for service search:**
- Use the official AWS service name (e.g., "AWS Lambda" not just "Lambda")
- If the first search doesn't find the service, try alternative names
- Some services are grouped (e.g., "Amazon RDS for MySQL" vs "Amazon RDS for PostgreSQL")

---

## Step 4: Configure Service Parameters

Each service has different configuration options. The general approach is:

```
1. Take a snapshot to see all available configuration fields
2. Set the AWS Region (usually the first option)
3. Fill in usage parameters based on user input or defaults
4. Look for "Add to my estimate" or "Save and add service" button
5. Click the add/save button
6. Wait for confirmation
7. Take a snapshot to verify the service was added
```

**Region selection:**
- Default to US East (N. Virginia) / us-east-1 unless the user specifies otherwise
- Region affects pricing — always confirm with the user if unsure

---

## Step 5: Review and Extract Costs

After adding all services:

```
1. Navigate to the estimate summary/overview
2. Take a snapshot to capture the full cost breakdown
3. Extract:
   - Per-service monthly cost
   - Total monthly cost
   - Total annual cost (if shown)
4. Extract the shareable estimate URL and estimate ID (see below)
5. Present the results to the user in a clear format
```

### Extracting the Shareable URL and Estimate ID

The AWS Pricing Calculator generates a unique shareable URL for each estimate. This is critical for collaboration and record-keeping.

**How to extract:**

```
1. After all services are added, look for a "Share" or "Save and share" button/link
2. Take a snapshot to find the share option
3. Click the share button
4. Wait for the share dialog or URL to appear
5. Take a snapshot to capture the shareable URL
6. Extract the full URL (format: https://calculator.aws/estimate?id=XXXXXXXX)
7. Extract the estimate ID from the URL (the value after ?id=)
```

**Alternative method — extract from browser URL bar:**

```
1. After adding services, the browser URL may already contain the estimate ID
2. Use browser_evaluate to get the current URL: () => window.location.href
3. Parse the estimate ID from the URL
```

**Alternative method — use the "Save and share" flow:**

```
1. Look for "Save and share" or "Export" in the estimate summary
2. Click it to generate a permanent shareable link
3. The calculator will display a URL that can be copied
4. Capture this URL from the page snapshot
```

**Cost summary format to present to the user:**

```
## AWS Infrastructure Cost Estimate

| Service | Monthly Cost |
|---------|-------------|
| AWS Lambda | $X.XX |
| Amazon S3 | $X.XX |
| Amazon DynamoDB | $X.XX |
| ... | ... |
| **Total** | **$XX.XX** |

**Region:** US East (N. Virginia)
**Pricing model:** On-Demand

### Shareable Estimate

- **Estimate URL:** https://calculator.aws/estimate?id=XXXXXXXX
- **Estimate ID:** XXXXXXXX

Share this URL with your team to review or modify the estimate.

Note: This estimate uses on-demand pricing. Reserved instances or savings plans may reduce costs significantly.
```

**Important:** Always include both the full URL and the estimate ID in the output. The URL allows direct access, and the ID serves as a reference for documentation and tracking.

**CRITICAL — The estimate is NOT complete until the URL and ID have been presented to the user. If extraction fails, retry up to 3 times using different methods (Share button, browser URL bar, browser_evaluate). If all methods fail, report the failure explicitly — do NOT silently skip the URL/ID.**

---

## Service-Specific Configuration Guides

### AWS Lambda

**Key fields to configure:**
- Architecture: x86 or Arm
- Number of requests per month
- Average duration per request (ms)
- Amount of memory allocated (MB)
- Amount of ephemeral storage (MB) — default 512 MB

**Navigation pattern:**
```
1. Search "AWS Lambda"
2. Click "Configure" on the Lambda result
3. Set region
4. Enter number of requests
5. Enter duration per request
6. Set memory allocation
7. Click "Save and add service"
```

### Amazon S3

**Key fields to configure:**
- Storage class (Standard, Infrequent Access, Glacier, etc.)
- Amount of storage (GB/month)
- Number of PUT/COPY/POST/LIST requests
- Number of GET/SELECT requests
- Data transfer out (GB/month)

**Navigation pattern:**
```
1. Search "Amazon S3"
2. Click "Configure" on the S3 result
3. Set region
4. Select storage class (default: S3 Standard)
5. Enter storage amount
6. Enter request counts
7. Enter data transfer
8. Click "Save and add service"
```

### Amazon DynamoDB

**Key fields to configure:**
- Table class (Standard or Infrequent Access)
- Capacity mode (On-demand or Provisioned)
- For Provisioned: Read/Write capacity units
- For On-demand: Read/Write request units per month
- Data storage (GB)

**Navigation pattern:**
```
1. Search "Amazon DynamoDB"
2. Click "Configure" on the DynamoDB result
3. Set region
4. Select capacity mode
5. Enter capacity/request parameters
6. Enter storage amount
7. Click "Save and add service"
```

### Amazon API Gateway

**Key fields to configure:**
- API type (REST API, HTTP API, WebSocket API)
- Number of API calls per month
- Average message size (for WebSocket)
- Cache memory size (optional)

**Navigation pattern:**
```
1. Search "Amazon API Gateway"
2. Click "Configure"
3. Set region
4. Select API type
5. Enter number of requests
6. Configure cache if needed
7. Click "Save and add service"
```

### Amazon CloudFront

**Key fields to configure:**
- Data transfer out to internet (GB/month)
- Data transfer out to origin (GB/month)
- Number of HTTP/HTTPS requests

**Navigation pattern:**
```
1. Search "Amazon CloudFront"
2. Click "Configure"
3. Enter data transfer amounts by region
4. Enter request counts
5. Click "Save and add service"
```

### Amazon RDS

**Key fields to configure:**
- Database engine (MySQL, PostgreSQL, MariaDB, Oracle, SQL Server)
- Instance type (e.g., db.t3.micro)
- Deployment option (Single-AZ, Multi-AZ)
- Storage type and amount (GP2, GP3, IO1)
- Backup storage

**Navigation pattern:**
```
1. Search "Amazon RDS for [engine]"
2. Click "Configure"
3. Set region
4. Select instance type
5. Select deployment option
6. Configure storage
7. Click "Save and add service"
```

### Amazon EC2

**Key fields to configure:**
- Operating system (Linux, Windows)
- Instance type (e.g., t3.micro)
- Pricing model (On-Demand, Reserved, Spot)
- Number of instances
- Usage hours per month
- Storage (EBS volume type and size)

**Navigation pattern:**
```
1. Search "Amazon EC2"
2. Click "Configure"
3. Set region
4. Select OS
5. Select instance type
6. Enter number of instances
7. Enter usage hours
8. Configure EBS storage
9. Click "Save and add service"
```

### Amazon SQS

**Key fields to configure:**
- Queue type (Standard or FIFO)
- Number of requests per month
- Average message size

**Navigation pattern:**
```
1. Search "Amazon SQS"
2. Click "Configure"
3. Set region
4. Select queue type
5. Enter request count
6. Click "Save and add service"
```

### Amazon SNS

**Key fields to configure:**
- Number of API requests per month
- Number of notifications (HTTP, Email, SMS, etc.)
- Data transfer

**Navigation pattern:**
```
1. Search "Amazon SNS"
2. Click "Configure"
3. Set region
4. Enter API requests
5. Enter notification counts by type
6. Click "Save and add service"
```

### Amazon Cognito

**Key fields to configure:**
- Number of monthly active users (MAUs)
- Advanced security features (on/off)

**Navigation pattern:**
```
1. Search "Amazon Cognito"
2. Click "Configure"
3. Set region
4. Enter MAU count
5. Toggle advanced security if needed
6. Click "Save and add service"
```

---

## Handling Dynamic UI Elements

The AWS Pricing Calculator is a dynamic web application. Here are patterns for handling common UI challenges:

### Dropdowns and Select Menus

```
1. Take a snapshot to find the dropdown element
2. Click the dropdown to open it
3. Take a snapshot to see the options
4. Click the desired option
5. Take a snapshot to verify the selection
```

### Expandable Sections

Some configuration sections are collapsed by default:

```
1. Take a snapshot to identify collapsed sections
2. Click the section header or expand button
3. Wait for the section to expand
4. Take a snapshot to see the expanded content
```

### Tab Navigation

Some services have tabbed configuration:

```
1. Take a snapshot to see available tabs
2. Click the desired tab
3. Wait for tab content to load
4. Take a snapshot to see the tab content
```

### Input Fields with Units

Many fields have unit selectors (GB, TB, requests, etc.):

```
1. First set the unit if it's not the default
2. Then enter the numeric value
3. Verify the value was entered correctly with a snapshot
```

---

## Error Recovery Patterns

### Element Not Found

If a UI element can't be found:
1. Take a fresh snapshot to see the current page state
2. The UI may have changed — look for alternative element names
3. Try scrolling down to find elements below the fold
4. If the page seems stuck, navigate back and retry

### Navigation Lost

If you end up on an unexpected page:
1. Take a snapshot to understand where you are
2. Navigate back to `https://calculator.aws/`
3. Look for any existing estimate to continue from
4. If the estimate was lost, start over

### Service Configuration Timeout

If a service configuration page takes too long:
1. Wait a few seconds using `browser_wait_for`
2. Take a snapshot to check if the page loaded partially
3. If still loading, try refreshing the page
4. If persistent, skip this service and note it for the user

### Calculator UI Updates

The AWS Pricing Calculator UI may change over time:
1. Always use `browser_snapshot` to read the current state rather than assuming fixed element positions
2. Use text-based element identification when possible
3. If the UI has changed significantly, inform the user and suggest using the calculator manually

---

## Document Parsing Strategy

### How to Extract AWS Services from Design Documents

When reading a design or architecture document, follow this strategy:

1. **Scan for explicit AWS service names**
   - Look for patterns like "AWS Lambda", "Amazon S3", "DynamoDB", etc.
   - Check both full names and abbreviations

2. **Scan for infrastructure patterns**
   - "serverless" → Lambda + API Gateway
   - "static website hosting" → S3 + CloudFront
   - "message queue" → SQS
   - "notification service" → SNS
   - "user authentication" → Cognito
   - "relational database" → RDS
   - "NoSQL database" → DynamoDB
   - "container orchestration" → ECS or EKS
   - "load balancer" → ALB/ELB
   - "CDN" → CloudFront
   - "DNS" → Route 53
   - "monitoring" → CloudWatch
   - "secrets management" → Secrets Manager
   - "encryption" → KMS

3. **Check architecture diagrams (text-based)**
   - Parse ASCII art diagrams for service names
   - Look for service names in diagram labels

4. **Check the technology stack section**
   - Many design docs list the tech stack explicitly
   - Map technologies to AWS services

5. **Present findings to the user**
   - List all detected services with confidence level
   - Ask the user to confirm, remove, or add services
   - For each confirmed service, ask about usage parameters or use defaults
