# AWS Pricing Calculator — Browser Navigation Workflow

This steering file provides step-by-step instructions for automating the AWS Pricing Calculator website using Playwright browser tools.

---

## 🚨 MANDATORY: Verify Playwright MCP Before Starting

**Before reading ANY further or attempting ANY browser action, you MUST verify Playwright is working.**

### Pre-Check (DO THIS FIRST)

```
1. Attempt: browser_navigate to https://example.com
2. If SUCCESS → Playwright is connected. Continue with this workflow.
3. If FAILURE → STOP IMMEDIATELY. Do NOT proceed.
```

### If Pre-Check Fails

**Tell the user:**

```
⚠️ Cannot use Browser mode — Playwright MCP is not connected.

Before I can automate the AWS Pricing Calculator, the Playwright MCP server 
must be running. Please do ONE of the following:

Option A: Reconnect Playwright
  1. Open Command Palette (Ctrl+Shift+P)
  2. Search "Reconnect MCP Servers"  
  3. Select "playwright"
  4. Wait for connection confirmation
  5. Tell me to try again

Option B: Check MCP configuration
  Verify this exists in ~/.kiro/settings/mcp.json or .kiro/settings/mcp.json:
  {
    "mcpServers": {
      "playwright": {
        "command": "npx",
        "args": ["@playwright/mcp@latest", "--browser", "msedge"],
        "disabled": false
      }
    }
  }

Option C: Switch to API mode (RECOMMENDED)
  API mode doesn't need Playwright and is more reliable.
  Would you like me to use API mode instead?
```

**Do NOT proceed with any browser_* tool calls until the pre-check passes.**
**Do NOT waste time or credits attempting browser automation without a working connection.**

---

## ⚠️ IMPORTANT: Browser Mode Limitations

Browser mode is **less reliable** than API mode due to:
- Dynamic UI that changes frequently
- Cookie consent dialogs that block interaction
- Anti-bot protections that may prevent automation
- JavaScript-heavy SPA that requires careful timing

**Use Browser mode only when:**
- User explicitly needs a shareable URL
- User doesn't have AWS credentials for API mode
- API mode has been tried and failed

**If Browser mode fails on >3 services, STOP and:**
1. Present what was successfully added
2. Provide manual instructions for remaining services
3. Do NOT keep retrying indefinitely

---

## CRITICAL RULES for Browser Automation

### Rule 1: Snapshot Before Every Action

```
BEFORE clicking, typing, or navigating:
  1. browser_snapshot → read current state
  2. Verify the target element EXISTS and contains expected text
  3. Only THEN perform the action
  4. browser_snapshot → verify the action worked
```

### Rule 2: Dismiss Overlays First

**ALWAYS check for and dismiss these BEFORE any other interaction:**
- Cookie consent dialogs ("Accept", "Dismiss", "Got it")
- Survey popups
- Notification banners
- Any overlay that covers the main content

```javascript
// Pattern to dismiss overlays
async (page) => {
  const dismissButtons = await page.$$('button');
  for (const btn of dismissButtons) {
    const text = await btn.textContent();
    if (/dismiss|accept|got it|close|no thanks/i.test(text)) {
      await btn.click();
      await page.waitForTimeout(500);
    }
  }
}
```

### Rule 3: Verify Before Clicking Service

**NEVER click a service without verifying its name matches:**

```
1. Search for service name
2. browser_snapshot → read results
3. Find the EXACT service name in results (not just partial match)
4. Verify it's the correct service (e.g., "AWS Lambda" not "Lambda@Edge")
5. Only then click "Configure"
```

### Rule 4: One Service at a Time with Verification

```
FOR EACH service:
  1. Navigate to "Add service" page
  2. Search for service
  3. Verify correct service found
  4. Click Configure
  5. Fill parameters
  6. Click "Save and add service"
  7. browser_snapshot → verify it was added (look for success message)
  8. If NOT added → retry ONCE, then skip
```

### Rule 5: Circuit Breaker

- **Max 2 attempts per service** (including retries)
- **Max 3 consecutive failures** → STOP browser mode, suggest alternatives
- **Max 10 minutes total** → STOP and present partial results
- **If wrong service clicked** → navigate back immediately, do NOT configure it

---

## Navigation Flow

```
Open Calculator → Dismiss Overlays → Create Estimate → 
  FOR EACH service:
    Search → Verify → Configure → Save → Verify
  → Navigate to Summary → Extract URL → Present Results
```

---

## Step 1: Open Calculator and Dismiss Overlays

```
1. browser_navigate to https://calculator.aws/
2. browser_wait_for "AWS Pricing Calculator" text (max 10 seconds)
3. browser_snapshot → check for overlays/dialogs
4. Dismiss any cookie consent or notification dialogs
5. browser_snapshot → verify clean page
```

---

## Step 2: Create Estimate

```
1. browser_snapshot → find "Create estimate" button
2. Click "Create estimate"
3. browser_wait_for the service search interface to appear
4. browser_snapshot → verify you're on the add-service page
```

---

## Step 3: Add Each Service

### Search and Select

```
1. browser_snapshot → find search input
2. Type the FULL service name (e.g., "AWS Lambda", not just "Lambda")
3. browser_wait_for search results (1-2 seconds)
4. browser_snapshot → read results
5. VERIFY the correct service appears (check full name)
6. Click "Configure" on the CORRECT service
7. browser_snapshot → verify you're on the configuration page
```

**If wrong service appears or is clicked:**
- Navigate back immediately
- Try alternative search term
- If still wrong after 2 attempts → SKIP this service

### Configure Parameters

```
1. browser_snapshot → identify all input fields
2. Set region (if applicable)
3. Fill each parameter field:
   - browser_snapshot before each field
   - Type value
   - browser_snapshot to verify value was entered
4. Scroll down to find "Save and add service" button
5. Click save button
6. browser_snapshot → verify success message
```

**If "Save" button not found:**
- Try scrolling down
- Try browser_evaluate to find and click it via JavaScript
- If still not found after 2 attempts → navigate back, skip this service

### Verify Addition

After clicking save:
```
1. browser_snapshot → look for:
   - "Successfully added" message
   - Service name in the estimate list
   - Updated cost total
2. If NOT verified → the service was NOT added, log as failure
```

---

## Step 4: Extract Shareable URL

After all services are added:

```
1. Navigate to estimate summary (https://calculator.aws/#/estimate)
2. browser_snapshot → verify services are listed with costs
3. Look for "Share" button
4. Click "Share"
5. browser_snapshot → look for share dialog
6. If "Public server acknowledgment" appears → click "Agree and continue"
7. browser_snapshot → extract the URL from the share dialog
8. Use browser_evaluate to get URL: () => document.querySelector('input[readonly]')?.value
```

**Alternative URL extraction methods:**
```javascript
// Method 1: From share dialog input
async (page) => {
  const inputs = await page.$$('input[readonly]');
  for (const input of inputs) {
    const value = await input.inputValue();
    if (value.includes('calculator.aws')) return value;
  }
}

// Method 2: From current URL after sharing
async (page) => page.url()
```

**If URL extraction fails after 3 attempts:**
- Report the failure explicitly
- Provide the estimate summary (services + costs) without URL
- Suggest user manually click "Share" in the calculator

---

## Step 5: Present Results

```markdown
## AWS Infrastructure Cost Estimate (Browser Mode)

### Services Added
| Service | Monthly Cost |
|---------|-------------|
| AWS Lambda | $X.XX |
| Amazon EC2 | $XX.XX |

### Services NOT Added (failed)
| Service | Reason |
|---------|--------|
| ElastiCache | Could not find Configure button |

### Shareable Estimate
- **URL:** https://calculator.aws/#/estimate?id=XXXXX
- **Estimate ID:** XXXXX

### Notes
- X of Y services were successfully added
- Failed services can be added manually using the URL above
```

---

## Service-Specific Navigation Tips

### AWS Lambda
- Search: "AWS Lambda" (not just "Lambda")
- Key fields: Requests/month, Duration (ms), Memory (MB)
- Watch out for: "Lambda@Edge" appearing in results — wrong service

### Amazon EC2
- Search: "Amazon EC2"
- Key fields: OS, Instance type, Hours/month
- Watch out for: Many sub-options (Dedicated, Spot, etc.) — use "On-Demand"

### Amazon RDS
- Search: "Amazon RDS for [engine]" (e.g., "Amazon RDS for SQL Server")
- Key fields: Instance type, Deployment (Single/Multi-AZ), Storage
- Watch out for: Instance type dropdown may require scrolling

### Amazon API Gateway
- Search: "Amazon API Gateway"
- Key fields: API type (REST/HTTP), Requests/month

### Amazon ElastiCache
- Search: "Amazon ElastiCache"
- Key fields: Engine (Redis/Memcached), Node type, Number of nodes

### Elastic Load Balancing
- Search: "Elastic Load Balancing"
- Key fields: Type (ALB/NLB/CLB), LCUs or NLCUs
- Watch out for: Three different load balancer types in one service page

---

## Error Recovery Patterns

### Cookie Dialog Won't Dismiss
```javascript
async (page) => {
  const selectors = [
    'button:has-text("Dismiss")',
    'button:has-text("Accept")',
    'button:has-text("Got it")',
    '[data-testid="cookie-dismiss"]',
    '.awsui-modal-dismiss'
  ];
  for (const sel of selectors) {
    const el = await page.$(sel);
    if (el) { await el.click(); break; }
  }
}
```

### Page Seems Stuck
1. Wait 3 seconds
2. Take screenshot to see visual state
3. If still stuck, navigate to `https://calculator.aws/#/estimate`
4. If estimate is empty, start over
5. If estimate has services, continue from summary

### Wrong Page After Click
1. Check current URL with `browser_evaluate(() => window.location.href)`
2. If on wrong page, navigate back
3. If navigation history is lost, go to `https://calculator.aws/`

---

## When to Give Up on Browser Mode

**STOP browser automation if:**
- 3 consecutive services fail to be added
- Total time exceeds 10 minutes
- The calculator page shows errors or is unresponsive
- Cookie/overlay dialogs keep reappearing after dismissal

**When stopping, provide:**
1. List of services that WERE successfully added (with costs)
2. The estimate URL (if available)
3. Manual instructions for adding remaining services
4. Suggestion to try API mode instead
