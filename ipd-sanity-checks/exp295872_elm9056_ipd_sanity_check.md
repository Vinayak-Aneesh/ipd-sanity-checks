# IPD Sanity Check — Experiment 295872 / ELM 9056

**Date:** 2026-03-09
**Experiment ID:** 295872
**ELM ID:** 9056 (elm9056)
**Region:** United States

---

## Assignment Counts

| Treatment   | Assignments |
|-------------|-------------|
| Control     | 9,233       |
| Treatment-1 | 9,203       |

Assignments are well-balanced (difference of 30, ~0.3%).

---

## IPD Sanity Check Results

| Treatment   | Assignments | Unq Viewed | Total Views | Unq Clicked | Total Clicks | Unq Dismissed | Total Dismissed |
|-------------|-------------|------------|-------------|-------------|--------------|---------------|-----------------|
| Control     | 9,233       | 3,091      | 26,734      | 12          | 13           | 2,551         | 4,266           |
| Treatment-1 | 9,203       | 2,964      | 25,057      | 15          | 16           | 2,483         | 4,146           |

---

## IPD Coverage

| Treatment   | Assignments | Unq Viewed | Coverage | Target  | Gap      |
|-------------|-------------|------------|----------|---------|----------|
| Control     | 9,233       | 3,091      | 33.5%    | >=85%   | -51.5pp  |
| Treatment-1 | 9,203       | 2,964      | 32.2%    | >=85%   | -52.8pp  |

**Status: FAIL** — Coverage is ~33% in both arms, well below the 85% threshold.

---

## Observations

1. **Assignments are well-balanced.** Control (9,233) vs Treatment-1 (9,203) — only a 0.3% difference.
2. **IPD coverage is critically low.** Both arms are at ~33%, far below the 85% target. Roughly two-thirds of assigned companies have never seen the IPD.
3. **High repeat view frequency.** Total views are ~8.6x the unique viewed count, indicating repeated exposure for the same companies.
4. **Click-through is very low.** Only 12–15 unique companies clicked (<0.2% of assignments).
5. **Dismiss rate is meaningful.** ~27–28% of assigned companies dismissed the IPD at least once.
6. **No asymmetry between arms.** Both arms show similar IPD activity patterns, so instrumentation appears correct — the issue is reach, not experiment setup.

---

## SQL Queries Used

### Assignment Table Creation

```sql
DROP TABLE IF EXISTS gbsg_ipd_sandbox.elm9056_assign;

CREATE TABLE gbsg_ipd_sandbox.elm9056_assign AS
SELECT
  a.treatment_name,
  a.id AS qbo_company_id,
  MIN(DATE(a.first_timestamp)) AS first_assignment_date
FROM ixp_dwh.ixp_first_assignment a
JOIN sbseg_dm.qbo_company_status q
  ON a.id = q.qbo_company_id
WHERE a.experiment_id = 295872
  AND q.qbo_region = 'United States'
GROUP BY a.treatment_name, a.id;
```

### IPD Sanity Check

```sql
SELECT
  a.treatment_name,
  COUNT(DISTINCT a.qbo_company_id) AS assignments,
  COUNT(DISTINCT CASE WHEN ipd.action = 'viewed' THEN a.qbo_company_id END) AS unq_viewed,
  SUM(CASE WHEN ipd.action = 'viewed' THEN 1 ELSE 0 END) AS total_views,
  COUNT(DISTINCT CASE WHEN ipd.action = 'clicked' THEN a.qbo_company_id END) AS unq_clicked,
  SUM(CASE WHEN ipd.action = 'clicked' THEN 1 ELSE 0 END) AS total_clicks,
  COUNT(DISTINCT CASE WHEN ipd.action = 'dismissed' THEN a.qbo_company_id END) AS unq_dismissed,
  SUM(CASE WHEN ipd.action = 'dismissed' THEN 1 ELSE 0 END) AS total_dismissed
FROM gbsg_ipd_sandbox.elm9056_assign a
LEFT JOIN sbg_published.crm_company_ipd_detail ipd
  ON a.qbo_company_id = ipd.qbo_company_id
  AND LOWER(ipd.offername) LIKE '%elm9056%'
  AND ipd.action IN ('viewed', 'clicked', 'dismissed')
GROUP BY a.treatment_name
ORDER BY a.treatment_name;
```
