# AWS Infrastructure Calculator — Kiro Power

Estimate AWS infrastructure costs by analyzing architecture and design documents. Automatically identifies AWS components and calculates costs using the AWS Pricing Calculator (via browser automation) or the BCM Pricing Calculator API.

## Features

- **Reads design documents** — Parses `design.md` or any markdown file to extract AWS service references
- **Two estimation modes:**
  - **Browser mode (Playwright)** — Automates the AWS Pricing Calculator website. Visual, shareable URL output. No AWS credentials needed.
  - **API mode (BCM Pricing Calculator)** — Uses AWS CLI for programmatic estimates. Faster, supports discounts and commitments.
- **25+ AWS services detected** — Lambda, S3, DynamoDB, RDS, API Gateway, CloudFront, EC2, ECS, and more
- **Shareable output** — Always returns the estimate URL/ID for team collaboration

## Installation in Kiro

### From Local Directory

1. Open the Powers panel in Kiro
2. Click "Add Custom Power"
3. Select "Local Directory"
4. Provide the path to this repository's root folder

### From GitHub

1. Open the Powers panel in Kiro
2. Click "Add Custom Power"
3. Select "Git Repository"
4. Enter this repository's URL

## Prerequisites

### Browser Mode
- Playwright MCP server configured in Kiro

### API Mode
- AWS CLI v2 with valid credentials
- IAM permissions for `bcm-pricing-calculator` service

## Usage

After installing the power, ask Kiro:

- "Estimate the AWS infrastructure cost for my project based on the design document"
- "Calculate AWS costs from `design.md`"
- "Calculate AWS costs for: Lambda (1M requests/month), S3 (500GB), DynamoDB (25GB)"

## Power Structure

```
aws-infrastructure-calculator/
├── POWER.md                          # Main documentation
├── mcp.json                          # Playwright MCP configuration
├── README.md                         # This file
└── steering/
    ├── calculator-workflow.md        # Browser mode navigation guide
    └── api-workflow.md               # API mode CLI command guide
```

## License

MIT
