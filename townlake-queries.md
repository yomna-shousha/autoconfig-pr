# Townlake Queries for Autoconfig PR Data

## Table: `workers_ci_pg.public.pull_requests`

### Schema

| Column | Type |
|--------|------|
| `pull_request_id` | bigint |
| `pull_request_url` | varchar |
| `build_id` | bigint |
| `created_on` | timestamp(6) with time zone |
| `deleted_on` | timestamp(6) with time zone |
| `closed_on` | timestamp(6) with time zone |
| `closed_outcome` | varchar |
| `repo_connection_id` | bigint |
| `provider_pull_request_global_id` | varchar |
| `type` | varchar (includes `'autoconfig'`) |
| `merge_commit_hash` | varchar |
| `source_branch` | varchar |

---

## Autoconfig PR Daily Metrics Query

Tracks autoconfig PRs - counting how many are merged, closed without merge, or still open per day.

```sql
SELECT 
  DATE_TRUNC('day', created_on) AS created_date,
  SUM(CASE WHEN closed_on IS NOT NULL AND closed_outcome = 'merge' THEN 1 ELSE 0 END) AS merged_count,
  SUM(CASE WHEN closed_on IS NOT NULL AND closed_outcome = 'close_without_merge' THEN 1 ELSE 0 END) AS close_without_merge_count,
  SUM(CASE WHEN closed_on IS NULL THEN 1 ELSE 0 END) AS open_count
FROM workers_ci_pg.public.pull_requests
WHERE type = 'autoconfig'
  AND created_on >= TIMESTAMP '2026-01-01 00:00:00'
  AND deleted_on IS NULL
GROUP BY 1
ORDER BY 1 ASC
```

---

## Full Query with Outer Wrapper (for Superset)

```sql
SELECT 
  date_trunc('day', CAST(created_date AS TIMESTAMP)) AS created_date, 
  sum(open_count) AS "SUM(open_count)", 
  sum(merged_count) AS "SUM(merged_count)", 
  sum(close_without_merge_count) AS "SUM(close_without_merge_count)" 
FROM (
  SELECT
    DATE_TRUNC('day', created_on) AS created_date,
    SUM(CASE 
      WHEN closed_on IS NOT NULL AND closed_outcome = 'merge' THEN 1 ELSE 0
    END) AS merged_count,
    SUM(CASE 
      WHEN closed_on IS NOT NULL AND closed_outcome = 'close_without_merge' THEN 1 ELSE 0
    END) AS close_without_merge_count,
    SUM(CASE 
      WHEN closed_on IS NULL THEN 1 ELSE 0
    END) AS open_count
  FROM 
    workers_ci_pg.public.pull_requests
  WHERE 
    type = 'autoconfig'
    AND created_on >= TIMESTAMP '2026-01-01 00:00:00'
    AND deleted_on IS NULL
  GROUP BY 1
  ORDER BY 1 ASC
) AS virtual_table 
GROUP BY date_trunc('day', CAST(created_date AS TIMESTAMP)) 
ORDER BY "SUM(open_count)" DESC
LIMIT 10000;
```

---

## Useful Exploration Queries

```sql
-- Check distinct PR types
SELECT DISTINCT type, COUNT(*) as cnt
FROM workers_ci_pg.public.pull_requests
GROUP BY type;

-- Check distinct closed_outcome values
SELECT DISTINCT closed_outcome, COUNT(*) as cnt
FROM workers_ci_pg.public.pull_requests
GROUP BY closed_outcome;
```

---

## Other Tables in `workers_ci_pg`

| Table | Purpose |
|-------|---------|
| `builds` | CI build records |
| `build_artifacts` | Build output files |
| `build_benchmarks` | Performance metrics |
| `build_errors` | Build failure info |
| `build_hardware` | Hardware specs used |
| `build_images` | Container/build images |
| `build_settings` | Build configurations |
| `build_tokens` | Auth tokens for builds |
| `build_trigger_metadata` | What triggered builds |
| `pull_requests` | PR tracking |
| `pull_request_comments` | PR comments |
| `repo_connections` | Git repo connections |
| `triggers` | Build triggers |
| `environment_variables` | Env vars for builds |
| `cloudchamber_apps` | Cloudchamber deployments |
| `examples` | Example projects |
| `account_limits` | Account-level limits |

---

## DESCRIBE Queries for All `workers_ci_pg` Tables

Run these on Townlake to get the full schema of every table:

```sql
DESCRIBE workers_ci_pg.public.builds;
DESCRIBE workers_ci_pg.public.build_artifacts;
DESCRIBE workers_ci_pg.public.build_benchmarks;
DESCRIBE workers_ci_pg.public.build_errors;
DESCRIBE workers_ci_pg.public.build_hardware;
DESCRIBE workers_ci_pg.public.build_images;
DESCRIBE workers_ci_pg.public.build_settings;
DESCRIBE workers_ci_pg.public.build_tokens;
DESCRIBE workers_ci_pg.public.build_trigger_metadata;
DESCRIBE workers_ci_pg.public.pull_requests;
DESCRIBE workers_ci_pg.public.pull_request_comments;
DESCRIBE workers_ci_pg.public.repo_connections;
DESCRIBE workers_ci_pg.public.triggers;
DESCRIBE workers_ci_pg.public.environment_variables;
DESCRIBE workers_ci_pg.public.cloudchamber_apps;
DESCRIBE workers_ci_pg.public.examples;
DESCRIBE workers_ci_pg.public.account_limits;
```

---

## Access Pending

| Table | Link |
|-------|------|
| `prod_cf_pg.public.cf_billing` | https://lifeguard.townlake.cfdata.org/ui/public/request-review?table=prod_cf_pg.public.cf_billing |
| `edgeworker_pg.public.worker_deployment` | https://lifeguard.townlake.cfdata.org/ui/public/request-review?table=edgeworker_pg.public.worker_deployment |
| `edgeworker_pg.public.worker_deployment_branch` | https://lifeguard.townlake.cfdata.org/ui/public/request-review?table=edgeworker_pg.public.worker_deployment_branch |
