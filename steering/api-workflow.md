# BCM Pricing Calculator API — Workflow Guide

This steering file provides step-by-step instructions for estimating AWS infrastructure costs using the BCM Pricing Calculator API via AWS CLI.

---

## CRITICAL: Windows/PowerShell Rules

**On Windows (PowerShell or cmd), you MUST:**
1. Write ALL JSON to a temporary file
2. Use `file://path/to/file.json` syntax with AWS CLI
3. NEVER pass JSON inline — PowerShell strips double quotes

**The ONLY reliable pattern on Windows:**
```python
import json, subprocess, os, tempfile

def run_aws_command(usage_data, workload_estimate_id):
    """Reliable AWS CLI execution on Windows."""
    temp_file = os.path.join(tempfile.gettempdir(), "aws_usage.json")
    with open(temp_file, "w") as f:
        json.dump(usage_data, f)
    
    result = subprocess.run(
        ["aws", "bcm-pricing-calculator", "batch-create-workload-estimate-usage",
         "--workload-estimate-id", workload_estimate_id,
         "--usage", f"file://{temp_file}",
         "--region", "us-east-1"],
        capture_output=True, text=True
    )
    os.remove(temp_file)
    return json.loads(result.stdout) if result.returncode == 0 else {"error": result.stderr}
```

---

## API Flow Summary

```
1. Get AWS Account ID          → aws sts get-caller-identity
2. Create workload estimate    → create-workload-estimate
3. Add services ONE AT A TIME  → batch-create-workload-estimate-usage (1 item per call)
4. Verify each addition        → check response for errors
5. Get total cost              → get-workload-estimate
6. Get per-service breakdown   → list-workload-estimate-usage
7. Present results             → honest report with successes AND failures
```

---

## Step 1: Verify Access and Get Account ID

```bash
# Verify access
aws bcm-pricing-calculator list-workload-estimates --region us-east-1

# Get account ID (needed for usageAccountId field)
aws sts get-caller-identity --query Account --output text
```

**If access fails:** Stop and inform user they need IAM permissions.

---

## Step 2: Create Workload Estimate

```bash
aws bcm-pricing-calculator create-workload-estimate \
  --name "project-name-estimate" \
  --rate-type BEFORE_DISCOUNTS \
  --region us-east-1
```

**Save the `id` from the response** — needed for all subsequent calls.

---

## Step 3: Add Services ONE AT A TIME

### CRITICAL: One service per API call

**DO NOT batch multiple services.** Add them one at a time so you can:
- Verify each one succeeded
- Retry with alternative parameters if it fails
- Skip and continue if it keeps failing

### Pattern for each service:

```python
# For EACH service, create a separate JSON file and call
service_usage = [{
    "serviceCode": "SERVICE_CODE",
    "usageType": "USAGE_TYPE",
    "operation": "OPERATION",
    "key": "unique-key",
    "usageAccountId": "ACCOUNT_ID",
    "amount": AMOUNT
}]

# Write to file
with open("temp_service.json", "w") as f:
    json.dump(service_usage, f)

# Call API with file:// prefix
result = subprocess.run([
    "aws", "bcm-pricing-calculator", "batch-create-workload-estimate-usage",
    "--workload-estimate-id", ESTIMATE_ID,
    "--usage", "file://temp_service.json",
    "--region", "us-east-1"
], capture_output=True, text=True)

# Check result
response = json.loads(result.stdout)
if response.get("errors"):
    # RETRY with alternative parameters (max 2 retries)
    # If still failing, SKIP and log
else:
    # SUCCESS - log the cost from response["items"][0]["cost"]
```

---

## Step 4: Validated Usage Type Reference

### ✅ CONFIRMED WORKING (tested and validated)

These combinations have been tested and confirmed to work:

| Service | serviceCode | usageType | operation | Unit | Example Amount |
|---------|-------------|-----------|-----------|------|---------------|
| Lambda (compute) | `AWSLambda` | `Lambda-GB-Second` | `Invoke` | GB-seconds/month | 400000 |
| Lambda (requests) | `AWSLambda` | `Request` | `Invoke` | Requests/month | 1000000 |
| EC2 t3.medium | `AmazonEC2` | `BoxUsage:t3.medium` | `RunInstances` | Hours/month | 730 |
| EC2 m5.xlarge | `AmazonEC2` | `BoxUsage:m5.xlarge` | `RunInstances` | Hours/month | 730 |
| EC2 m5.2xlarge | `AmazonEC2` | `BoxUsage:m5.2xlarge` | `RunInstances` | Hours/month | 730 |
| Route 53 zones | `AmazonRoute53` | `HostedZone` | `CreateHostedZone` | Zones | 1 |
| Route 53 queries | `AmazonRoute53` | `DNS-Queries` | `ResolveQuery` | Queries/month | 1000000 |
| S3 Storage | `AmazonS3` | `TimedStorage-ByteHrs` | `StandardStorage` | Byte-hours/month | 107374182400 |
| S3 PUT | `AmazonS3` | `Requests-Tier1` | `PutObject` | Requests/month | 10000 |
| S3 GET | `AmazonS3` | `Requests-Tier2` | `GetObject` | Requests/month | 100000 |
| DynamoDB RCU | `AmazonDynamoDB` | `ReadCapacityUnit-Hrs` | `CommittedThroughput` | RCU-hours | 18250 |
| DynamoDB WCU | `AmazonDynamoDB` | `WriteCapacityUnit-Hrs` | `CommittedThroughput` | WCU-hours | 18250 |
| CloudFront | `AmazonCloudFront` | `DataTransfer-Out-Bytes` | `CloudFront` | GB/month | 100 |
| SQS | `AmazonSQS` | `Requests` | `SendMessage` | Requests/month | 1000000 |
| SNS | `AmazonSNS` | `Requests-Tier1` | `Publish` | Requests/month | 100000 |

### ❌ KNOWN TO FAIL (do NOT use these — skip immediately)

These combinations have been tested and DO NOT WORK with the BCM API:

| serviceCode | usageType | operation |
|-------------|-----------|-----------|
| `AmazonApiGateway` | `ApiGatewayRequest` | `ApiGatewayHttpApi` |
| `AmazonElastiCache` | `NodeUsage:cache.r6g.xlarge` | `CreateCacheCluster` |
| `AWSELB` | `NetworkLoadBalancerCapacity` | `CreateLoadBalancer` |
| `AWSELB` | `ApplicationLoadBalancerCapacity` | `CreateLoadBalancer` |
| `AmazonECS` | `Fargate-GB-Hours` | `RunTask` |
| `AmazonCloudWatch` | `Logs-Ingestion` | `PutLogEvents` |
| `AWSSecretsManager` | `SecretsManagerSecrets` | `CreateSecret` |

**For these services, use manual pricing estimates (see Step 6).**

### 🔍 DISCOVERY: Finding Valid Usage Types

When a service is not in either list above, try discovery:

```bash
# List products for a service to find valid usage types
aws pricing get-products \
  --service-code AmazonElastiCache \
  --filters "Type=TERM_MATCH,Field=location,Value=US East (N. Virginia)" \
  --region us-east-1 \
  --max-results 3
```

Parse the response to find `usagetype` values in the product attributes.

**If discovery is too complex or fails:** Skip the service, provide manual estimate.

### 📊 Amount Calculation Reference

| Service | Calculation | Formula | Example |
|---------|-------------|---------|---------|
| Lambda GB-seconds | requests × memory_GB × duration_sec | 1M × 0.256 × 0.2 | 51,200 |
| Lambda requests | Direct count | - | 1,000,000 |
| EC2 hours | 24 × 30.4 (or 730 for full month) | - | 730 |
| S3 byte-hours | storage_bytes × hours_per_month | 100GB × 1024³ × 730 | ~80.5 trillion |
| DynamoDB RCU-hours | RCU × hours_per_month | 25 × 730 | 18,250 |
| Route 53 zones | Direct count | - | 1 |
| SQS requests | Direct count | - | 1,000,000 |

---

## Step 5: Retrieve Results

```bash
# Get total cost
aws bcm-pricing-calculator get-workload-estimate \
  --identifier "ESTIMATE_ID" \
  --region us-east-1

# Get per-service breakdown
aws bcm-pricing-calculator list-workload-estimate-usage \
  --workload-estimate-id "ESTIMATE_ID" \
  --region us-east-1
```

**If status is `UPDATING`:** Wait 5 seconds and retry (max 3 times).

---

## Step 6: Manual Pricing for Services That Fail API

For services in the "KNOWN TO FAIL" list, use these AWS public pricing values:

| Service | Configuration | Monthly Cost Formula | Example |
|---------|--------------|---------------------|---------|
| API Gateway REST | Per million requests | $3.50/million | 10M req = $35 |
| API Gateway HTTP | Per million requests | $1.00/million | 10M req = $10 |
| ElastiCache cache.t3.micro | Per node | ~$12/month | 1 node = $12 |
| ElastiCache cache.t3.medium | Per node | ~$50/month | 1 node = $50 |
| ElastiCache cache.r6g.xlarge | Per node | ~$250/month | 1 node = $250 |
| ECS Fargate | Per vCPU-hour + GB-hour | vCPU: $0.04048/hr, GB: $0.004445/hr | 1 task (0.5vCPU, 1GB) 24/7 = ~$33 |
| ALB | Fixed + LCU | $22.27 + LCU charges | ~$30-50/month typical |
| NLB | Fixed + NLCU | $22.27 + NLCU charges | ~$25-40/month typical |
| CloudWatch Logs | Per GB ingested | $0.50/GB | 50GB = $25 |
| CloudWatch Metrics | Per metric | $0.30/metric (first 10K) | 100 metrics = $30 |
| Secrets Manager | Per secret + API calls | $0.40/secret + $0.05/10K calls | 10 secrets = $4 |
| WAF | Web ACL + rules + requests | $5 + $1/rule + $0.60/million req | ~$15-30/month |
| NAT Gateway | Per hour + data | $0.045/hr + $0.045/GB | 730hrs + 100GB = $37 |
| KMS | Per key + requests | $1/key + $0.03/10K requests | 5 keys = $5 |

**Include these in the "Manual Estimates" section of the final report.**

---

## Step 7: Present Results

**ALWAYS use this format:**

```markdown
## AWS Infrastructure Cost Estimate

### ✅ Successfully Estimated (via API)
| Service | Usage | Monthly Cost |
|---------|-------|-------------|
| AWS Lambda | 1M requests, 256MB, 200ms | $X.XX |
| Amazon EC2 | t3.medium, 730 hrs/month | $XX.XX |
| Amazon S3 | 100 GB storage | $X.XX |
| Amazon Route 53 | 1 hosted zone | $X.XX |

### 📋 Manual Estimates (services not available via API)
| Service | Configuration | Estimated Monthly Cost |
|---------|--------------|----------------------|
| API Gateway | REST, 10M requests/month | ~$35.00 |
| ElastiCache | cache.t3.medium, 1 node | ~$50.00 |
| ALB | 1 load balancer | ~$30.00 |
| CloudWatch | 50 GB logs/month | ~$25.00 |

### 💰 Cost Summary
| Category | Monthly | Annual |
|----------|---------|--------|
| API-verified costs | $XXX.XX | $X,XXX.XX |
| Manual estimates | ~$XXX.XX | ~$X,XXX.XX |
| **Total (estimated)** | **~$XXX.XX** | **~$X,XXX.XX** |

### Estimate Reference
- **Estimate ID:** xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
- **Retrieve:** `aws bcm-pricing-calculator get-workload-estimate --identifier "ID" --region us-east-1`
- **Rate type:** On-Demand (Before Discounts)
- **Region:** US East (N. Virginia)

### ⚠️ Notes
- Manual estimates are approximate based on AWS public pricing
- Actual costs may vary based on data transfer, request patterns, and region
- Consider Reserved Instances or Savings Plans for 30-60% savings on EC2/RDS
```

---

## Error Handling Decision Tree

```
API call returns error?
│
├── "No matching usage found"
│   ├── Is service in "KNOWN TO FAIL" list? → Skip, use manual estimate
│   └── Not in list → Try discovery, retry ONCE with new params
│       └── Still failing? → Skip, use manual estimate
│
├── "AccessDeniedException"
│   └── STOP all estimation. User needs IAM permissions.
│
├── "ThrottlingException"
│   └── Wait 5 seconds, retry once. Still throttled? Wait 30 seconds.
│
├── "ValidationException"
│   └── Check parameter format (amount must be number, key must be alphanumeric)
│
└── "ServiceQuotaExceededException"
    └── Delete old estimates first, then retry
```

---

## Complete Python Script Template

```python
import json, subprocess, os, tempfile, time, sys

class AWSEstimator:
    def __init__(self):
        self.temp_dir = tempfile.gettempdir()
        self.results = {"success": [], "failed": [], "manual": []}
        self.estimate_id = None
        self.account_id = None
        self.start_time = time.time()
        self.MAX_TIME = 300  # 5 minutes max
    
    def check_timeout(self):
        if time.time() - self.start_time > self.MAX_TIME:
            print("⚠️ Time limit reached. Presenting partial results.")
            return True
        return False
    
    def get_account_id(self):
        result = subprocess.run(
            ["aws", "sts", "get-caller-identity", "--query", "Account", "--output", "text"],
            capture_output=True, text=True
        )
        if result.returncode != 0:
            print(f"❌ Cannot get account ID: {result.stderr}")
            sys.exit(1)
        self.account_id = result.stdout.strip()
        return self.account_id
    
    def create_estimate(self, name):
        result = subprocess.run(
            ["aws", "bcm-pricing-calculator", "create-workload-estimate",
             "--name", name, "--rate-type", "BEFORE_DISCOUNTS", "--region", "us-east-1"],
            capture_output=True, text=True
        )
        if result.returncode != 0:
            print(f"❌ Cannot create estimate: {result.stderr}")
            sys.exit(1)
        response = json.loads(result.stdout)
        self.estimate_id = response["id"]
        return self.estimate_id
    
    def add_service(self, service_code, usage_type, operation, key, amount, retries=2):
        """Add ONE service with retry logic. Returns cost or None."""
        if self.check_timeout():
            return None
        
        for attempt in range(retries + 1):
            usage = [{
                "serviceCode": service_code,
                "usageType": usage_type,
                "operation": operation,
                "key": key,
                "usageAccountId": self.account_id,
                "amount": amount
            }]
            
            temp_file = os.path.join(self.temp_dir, f"usage_{key}_{attempt}.json")
            with open(temp_file, "w") as f:
                json.dump(usage, f)
            
            result = subprocess.run(
                ["aws", "bcm-pricing-calculator", "batch-create-workload-estimate-usage",
                 "--workload-estimate-id", self.estimate_id,
                 "--usage", f"file://{temp_file}",
                 "--region", "us-east-1"],
                capture_output=True, text=True
            )
            
            try:
                os.remove(temp_file)
            except:
                pass
            
            if result.returncode != 0:
                if attempt < retries:
                    time.sleep(2)
                    continue
                self.results["failed"].append({
                    "service": service_code, "key": key, "error": result.stderr.strip()
                })
                return None
            
            response = json.loads(result.stdout)
            
            if response.get("errors"):
                error_msg = response["errors"][0].get("errorMessage", "Unknown")
                if attempt < retries and "No matching usage" not in error_msg:
                    time.sleep(2)
                    continue
                self.results["failed"].append({
                    "service": service_code, "key": key, "error": error_msg
                })
                return None
            
            if response.get("items"):
                cost = response["items"][0].get("cost", 0)
                self.results["success"].append({
                    "service": service_code, "key": key, "cost": cost,
                    "usage_type": usage_type, "amount": amount
                })
                print(f"  ✅ {service_code} ({key}): ${cost:.2f}/month")
                return cost
        
        return None
    
    def add_manual_estimate(self, service_name, config, monthly_cost):
        """Add a manual estimate for services that don't work via API."""
        self.results["manual"].append({
            "service": service_name, "config": config, "cost": monthly_cost
        })
        print(f"  📋 {service_name}: ~${monthly_cost:.2f}/month (manual estimate)")
    
    def get_total(self):
        time.sleep(3)
        result = subprocess.run(
            ["aws", "bcm-pricing-calculator", "get-workload-estimate",
             "--identifier", self.estimate_id, "--region", "us-east-1"],
            capture_output=True, text=True
        )
        if result.returncode == 0:
            return json.loads(result.stdout)
        return None
    
    def print_report(self):
        api_total = sum(s["cost"] for s in self.results["success"])
        manual_total = sum(s["cost"] for s in self.results["manual"])
        
        print("\n" + "="*60)
        print("AWS INFRASTRUCTURE COST ESTIMATE")
        print("="*60)
        
        if self.results["success"]:
            print("\n✅ Successfully Estimated (via API):")
            for s in self.results["success"]:
                print(f"   {s['service']:30s} ${s['cost']:>10.2f}/month")
        
        if self.results["manual"]:
            print("\n📋 Manual Estimates:")
            for s in self.results["manual"]:
                print(f"   {s['service']:30s} ~${s['cost']:>9.2f}/month")
        
        if self.results["failed"]:
            print("\n❌ Failed:")
            for s in self.results["failed"]:
                print(f"   {s['service']:30s} {s['error'][:50]}")
        
        print(f"\n{'─'*60}")
        print(f"   API-verified total:    ${api_total:>10.2f}/month")
        print(f"   Manual estimates:     ~${manual_total:>10.2f}/month")
        print(f"   ESTIMATED TOTAL:      ~${api_total + manual_total:>10.2f}/month")
        print(f"   ESTIMATED ANNUAL:     ~${(api_total + manual_total) * 12:>10.2f}/year")
        print(f"\n   Estimate ID: {self.estimate_id}")
        print(f"   Services estimated: {len(self.results['success'])} via API, {len(self.results['manual'])} manual")
        print(f"   Services failed: {len(self.results['failed'])}")
        print("="*60)
```

---

## Cleanup

```bash
# Delete an estimate (optional — they expire after 90 days)
aws bcm-pricing-calculator delete-workload-estimate \
  --identifier "ESTIMATE_ID" \
  --region us-east-1
```
