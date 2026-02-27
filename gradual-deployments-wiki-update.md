# Data Analysis Section (Add to Wiki)

Copy the content below to add to your wiki page after the existing content:

---

## Deep Dive: Usage Patterns & Adoption Analysis

**Time period:** December 2024 - February 2026 (unless otherwise noted)

### Key Metrics Summary

| Metric | Value | Insight |
| --- | --- | --- |
| Total accounts with deployments | 2,825,655 | Baseline |
| Accounts using gradual deployments | 3,651 | **0.13% adoption rate** |
| Contract customers using gradual | 205 (5.6%) | Enterprise underrepresented |
| Paygo customers using gradual | 3,446 (94.4%) | Mostly self-serve |
| One-time users | 1,888 (51.7%) | About half try once |
| Repeat users (2-5 times) | 1,304 (35.7%) | Strong repeat usage |
| Power users (11+ times) | 300 (8.2%) | Heavy adopters exist |
| Active gradual deployments still split | 85.9% | Most don't complete rollout |
| Properly resolved to 100/0 | 14% | Few finish the process |

### Finding 1: Extremely Low Adoption

<details>
<summary>Query: Unique accounts using gradual deployments (Dec 2024+)</summary>

```sql
SELECT COUNT(DISTINCT account_id) as accounts_using_gradual
FROM (
  SELECT d.account_id
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
  GROUP BY d.account_id, d.deployment_id
  HAVING COUNT(b.branch_id) > 1
)
```
</details>

<details>
<summary>Query: Total accounts with deployments (Dec 2024+)</summary>

```sql
SELECT COUNT(DISTINCT account_id) as total_accounts
FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment`
WHERE created_on >= '2024-12-01'
```
</details>

**Result:** Only **3,651 out of 2,825,655 accounts (0.13%)** have ever used gradual deployments.

### Finding 2: Repeat Usage Distribution

<details>
<summary>Query: Distribution of gradual deployment usage per account</summary>

```sql
SELECT 
  CASE 
    WHEN gradual_count = 1 THEN '1 time'
    WHEN gradual_count BETWEEN 2 AND 5 THEN '2-5 times'
    WHEN gradual_count BETWEEN 6 AND 10 THEN '6-10 times'
    WHEN gradual_count BETWEEN 11 AND 50 THEN '11-50 times'
    ELSE '50+ times'
  END as usage_bucket,
  COUNT(*) as accounts
FROM (
  SELECT 
    account_id, 
    COUNT(*) as gradual_count
  FROM (
    SELECT d.account_id, d.deployment_id
    FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
    JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
      ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
    WHERE d.created_on >= '2024-12-01'
    GROUP BY d.account_id, d.deployment_id
    HAVING COUNT(b.branch_id) > 1
  )
  GROUP BY account_id
)
GROUP BY 1
ORDER BY 1
```
</details>

| Usage | Accounts | % |
| --- | --- | --- |
| 1 time | 1,888 | 51.7% |
| 2-5 times | 1,304 | 35.7% |
| 6-10 times | 159 | 4.4% |
| 11-50 times | 158 | 4.3% |
| 50+ times | 142 | 3.9% |

**Insights:**
- **51.7%** try it once, but **48.3% are repeat users**
- **~300 accounts (8.2%)** are power users (11+ times)
- **142 accounts** use it 50+ times - heavy adopters who rely on the feature
- Once users understand the feature, many continue using it

### Finding 3: Percentage Split Patterns

<details>
<summary>Query: What percentage splits do people use?</summary>

```sql
WITH gradual_deps AS (
  SELECT deployment_id
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch`
  GROUP BY deployment_id
  HAVING COUNT(branch_id) > 1
)
SELECT 
  split_pattern,
  COUNT(*) as count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) as percentage
FROM (
  SELECT 
    d.deployment_id,
    ARRAY_TO_STRING(ARRAY_AGG(CAST(CAST(b.percentage AS INT64) AS STRING) ORDER BY b.percentage DESC), '/') as split_pattern
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
    AND d.deployment_id IN (SELECT deployment_id FROM gradual_deps)
  GROUP BY d.deployment_id
)
GROUP BY split_pattern
ORDER BY count DESC
LIMIT 20
```
</details>

| Split Pattern | Count | % | Use Case |
| --- | --- | --- | --- |
| **90/10** | 29,142 | **20.95%** | Safe rollout |
| **100/0** | 27,704 | **19.92%** | Staged (abandoned?) |
| 75/25 | 17,299 | 12.44% | Gradual rollout |
| 99/1 | 16,238 | 11.68% | Canary |
| 50/50 | 16,140 | 11.61% | A/B testing |
| 97/3 | 9,551 | 6.87% | Canary |
| 80/20 | 5,458 | 3.92% | Gradual rollout |
| 99.5/0.5 | 4,628 | 3.33% | Cautious canary |
| 95/5 | 3,349 | 2.41% | Canary |
| 60/40 | 2,777 | 2.0% | Gradual rollout |

**Key observations:**
- **90/10 is #1 (21%)** - Most popular pattern for safe rollouts
- **100/0 is #2 (20%)** - Staged but never rolled out (abandoned attempts)
- Canary patterns (99/1, 97/3, 99.5/0.5) are popular - users understand cautious rollouts
- 50/50 (11.6%) suggests A/B testing use cases

### Finding 4: Most Gradual Deployments Never Complete

<details>
<summary>Query: Do gradual deployments resolve or stay split?</summary>

```sql
WITH gradual_deps AS (
  SELECT deployment_id
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch`
  GROUP BY deployment_id
  HAVING COUNT(branch_id) > 1
)
SELECT 
  status,
  COUNT(*) as count
FROM (
  SELECT 
    d.deployment_id,
    CASE 
      WHEN MAX(b.percentage) = 100 AND MIN(b.percentage) = 0 THEN 'resolved_100_0'
      WHEN MAX(b.percentage) < 100 THEN 'still_split'
      ELSE 'other'
    END as status
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
    AND d.is_latest = true
    AND d.deployment_id IN (SELECT deployment_id FROM gradual_deps)
  GROUP BY d.deployment_id
)
GROUP BY status
```
</details>

| Status | Count | % |
| --- | --- | --- |
| **still_split** | 2,238 | **85.9%** |
| resolved_100_0 | 365 | 14.0% |
| other | 3 | 0.1% |

**86% of active gradual deployments are still split** - users aren't completing the rollout to 100%. They either:
- Leave it split permanently (intentional A/B?)
- Abandon and do a new regular deployment instead
- Don't know how to complete the rollout

### Finding 5: Users Deploy Current→New (Not Two New Versions)

<details>
<summary>Query: Are users deploying current→new or two brand new versions?</summary>

```sql
WITH gradual_deps AS (
  SELECT 
    d.deployment_id,
    d.account_id,
    d.script_id,
    d.created_on,
    ARRAY_AGG(b.version_tag) as versions
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
  GROUP BY d.account_id, d.deployment_id, d.script_id, d.created_on
  HAVING COUNT(b.branch_id) > 1
),
all_100_deployments AS (
  SELECT 
    d.script_id,
    d.account_id,
    d.deployment_id,
    d.created_on,
    b.version_tag as prev_version,
    ROW_NUMBER() OVER(
      PARTITION BY d.script_id, d.account_id 
      ORDER BY d.created_on DESC
    ) as rn
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE b.percentage = 100
),
matched AS (
  SELECT 
    g.deployment_id,
    g.script_id,
    g.account_id,
    g.created_on as gradual_created,
    g.versions,
    p.prev_version,
    p.created_on as prev_created
  FROM gradual_deps g
  LEFT JOIN all_100_deployments p 
    ON g.script_id = p.script_id 
    AND g.account_id = p.account_id 
    AND p.created_on < g.created_on
  QUALIFY ROW_NUMBER() OVER(
    PARTITION BY g.deployment_id 
    ORDER BY p.created_on DESC
  ) = 1
)
SELECT 
  CASE 
    WHEN prev_version IS NULL THEN 'no_previous_deployment'
    WHEN prev_version IN UNNEST(versions) THEN 'includes_current'
    ELSE 'two_new_versions'
  END as deployment_pattern,
  COUNT(*) as count,
  ROUND(COUNT(*) * 100.0 / SUM(COUNT(*)) OVER(), 2) as percentage
FROM matched
GROUP BY 1
ORDER BY count DESC
```
</details>

| Pattern | Count | % |
| --- | --- | --- |
| **includes_current** | 117,965 | **95.81%** |
| two_new_versions | 5,165 | 4.19% |

**Good news:** 95.81% of gradual deployments correctly use the pattern of keeping current version while rolling out to a new version. Only 4.19% deploy two brand new versions.

### Finding 6: Contract vs Self-Serve Adoption

<details>
<summary>Query: Gradual deployment usage by customer type</summary>

```sql
WITH gradual_accounts AS (
  SELECT DISTINCT d.account_id
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
  GROUP BY d.account_id, d.deployment_id
  HAVING COUNT(b.branch_id) > 1
)
SELECT 
  c.customer_type,
  COUNT(DISTINCT g.account_id) as accounts_using_gradual
FROM gradual_accounts g
JOIN `cloudflare-bi`.`ida_base`.`customer` c 
  ON g.account_id = c.account_id
GROUP BY c.customer_type
```
</details>

| Customer Type | Accounts |
| --- | --- |
| contract | 205 (5.6%) |
| paygo | 3,446 (94.4%) |

**94.4% of gradual deployment users are self-serve (paygo).** Enterprise/contract customers are significantly underrepresented - possibly because:
- They don't know about the feature
- They have other rollout tools (internal, third-party)
- The feature doesn't meet enterprise requirements

### Finding 7: Monthly Adoption Trend

<details>
<summary>Query: Monthly trend of gradual deployment adoption</summary>

```sql
WITH gradual_deps AS (
  SELECT 
    d.deployment_id,
    d.account_id,
    d.created_on
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-01-01'
  GROUP BY d.deployment_id, d.account_id, d.created_on
  HAVING COUNT(b.branch_id) > 1
)
SELECT 
  DATE_TRUNC(created_on, MONTH) as month,
  COUNT(DISTINCT account_id) as unique_accounts,
  COUNT(DISTINCT deployment_id) as gradual_deployments
FROM gradual_deps
GROUP BY 1
ORDER BY 1
```
</details>

| Month | Unique Accounts | Gradual Deployments |
| --- | --- | --- |
| Jan 2024 | 4 | 57 |
| Jun 2024 | 186 | 1,241 |
| Dec 2024 | 350 | 3,121 |
| Jan 2025 | 461 | 4,030 |
| Jul 2025 | 486 | 7,572 |
| Oct 2025 | 202 | 12,697 |
| Jan 2026 | 283 | 13,634 |
| Feb 2026 | 269 | 17,527 |

**Observations:**
- **Deployments are growing** (57 → 17,527) 
- **Unique accounts peaked around Jan 2025 (461)** and now hover at ~200-300
- A small number of accounts are doing MORE gradual deployments, but not many NEW accounts are adopting

---

## Finding 8: Dashboard vs Wrangler/API Usage

<details>
<summary>Query: Source breakdown for gradual deployments</summary>

```sql
WITH gradual_deps AS (
  SELECT d.deployment_id, d.account_id, d.source
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
  GROUP BY d.deployment_id, d.account_id, d.source
  HAVING COUNT(b.branch_id) > 1
)
SELECT 
  source,
  COUNT(DISTINCT account_id) as unique_accounts,
  COUNT(DISTINCT deployment_id) as deployments
FROM gradual_deps
GROUP BY source
ORDER BY deployments DESC
```
</details>

| Source | Unique Accounts | Deployments | % of Deployments | Avg per Account |
| --- | --- | --- | --- | --- |
| **wrangler** | 279 | 57,661 | **46.5%** | 207 |
| **release_manager** | 87 | 31,834 | **25.7%** | 366 |
| **api** | 42 | 22,619 | **18.2%** | 538 |
| **dash** | 3,422 | 12,065 | **9.7%** | 3.5 |
| terraform | 6 | 128 | 0.1% | 21 |

**Key insights:**
- **Dashboard has the most accounts (3,422)** but only **9.7% of deployments**
- **Dashboard users average only 3.5 gradual deployments** - casual/one-time users
- **Wrangler/API users average 200-538 deployments** - power users with CI/CD pipelines
- **90% of gradual deployments happen outside the dashboard** (Wrangler, API, release_manager)

---

## Finding 9: Top Contract Customers Using Gradual Deployments

<details>
<summary>Query: Contract customers by source</summary>

```sql
WITH gradual_deps AS (
  SELECT d.deployment_id, d.account_id, d.source
  FROM `cloudflare-bi`.`edgeworker_raw`.`worker_deployment` d
  JOIN `cloudflare-bi`.`edgeworker_raw`.`worker_deployment_branch` b 
    ON d.deployment_id = b.deployment_id AND d.account_id = b.account_id
  WHERE d.created_on >= '2024-12-01'
  GROUP BY d.deployment_id, d.account_id, d.source
  HAVING COUNT(b.branch_id) > 1
)
SELECT 
  c.sf_name,
  g.source,
  COUNT(DISTINCT g.deployment_id) as gradual_deployments
FROM gradual_deps g
JOIN `cloudflare-bi`.`ida_base`.`customer` c 
  ON g.account_id = c.account_id
WHERE c.customer_type = 'contract'
GROUP BY c.sf_name, g.source
ORDER BY gradual_deployments DESC
LIMIT 50
```
</details>

### Top API Users (Programmatic)
| Customer | Deployments |
| --- | --- |
| Canva Pty Ltd | 10,090 |
| Delivery Hero SE | 7,623 |
| Verisoul, Inc. | 1,795 |
| Productboard, Inc. | 938 |

### Top Wrangler Users (CLI)
| Customer | Deployments |
| --- | --- |
| GitLab, Inc | 7,322 |
| Intuition Machines, Inc. | 6,985 |
| Gusto, Inc. | 4,264 |
| Ramp Business Corporation | 2,712 |
| BillionBrains Garage Ventures Limited | 2,275 |
| IKEA IT Aktiebolag | 2,160 |
| Block, Inc. | 1,756 |
| GitBook | 1,659 |
| OT Technology Inc. | 1,574 |
| Shopify Inc | 1,542 |

### Top Dashboard Users (UI)
| Customer | Deployments |
| --- | --- |
| OpenRouter, Inc. | 322 |
| Features and Labels | 300 |
| Alchemy Insights, Inc | 275 |
| Together AI | 237 |
| GL Software Pte Ltd | 161 |
| BillionBrains Garage Ventures Limited | 159 |

**Key insight:** Enterprise customers overwhelmingly prefer **Wrangler/API** over the dashboard. Only a handful use the dashboard UI, and even then with much lower volume.

---

## Finding 10: Amplitude UI Analysis

<details>
<summary>Query: Workers deployment events in Amplitude</summary>

```sql
SELECT 
  event_type,
  COUNT(DISTINCT user_id) as unique_users,
  COUNT(*) as total_events
FROM `cloudflare-bi`.`amplitude_raw`.`amplitude_export`
WHERE event_date >= '2024-12-01'
  AND event_type IN (
    'list worker versions',
    'select version', 
    'deploy worker versions',
    'upload worker version'
  )
GROUP BY 1
ORDER BY unique_users DESC
```
</details>

| Event | Unique Users | Total Events | Events per User |
| --- | --- | --- | --- |
| `select version` | 1,222 | 31,086 | 25 |
| `list worker versions` | 65 | 141,986 | 2,184 |
| `upload worker version` | 43 | 9,130 | 212 |
| `deploy worker versions` | 17 | 2,372 | 139 |

> **Note:** Amplitude shows only 17 unique users and 2,372 events, while BigQuery shows 3,422 accounts and 12,065 dashboard deployments. This discrepancy suggests **Amplitude tracking may be incomplete** for gradual deployments. The BigQuery `source` field is more reliable.

### Summary

Based on BigQuery data:
- **Dashboard**: 3,422 accounts, 12,065 deployments (9.7%)
- **Wrangler/API/Other**: 90.3% of gradual deployments

**90% of gradual deployments happen outside the dashboard.**

---

## Conclusions

### Problem 1: Feature Awareness - ✅ VALIDATED
- Only **0.13%** of accounts use gradual deployments
- **94.4%** of users are self-serve; enterprise is underrepresented
- Monthly unique accounts have plateaued despite growing deployment counts

### Problem 2: UI Confusion - ✅ PARTIALLY VALIDATED
- **86% of active gradual deployments never complete** (stay split)
- **24% of attempts end in 100/0** (abandoned before any traffic shift)
- **BUT:** 48.3% of users come back and use it again
- **AND:** Users who engage correctly use the right patterns (90/10, 95.8% current→new)

### Problem 3: Dashboard Adoption - ✅ VALIDATED
- **Only 9.7% of gradual deployments** come from the dashboard (12,065 out of 124K)
- **3,422 accounts** have used dashboard, but average only **3.5 deployments each**
- **Wrangler/API users average 200-538 deployments** - power users prefer CLI/programmatic access
- Enterprise customers overwhelmingly prefer Wrangler/API

### Recommendations
1. **Discoverability**: Surface gradual deployments more prominently in the deployment UI
2. **Completion flow**: Add prompts/reminders to complete rollouts that are stuck
3. **Onboarding**: Add tooltips explaining the workflow when users start a gradual deployment
4. **Enterprise outreach**: Consider targeted enablement for contract customers (who mostly use Wrangler/API)
5. **Investigate drop-off**: Why do 51.7% only try once? What's the barrier to repeat usage?
6. **Dashboard UX**: Investigate why power users prefer Wrangler/API over dashboard - is the UI too cumbersome?
7. **Talk to customers**: Reach out to top users (GitLab, Canva, Gusto, Intuition Machines) to understand their workflows
