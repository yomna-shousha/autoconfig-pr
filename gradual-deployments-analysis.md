# Gradual Deployments Analysis

## Summary

**Problem 1: People don't know the feature exists** - VALIDATED
**Problem 2: People are confused by the UI** - PARTIALLY VALIDATED (abandonment, not active user confusion)

---

## Key Metrics

| Metric | Value | Notes |
|--------|-------|-------|
| Total accounts with deployments | 4,190,348 | |
| Total branch entries | ~500M | |
| Single version deployments (100%) | 500,029,967 | **99.97%** |
| Deployments with 2+ branches | 139,835 | **<0.03% adoption** |
| 0% staged versions | 27,892 | Versions staged but never promoted |
| Active 0% staged (is_latest=true) | 397 | Currently staged |
| Abandoned 0% (is_latest=false) | 27,504 | **98.6% never promoted** |

---

## Percentage Distribution

```sql
SELECT percentage, COUNT(*) as count
FROM edgeworker_pg.public.worker_deployment_branch
GROUP BY percentage
ORDER BY count DESC
LIMIT 20;
```

| Percentage | Count | Meaning |
|------------|-------|---------|
| 100% | 500,029,967 | Single version (no gradual) |
| 50% | 32,492 | 50/50 split |
| 90% | 29,289 | Safe rollout (majority) |
| 10% | 29,289 | Safe rollout (canary) |
| 0% | 27,897 | Staged but no traffic |
| 75% | 17,354 | |
| 25% | 17,354 | |
| 1% | 16,338 | Canary |
| 99% | 16,338 | Canary |
| 99.95% | 4,781 | Very cautious canary |
| 0.05% | 4,781 | Very cautious canary |

---

## Active Gradual Deployment Patterns

From 100 sampled active gradual deployments (`is_latest=true`, 2+ branches, no 0%):

| Pattern | Approx % | Meaning |
|---------|----------|---------|
| [90.0, 10.0] | ~85% | **Most common** - cautious rollout |
| [50.0, 50.0] | ~5% | A/B testing |
| [99.0, 1.0] | ~2% | Canary |
| [80.0, 20.0] | ~3% | Moderate rollout |
| Custom splits | ~5% | Various (62/38, 70/30, etc.) |

**Insight**: Users who find the feature use it correctly. 90/10 is the dominant pattern.

---

## Abandoned Gradual Deployments

### Age of 0% staged versions

```sql
SELECT 
  CASE 
    WHEN d.created_on >= CURRENT_TIMESTAMP - INTERVAL '7' DAY THEN 'last_7_days'
    WHEN d.created_on >= CURRENT_TIMESTAMP - INTERVAL '30' DAY THEN 'last_30_days'
    WHEN d.created_on >= CURRENT_TIMESTAMP - INTERVAL '90' DAY THEN 'last_90_days'
    ELSE 'older_than_90_days'
  END as age_bucket,
  COUNT(*) as count
FROM edgeworker_pg.public.worker_deployment_branch b
JOIN edgeworker_pg.public.worker_deployment d ON b.deployment_id = d.deployment_id
WHERE b.percentage = 0
GROUP BY 1
ORDER BY 1;
```

| Age | Count | % |
|-----|-------|---|
| Last 7 days | 1,123 | 4% |
| Last 30 days | 2,936 | 11% |
| Last 90 days | 4,217 | 15% |
| **Older than 90 days** | **19,624** | **70%** |

### Are they still active?

```sql
SELECT d.is_latest, COUNT(*) as count
FROM edgeworker_pg.public.worker_deployment_branch b
JOIN edgeworker_pg.public.worker_deployment d ON b.deployment_id = d.deployment_id
WHERE b.percentage = 0
GROUP BY 1;
```

| is_latest | Count | % |
|-----------|-------|---|
| false | 27,504 | **98.6%** |
| true | 397 | 1.4% |

**Insight**: 70% of 0% versions are older than 90 days and 98.6% are not the latest deployment. People staged a version, never promoted it, then did a regular deployment instead.

---

## 0% Versions are Intentionally Staged

```sql
SELECT 
  CASE 
    WHEN max_pct = 100 THEN 'paired_with_100'
    ELSE 'no_100_sibling'
  END as status,
  COUNT(*) as count
FROM (
  SELECT b.deployment_id, MAX(b2.percentage) as max_pct
  FROM edgeworker_pg.public.worker_deployment_branch b
  JOIN edgeworker_pg.public.worker_deployment_branch b2 
    ON b.deployment_id = b2.deployment_id AND b.branch_id != b2.branch_id
  WHERE b.percentage = 0
  GROUP BY b.deployment_id
) x
GROUP BY 1;
```

| Status | Count |
|--------|-------|
| paired_with_100 | 27,892 (99.98%) |
| no_100_sibling | ~5 |

Almost all 0% branches are paired with a 100% version - this is the expected "staged" pattern.

---

## Monthly Trend of 0% Staged Versions

```sql
SELECT 
  DATE_TRUNC('month', d.created_on) as month,
  COUNT(*) as zero_percent_count
FROM edgeworker_pg.public.worker_deployment_branch b
JOIN edgeworker_pg.public.worker_deployment d ON b.deployment_id = d.deployment_id
WHERE b.percentage = 0
GROUP BY 1
ORDER BY 1 DESC
LIMIT 12;
```

| Month | Count |
|-------|-------|
| Feb 2026 | 3,568 |
| Jan 2026 | 3,052 |
| Dec 2025 | 1,641 |
| Nov 2025 | 1,755 |
| Oct 2025 | 2,859 |
| Sep 2025 | 3,106 |
| Aug 2025 | 2,774 |
| Jul 2025 | 1,619 |
| Jun 2025 | 1,156 |
| May 2025 | 869 |
| Apr 2025 | 1,046 |
| Mar 2025 | 829 |

**Insight**: Numbers are increasing (3,568 in Feb vs ~1,000 in early 2025). More people trying gradual deployments but abandoning.

---

## Version Pairs in Gradual Deployments

Every gradual deployment uses **two different version_tags**. Sample:

| deployment_id | version_tag | percentage |
|---------------|-------------|------------|
| 210789646 | b80eae95-... | 90 |
| 210789646 | 86cb8841-... | 10 |
| 257870346 | 62be961f-... | 90 |
| 257870346 | de40424b-... | 10 |
| 397837357 | 243fe4e4-... | 50 |
| 397837357 | 053e2f22-... | 50 |

**Note**: To determine if users deploy current→new vs two-new-versions, we'd need to compare against the previous deployment's version (not available in current query).

---

## Queries That Timed Out

These queries hit idle transaction timeout (~6-10 min):

```sql
-- Unique accounts using gradual deployments (historically)
SELECT COUNT(DISTINCT account_id) as accounts_using_gradual
FROM (
  SELECT account_id
  FROM edgeworker_pg.public.worker_deployment_branch
  GROUP BY deployment_id, account_id
  HAVING COUNT(branch_id) > 1
) AS gradual_users;

-- Power users (accounts with multiple gradual deployments)
SELECT gradual_deployment_count, COUNT(*) as accounts
FROM (
  SELECT d.account_id, COUNT(DISTINCT d.deployment_id) as gradual_deployment_count
  FROM edgeworker_pg.public.worker_deployment d
  JOIN edgeworker_pg.public.worker_deployment_branch b ON d.deployment_id = b.deployment_id
  GROUP BY d.account_id, d.deployment_id
  HAVING COUNT(b.branch_id) > 1
) per_account
GROUP BY gradual_deployment_count
ORDER BY gradual_deployment_count DESC;

-- Recent gradual users (last 30 days)
SELECT COUNT(DISTINCT account_id) as recent_gradual_users
FROM (
  SELECT d.account_id
  FROM edgeworker_pg.public.worker_deployment d
  JOIN edgeworker_pg.public.worker_deployment_branch b ON d.deployment_id = b.deployment_id
  WHERE d.created_on >= CURRENT_TIMESTAMP - INTERVAL '30' DAY
  GROUP BY d.account_id, d.deployment_id
  HAVING COUNT(b.branch_id) > 1
) x;
```

---

## Conclusions

### Problem 1: Feature Awareness - VALIDATED
- **<0.03%** of deployments use gradual rollouts
- 99.97% of branch entries are single-version (100%)

### Problem 2: UI Confusion - PARTIALLY VALIDATED
- **~27,500 abandoned gradual deployments** (staged at 0%, never promoted)
- 98.6% of 0% versions are on non-latest deployments (user gave up and did regular deploy)
- BUT: Active users show correct patterns (90/10, 50/50) - not confused once they use it

### Recommendations
1. **Discoverability**: Surface gradual deployments more prominently in UI
2. **Onboarding**: Add tooltips/guidance when user stages a version at 0%
3. **Follow-up**: Track why staged versions are abandoned (need Amplitude/UI event data)

---

## Data Sources

- `edgeworker_pg.public.worker_deployment` - deployment metadata
- `edgeworker_pg.public.worker_deployment_branch` - branch/version split data

## Access Pending

| Table | Link |
|-------|------|
| `prod_cf_pg.public.cf_billing` | https://lifeguard.townlake.cfdata.org/ui/public/request-review?table=prod_cf_pg.public.cf_billing |

---

## Open Questions

1. **Are users deploying current→new or two-new-versions?** Need to compare version_tag against previous deployment
2. **Why do users abandon?** Need Amplitude/UI event data to see user journey
3. **Contract vs self-serve adoption?** Need cf_billing access for customer_type
