# Pane MCP Workflow Patterns

Multi-step workflows for common financial analysis tasks. Each workflow shows the recommended sequence of tool calls and how to interpret results.

## Contents

- [Financial health check](#financial-health-check)
- [Monthly budget review](#monthly-budget-review)
- [Subscription audit](#subscription-audit)
- [Spending anomaly investigation](#spending-anomaly-investigation)
- [Debt payoff analysis](#debt-payoff-analysis)
- [Investment portfolio review](#investment-portfolio-review)
- [Income and cash flow analysis](#income-and-cash-flow-analysis)
- [Merchant spending deep dive](#merchant-spending-deep-dive)
- [Setting up persistent context](#setting-up-persistent-context)

---

## Financial health check

A comprehensive overview of the user's finances.

### Steps

1. **Read `pane://profile`** — Get account summary, net worth, income estimate, and any saved model notes
2. **Read `pane://insights`** — Get net worth breakdown (assets vs liabilities), savings rate, unusual spending, top categories
3. **`get_balances`** (type: "all") — Get current balances with net worth summary
4. **`get_recurring`** (type: "all") — Get monthly obligations and income

### Analysis

- Compare `total_monthly_income` against `total_monthly_subscriptions + total_monthly_bills` to calculate fixed costs as a percentage of income
- Flag any `unusualSpending` items from insights (categories >50% above their 4-week average)
- Check `lowBalanceWarnings` for accounts below $100
- Note any `upcomingBills` due in the next 7 days
- Summarize: net worth, monthly income, fixed costs, discretionary spending

### Output structure

Present as: snapshot (net worth, accounts), income vs expenses, fixed cost ratio, flags (unusual spending, low balances, upcoming bills).

---

## Monthly budget review

Compare actual spending against categories for a given month.

### Steps

1. **`get_spending_summary`** (period: "this_month" or "last_month", group_by: "category") — Category-level totals
2. **`get_spending_summary`** (same period, group_by: "merchant") — Merchant-level detail for top categories
3. **`get_recurring`** (type: "all") — Fixed costs that aren't in transaction data
4. **`list_annotations`** (scope: "profile") — Check if the user has set budget targets

### Analysis

- Compare each category's spending against the user's budget targets (from profile annotations)
- Identify categories where spending exceeds expectations
- Separate fixed costs (recurring) from discretionary spending
- Calculate remaining budget for the month if reviewing "this_month"

### Tips

- If the user hasn't set budget targets, ask if they'd like to — then write them as profile annotations
- Use `group_by: "week"` to spot spending acceleration (e.g., heavy spending in the first week)

---

## Subscription audit

Find and evaluate all recurring subscriptions.

### Steps

1. **`get_recurring`** (type: "subscriptions") — Get all subscriptions
2. **`list_annotations`** (scope: "merchant") — Check for existing merchant notes
3. For any subscriptions the user wants to flag, use **`write_annotation`** (scope: "merchant")

### Analysis

- List all subscriptions sorted by `averageAmount` descending
- Flag subscriptions where `lastAmount` differs significantly from `averageAmount` (price changes)
- Calculate total monthly cost
- Group by necessity (essential vs discretionary) if you have context from profile annotations

### Proactive suggestions

- If total subscriptions exceed 10% of monthly income, suggest review
- Flag any duplicate-looking subscriptions (e.g., multiple streaming services)
- Note subscriptions with annual billing that might be forgotten

---

## Spending anomaly investigation

Deep-dive into an unusual spending flag.

### Steps

1. **Read `pane://insights`** — Identify categories with high `percentAboveAverage` in `unusualSpending`
2. **`get_spending_summary`** (period: "last_30d", group_by: "category") — Baseline spending
3. **`get_transactions`** (category: "<anomaly category>", start_date: last 2 weeks) — Find specific transactions driving the anomaly
4. **`get_transactions`** (category: "<anomaly category>", start_date: 2-4 weeks ago) — Compare to previous period

### Analysis

- Identify the specific transactions causing the spike
- Determine if it's a one-time event (e.g., holiday shopping), a new recurring cost, or a genuine change in behavior
- Compare merchant mix between periods

### Follow-up

- If it's a one-time event, reassure the user
- If it's a pattern change, ask if it's intentional
- Optionally annotate the finding on the profile for future reference

---

## Debt payoff analysis

Analyze liabilities and create a payoff perspective.

### Steps

1. **`get_liabilities`** (type: "all") — Get all debt details with APRs and minimums
2. **`get_balances`** (type: "all") — Get available cash
3. **`get_recurring`** (type: "income") — Get income for calculating debt-to-income ratio
4. **Read `pane://insights`** — Get savings rate

### Analysis

- List all debts with balances, APRs, and minimum payments
- Calculate total monthly minimum payments
- Calculate debt-to-income ratio (total monthly minimums / monthly income)
- For payoff strategies:
  - **Avalanche method**: Order by APR descending (mathematically optimal)
  - **Snowball method**: Order by balance ascending (psychologically motivating)
- Estimate months to payoff given current payment levels

### Notes

- Credit card APRs are in `aprs` array — look for `type: "purchase"` for the standard rate
- Student loans may have multiple sub-loans with different rates
- Mortgage data includes term and origination date for amortization context

---

## Investment portfolio review

Analyze holdings and allocation.

### Steps

1. **`get_investments`** — Get all holdings
2. **`get_balances`** (type: "investment") — Get account-level balances
3. **Read `pane://insights`** — Get net worth context

### Analysis

- Group holdings by asset type (stocks, bonds, ETFs, mutual funds)
- Calculate allocation percentages
- Identify concentration risk (any single holding > 10% of portfolio)
- Compare total investment value to overall net worth
- If `costBasis` is available, calculate unrealized gains/losses

### Limitations

- Investment data is cached for 15 minutes — prices may not be real-time
- Holdings reflect the last Plaid sync, not live market data
- Not all brokerages provide cost basis data

---

## Income and cash flow analysis

Understand income sources and cash flow patterns.

### Steps

1. **`get_recurring`** (type: "income") — Get regular income streams
2. **`get_transactions`** (category: "INCOME", start_date: 3 months ago) — Get all income transactions
3. **`get_spending_summary`** (period: "last_30d", group_by: "month") — Monthly spending trend
4. **`get_balances`** (type: "checking") — Current cash position

### Analysis

- Identify all income sources (salary, freelance, investments, transfers)
- Calculate average monthly income from transaction history (more accurate than `monthlyIncomeEstimate` for irregular income)
- Compare income to spending for cash flow surplus/deficit
- Check if checking account balances are trending up or down

### For irregular income

- If the user has variable income (flagged in profile annotations or evident from transaction patterns), analyze income variability
- Calculate minimum, average, and maximum monthly income over the available period
- Suggest budgeting based on minimum income for safety

---

## Merchant spending deep dive

Analyze spending at a specific merchant over time.

### Steps

1. **`get_transactions`** (search: "<merchant name>") — Get all transactions for the merchant
2. **`list_annotations`** (scope: "merchant", target_id: "<merchant name>") — Check existing notes
3. **`get_spending_summary`** (period: "this_year", group_by: "merchant") — See where this merchant ranks overall

### Analysis

- Calculate total spent, average transaction amount, frequency
- Identify trends (increasing, decreasing, stable)
- Compare to overall spending in the same category
- Note any unusually large or small transactions

---

## Setting up persistent context

Build a financial profile over the first conversation to enrich future interactions.

### Steps

1. **Read `pane://profile`** — Check for existing model notes
2. Gather context through conversation (income sources, budget targets, financial goals, account purposes)
3. **`write_annotation`** for each useful piece of context:
   - Profile scope for general financial context
   - Account scope for account-specific notes
   - Merchant scope for recurring vendors

### Recommended profile annotations

Write these as you learn them:

- **Income structure**: "Salary: $X biweekly from Employer. Freelance income: variable, ~$Y/month"
- **Budget targets**: "Monthly budget: $X total. Groceries: $Y, Dining: $Z, Entertainment: $W"
- **Financial goals**: "Saving for house down payment, target: $X by end of 2026"
- **Account purposes**: Use account-scoped annotations like "Emergency fund — do not include in spending analysis"
- **Merchant context**: "WeWork is a business expense, not personal spending"

### Maintaining annotations

- Periodically check `list_annotations` to review and clean up stale notes
- Update annotations when the user's circumstances change
- Delete outdated annotations with `delete_annotation`
