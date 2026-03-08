# Privacy Scopes and Rate Limits

## Contents

- [Privacy scopes](#privacy-scopes)
- [Rate limits](#rate-limits)
- [Error handling](#error-handling)

---

## Privacy scopes

### Overview

Every linked financial account has a privacy scope that controls what data the MCP server returns. The scope is set by the user in the Pane dashboard and enforced server-side — you cannot override or change it.

### Scope levels

#### `full`

All data is visible. Accounts, balances, transactions, merchant names, recurring payments, investments, and liabilities are all returned as-is.

#### `balances_and_redacted`

Accounts and balances are visible. Transactions are returned, but all merchant names are replaced with `"Redacted"`. This means:
- `get_transactions` returns transactions with `merchant_name: "Redacted"`
- `get_recurring` returns recurring items with `merchant: "Redacted"`
- `get_spending_summary` with `group_by: "merchant"` groups under `"Redacted"`
- `get_spending_summary` with `group_by: "category"` works normally (categories are not redacted)

#### `balances_only`

Accounts and balances are visible. No transactional data is returned:
- `get_transactions` returns an empty array for these accounts
- `get_recurring` excludes these accounts
- `get_spending_summary` excludes these accounts
- `get_investments` excludes these accounts
- `get_liabilities` excludes these accounts

#### `hidden`

The account is completely invisible across all tools and resources. It does not appear in `get_accounts`, `get_balances`, resources, or anywhere else.

### How scopes affect each tool

| Tool | full | balances_and_redacted | balances_only | hidden |
|------|------|-----------------------|---------------|--------|
| `get_accounts` | All fields | All fields | All fields | Excluded |
| `get_transactions` | All fields | merchant="Redacted" | Empty array | Excluded |
| `get_balances` | All fields | All fields | All fields | Excluded |
| `get_spending_summary` | Included | Included (merchants redacted) | Excluded | Excluded |
| `get_recurring` | All fields | merchant="Redacted" | Excluded | Excluded |
| `get_investments` | All fields | All fields | Excluded | Excluded |
| `get_liabilities` | All fields | All fields | Excluded | Excluded |
| `get_crypto` | All fields | All fields | All fields | All fields |

Note: Crypto wallets do not have privacy scope filtering — they are always fully visible if the feature is enabled.

### Handling scoped data gracefully

- If `get_transactions` returns empty for an account that appears in `get_accounts`, it's privacy-scoped. Don't say "no transactions found" — say "transaction data isn't available for this account."
- If merchant names show as "Redacted", acknowledge it naturally: "Your spending includes several redacted merchants totaling $X."
- Don't prompt the user to change their privacy settings.

---

## Rate limits

### Limits

| Scope | Limit | Window |
|-------|-------|--------|
| Per user, per minute | 30 requests | 60 seconds |
| Per user, per day | 1,000 requests | 24 hours |

Both limits apply simultaneously. A request that exceeds either limit is rejected.

### Response headers

Every successful response includes:
- `X-RateLimit-Remaining` — minimum of minute and day remaining
- `X-RateLimit-Reset` — ISO 8601 timestamp when the rate limit window resets

### Rate limit error

When rate limited, the tool returns:

```json
{
  "content": [{ "type": "text", "text": "Error: Rate limit exceeded. Try again after 14:35:20 (12s)." }],
  "isError": true
}
```

### Strategies to stay within limits

1. **Prefer `get_spending_summary` over multiple `get_transactions` calls.** A single spending summary replaces iterating through transactions manually.
2. **Use `get_balances` instead of `get_accounts` when you need balances.** `get_balances` includes a summary with net worth — no need for separate calculations.
3. **Read resources first.** `pane://profile` and `pane://insights` give you a financial overview in a single read, which helps you decide which specific tools to call.
4. **Use pagination wisely.** Set `limit` appropriately — don't fetch 500 transactions if 50 will suffice.
5. **Batch related questions.** If the user asks multiple things, plan your tool calls before executing.

---

## Error handling

### Error format

All tool errors return:

```json
{
  "content": [{ "type": "text", "text": "Error: <message>" }],
  "isError": true
}
```

### Common errors

| Error | Cause | Action |
|-------|-------|--------|
| Rate limit exceeded | Too many requests | Wait for the indicated retry time |
| Subscription inactive or canceled | User's subscription lapsed | Inform the user they need an active Pane subscription |
| Crypto wallets are not available | Feature not enabled for user | Inform the user crypto isn't enabled on their account |
| Provide either a period shortcut or both start_date and end_date | Invalid spending summary params | Fix the parameters — use `period` OR `start_date` + `end_date`, not both or neither |

### HTTP-level errors (when connecting)

| Code | Meaning |
|------|---------|
| 401 | Invalid or missing API key / OAuth token |
| 402 | Subscription not active |
| 404 | Invalid session or route |
| 429 | Rate limit exceeded |
| 500 | Server error |
