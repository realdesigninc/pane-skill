# Pane MCP Tools — Complete Reference

## Contents

- [get_accounts](#get_accounts)
- [get_transactions](#get_transactions)
- [get_balances](#get_balances)
- [get_spending_summary](#get_spending_summary)
- [get_recurring](#get_recurring)
- [get_investments](#get_investments)
- [get_liabilities](#get_liabilities)
- [get_crypto](#get_crypto)
- [write_annotation](#write_annotation)
- [list_annotations](#list_annotations)
- [delete_annotation](#delete_annotation)

---

## get_accounts

Get linked financial accounts with balance metadata.

### Parameters

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `type` | enum | No | `"all"` | `"checking"`, `"savings"`, `"credit"`, `"investment"`, `"loan"`, `"crypto"`, `"all"` |

### Response

```json
{
  "accounts": [
    {
      "id": "uuid",
      "institution": "Chase",
      "name": "Checking Account",
      "official_name": "TOTAL CHECKING",
      "custom_label": "Main Checking",
      "type": "depository",
      "subtype": "checking",
      "balance_current": "5432.10",
      "balance_available": "5232.10",
      "balance_limit": null,
      "currency": "USD",
      "last_synced": "2026-02-24T15:30:00.000Z",
      "annotations": ["Primary account for salary deposits"]
    }
  ],
  "total_accounts": 4
}
```

### Privacy

Accounts with `hidden` scope are excluded from results.

---

## get_transactions

Get transactions with filtering and search.

### Parameters

| Name | Type | Required | Default | Constraints | Description |
|------|------|----------|---------|-------------|-------------|
| `account_id` | UUID | No | all | Valid UUID | Filter to a single account |
| `start_date` | string | No | — | `YYYY-MM-DD` | Earliest date (inclusive) |
| `end_date` | string | No | — | `YYYY-MM-DD` | Latest date (inclusive) |
| `category` | string | No | — | Plaid category | e.g. `"FOOD_AND_DRINK"`, `"TRANSPORTATION"` |
| `min_amount` | number | No | — | — | Minimum amount (inclusive). Positive = debits |
| `max_amount` | number | No | — | — | Maximum amount (inclusive) |
| `search` | string | No | — | Max 200 chars | Free-text search on merchant name and description |
| `limit` | integer | No | 50 | 1–500 | Results per page |
| `offset` | integer | No | 0 | >= 0 | Pagination offset |

### Response

```json
{
  "transactions": [
    {
      "id": "uuid",
      "date": "2026-02-20",
      "amount": 42.50,
      "currency": "USD",
      "merchant_name": "Whole Foods",
      "merchant_annotations": ["Grocery store — weekly shopping"],
      "description": "WHOLE FOODS MKT #10234",
      "category": "FOOD_AND_DRINK",
      "annotations": []
    }
  ],
  "total_count": 234,
  "returned_count": 50
}
```

### Privacy

- `hidden` / `balances_only` → empty array (no transactions returned)
- `balances_and_redacted` → `merchant_name` shown as `"Redacted"`
- `full` → all data visible

### Common Plaid categories

`FOOD_AND_DRINK`, `TRANSPORTATION`, `ENTERTAINMENT`, `RENT_AND_UTILITIES`, `GENERAL_MERCHANDISE`, `PERSONAL_CARE`, `TRAVEL`, `MEDICAL`, `EDUCATION`, `GOVERNMENT_AND_NON_PROFIT`, `TRANSFER_IN`, `TRANSFER_OUT`, `INCOME`, `LOAN_PAYMENTS`, `BANK_FEES`

---

## get_balances

Get latest account balances and net worth summary. Triggers a live refresh from Plaid.

### Parameters

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `type` | enum | No | `"all"` | Same as `get_accounts` |

### Response

```json
{
  "balances": [
    {
      "account_id": "uuid",
      "institution": "Chase",
      "name": "Checking Account",
      "type": "depository",
      "subtype": "checking",
      "balance_current": "5432.10",
      "balance_available": "5232.10",
      "balance_limit": null,
      "currency": "USD",
      "last_synced": "2026-02-24T15:30:00.000Z",
      "annotations": []
    }
  ],
  "summary": {
    "total_cash": 15432.10,
    "total_credit_debt": 2150.00,
    "total_investments": 45000.00,
    "total_loans": 120000.00,
    "total_crypto": 3200.00,
    "net_worth": -58517.90,
    "currencies": ["USD"],
    "note": null
  }
}
```

The `note` field appears when multiple currencies are present (e.g., "Amounts are in mixed currencies - convert before aggregating").

---

## get_spending_summary

Get spending grouped by category, merchant, week, or month.

### Parameters

| Name | Type | Required | Default | Constraints | Description |
|------|------|----------|---------|-------------|-------------|
| `period` | enum | No* | — | `"last_7d"`, `"last_30d"`, `"this_week"`, `"last_week"`, `"this_month"`, `"last_month"`, `"this_year"` | Shortcut for date ranges |
| `start_date` | string | No* | — | `YYYY-MM-DD` | Required if `period` not set |
| `end_date` | string | No* | — | `YYYY-MM-DD` | Required if `period` not set |
| `account_id` | UUID | No | all | Valid UUID | Filter to single account |
| `group_by` | enum | No | `"category"` | `"category"`, `"merchant"`, `"week"`, `"month"` | Grouping dimension |

*Provide either `period` OR both `start_date` and `end_date`. Not both.

### Response

```json
{
  "groups": [
    {
      "name": "FOOD_AND_DRINK",
      "total": 845.30,
      "count": 32
    },
    {
      "name": "TRANSPORTATION",
      "total": 210.00,
      "count": 8
    }
  ],
  "total_spending": 3200.50,
  "total_income": 8500.00,
  "period": {
    "start_date": "2026-02-01",
    "end_date": "2026-02-24"
  }
}
```

When `group_by` is `"merchant"`, groups include `annotations` if the merchant has any. Groups are sorted by total descending.

### Privacy

Only accounts with `full` or `balances_and_redacted` scope contribute to summaries.

---

## get_recurring

Get recurring subscriptions, bills, and income streams.

### Parameters

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `type` | enum | No | `"all"` | `"subscriptions"`, `"bills"`, `"income"`, `"all"` |

### Response

```json
{
  "subscriptions": [
    {
      "merchant": "Netflix",
      "frequency": "monthly",
      "averageAmount": "15.99",
      "lastAmount": "15.99",
      "merchant_annotations": []
    }
  ],
  "bills": [
    {
      "merchant": "ConEd",
      "frequency": "monthly",
      "averageAmount": "120.00",
      "lastAmount": "135.50",
      "merchant_annotations": []
    }
  ],
  "income": [
    {
      "merchant": "Acme Corp",
      "frequency": "biweekly",
      "averageAmount": "4250.00",
      "lastAmount": "4250.00",
      "merchant_annotations": []
    }
  ],
  "total_monthly_subscriptions": 85.97,
  "total_monthly_bills": 320.00,
  "total_monthly_income": 9222.50
}
```

### Frequency to monthly conversion

Monthly totals are computed using: weekly × 4.33, biweekly × 2.17, monthly × 1, annually ÷ 12.

### Privacy

Same as transactions — `hidden`/`balances_only` excluded, `balances_and_redacted` shows merchants as `"Redacted"`.

---

## get_investments

Get investment holdings and portfolio value.

### Parameters

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `account_id` | UUID | No | all | Filter to single investment account |

### Response

```json
{
  "holdings": [
    {
      "accountId": "uuid",
      "symbol": "VTI",
      "name": "Vanguard Total Stock Market ETF",
      "quantity": 50.0,
      "currentValue": 12500.00,
      "costBasis": 10000.00
    }
  ],
  "total_value": 45000.00
}
```

### Notes

- Cached for 15 minutes — data may be slightly delayed
- Accounts with `hidden` or `balances_only` scope are excluded

---

## get_liabilities

Get liability details grouped by type.

### Parameters

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `type` | enum | No | `"all"` | `"credit"`, `"student"`, `"mortgage"`, `"all"` |

### Response

```json
{
  "credit": [
    {
      "accountId": "uuid",
      "accountNumber": "...1234",
      "aprs": [{ "type": "purchase", "percentage": 24.99 }],
      "lastPaymentAmount": 500.00,
      "lastPaymentDate": "2026-02-15",
      "minimumPaymentAmount": 35.00,
      "nextPaymentDueDate": "2026-03-15"
    }
  ],
  "student": [],
  "mortgage": []
}
```

### Notes

- Cached for 1 hour
- Accounts with `hidden` or `balances_only` scope are excluded

---

## get_crypto

Get cryptocurrency holdings across wallets.

### Parameters

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `wallet_id` | UUID | No | all | Filter to single wallet |
| `blockchain` | enum | No | `"all"` | `"ethereum"`, `"solana"`, `"all"` |

### Response

```json
{
  "wallets": [
    {
      "wallet_id": "uuid",
      "address": "0xabc...def",
      "blockchain": "ethereum",
      "label": "Main Wallet",
      "holdings": [
        {
          "token": "ETH",
          "name": "Ethereum",
          "quantity": 2.5,
          "usd_value": 5000.00,
          "price": 2000.00
        }
      ],
      "total_usd": 5000.00,
      "last_synced": "2026-02-24T15:30:00.000Z"
    }
  ],
  "total_crypto_value": 8200.00,
  "last_updated": "2026-02-24T15:30:00.000Z"
}
```

### Notes

- Requires crypto feature to be enabled — returns an error if not available
- Triggers a live wallet refresh before returning

---

## write_annotation

Save a freeform note on a transaction, merchant, account, or profile.

### Parameters

| Name | Type | Required | Constraints | Description |
|------|------|----------|-------------|-------------|
| `scope` | enum | Yes | `"transaction"`, `"merchant"`, `"account"`, `"profile"` | What to annotate |
| `target_id` | string | Conditional | Max 255 chars | Transaction UUID, merchant name (case-insensitive), or account UUID. Omit for `profile` scope |
| `content` | string | Yes | 1–2,000 chars | The annotation text |

### Response

```json
{
  "annotation": {
    "id": "uuid",
    "scope": "merchant",
    "target_id": "Starbucks",
    "content": "Daily coffee — discretionary spending",
    "created_at": "2026-02-24T15:30:00.000Z"
  }
}
```

### Side effects

Profile annotations invalidate the `pane://profile` resource cache — the next read will include the new annotation.

---

## list_annotations

List saved annotations with optional filtering.

### Parameters

| Name | Type | Required | Default | Constraints | Description |
|------|------|----------|---------|-------------|-------------|
| `scope` | enum | No | all | Same as `write_annotation` | Filter by scope |
| `target_id` | string | No | all | Max 255 chars | Filter by target |
| `limit` | integer | No | 50 | 1–100 | Results per page |
| `offset` | integer | No | 0 | >= 0 | Pagination offset |

### Response

```json
{
  "annotations": [
    {
      "id": "uuid",
      "scope": "profile",
      "target_id": null,
      "content": "Monthly budget target: $4,000",
      "created_at": "2026-02-20T10:00:00.000Z"
    }
  ],
  "total": 12,
  "limit": 50,
  "offset": 0
}
```

---

## delete_annotation

Delete a previously saved annotation.

### Parameters

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `annotation_id` | UUID | Yes | The annotation's UUID |

### Response

```json
{
  "deleted": true,
  "annotation_id": "uuid"
}
```

### Side effects

Same cache invalidation as `write_annotation` for profile-scoped annotations.
