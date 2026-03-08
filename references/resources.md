# Pane MCP Resources — Complete Reference

## Contents

- [pane://profile](#paneprofile)
- [pane://accounts](#paneaccounts)
- [pane://insights](#paneinsights)

---

## pane://profile

A plain-text summary of the user's financial profile. This is the best starting point for any conversation — it gives you immediate context about the user's financial situation.

### Format

`text/plain`

### Example response

```
Financial Profile

Total accounts by type:
- depository: 2
- credit: 1
- investment: 1

Net worth: 58517.90
Monthly income estimate: 8500.00
Last sync time: 2026-02-24T15:30:00.000Z

Top spending categories:
- Food and Drink
- Transportation
- Rent and Utilities
- Entertainment
- Shopping

Model Notes:
- Freelancer with variable income, budgets $3k/month for essentials
- Primary checking at Chase, savings at Marcus
```

### Details

- **Cache**: Redis, 5 minute (300s) TTL. Invalidated when profile annotations are written or deleted
- **"Model Notes" section**: Contains all annotations with `scope: "profile"`. These persist across conversations — use them to build context over time
- **Data sources**: AccountService (account counts), InsightsService (net worth, spending categories, income estimate), AnnotationService (model notes)

### When to read

- At the start of any financial conversation
- After writing a profile annotation (cache is invalidated, so the next read reflects the change)

---

## pane://accounts

A JSON list of all linked accounts with names and types. Does not include balances — use `get_accounts` or `get_balances` for that.

### Format

`application/json`

### Example response

```json
{
  "accounts": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "name": "TOTAL CHECKING",
      "custom_label": "Main Checking",
      "type": "depository",
      "subtype": "checking",
      "institution": "Chase",
      "annotations": ["Primary account for salary deposits"]
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440002",
      "name": "SAVINGS",
      "custom_label": null,
      "type": "depository",
      "subtype": "savings",
      "institution": "Marcus by Goldman Sachs",
      "annotations": []
    },
    {
      "id": "550e8400-e29b-41d4-a716-446655440003",
      "name": "SAPPHIRE PREFERRED",
      "custom_label": "Travel Card",
      "type": "credit",
      "subtype": "credit card",
      "institution": "Chase",
      "annotations": []
    }
  ],
  "total_accounts": 3
}
```

### Details

- **No caching**: Fresh data on every read
- **Account name**: Uses `custom_label` if set, otherwise `official_name`, otherwise `name`
- **Privacy**: Accounts with `hidden` scope are excluded
- **Annotations**: Includes account-scoped annotations inline

### When to read

- When you need to reference accounts by ID for filtering other tool calls
- When the user asks "what accounts do I have?"

---

## pane://insights

Pre-computed financial insights including net worth breakdown, unusual spending detection, low balance warnings, and upcoming bills.

### Format

`application/json`

### Example response

```json
{
  "netWorth": {
    "totalCash": 15432.10,
    "totalCreditDebt": -2150.00,
    "totalInvestments": 45000.00,
    "totalLoans": -120000.00,
    "totalCrypto": 3200.00,
    "netWorth": -58517.90
  },
  "monthlyIncomeEstimate": 8500.00,
  "unusualSpending": [
    {
      "category": "ENTERTAINMENT",
      "currentWeek": 250.00,
      "averageWeekly": 80.00,
      "percentAboveAverage": 213
    }
  ],
  "lowBalanceWarnings": [
    {
      "accountId": "uuid",
      "accountName": "Checking",
      "institution": "Chase",
      "balanceAvailable": 42.50
    }
  ],
  "upcomingBills": [
    {
      "merchant": "ConEd",
      "expectedAmount": 120.00,
      "expectedDate": "2026-03-03"
    }
  ]
}
```

### Details

- **Caching**: 1-hour Redis cache (encrypted). The resource itself adds no extra cache layer, but InsightsService caches results for 1 hour
- **unusualSpending**: Compares this week's spending to a 4-week rolling average per category. Flags categories where current spending is >50% above average. `percentAboveAverage` is a whole number (e.g., 213 = 213% above average)
- **lowBalanceWarnings**: Depository accounts with available balance below $100
- **upcomingBills**: Bills and subscriptions due within the next 7 days

### When to read

- When the user asks about their financial health or unusual spending
- To identify spending anomalies proactively
- For a net worth breakdown by asset class
- To check for low balance warnings or upcoming bills
