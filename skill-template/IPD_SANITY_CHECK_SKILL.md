---
name: ipd-sanity-check
description: Run an IPD sanity check for an experiment on Databricks. Use when the user asks to run an IPD sanity check, IPD validation, or experiment IPD verification. Requires an Experiment ID and ELM ID as inputs.
---

# IPD Sanity Check

Run an IPD sanity check for an experiment using Databricks SQL via the `user-databricks-mcp` MCP server.

## Required Inputs

| Input | Example | Used In |
|-------|---------|---------|
| **Experiment ID** | `295872` | Assignment filter: `experiment_id = [XXXXX]` |
| **ELM ID** | `9056` | Table name, offername filter: `elm[XXXX]` |

## Workflow

### Step 0 — Authenticate

Call the `authenticate` tool on `user-databricks-mcp`. If `auth_required: true`, present the auth URL to the user and wait for confirmation before proceeding.

### Step 1 — Create Assignment Table

- **Table**: `gbsg_ipd_sandbox.elm[XXXX]_assign`
- Drop if already exists, then create.

```sql
DROP TABLE IF EXISTS gbsg_ipd_sandbox.elm[XXXX]_assign;

CREATE TABLE gbsg_ipd_sandbox.elm[XXXX]_assign AS
SELECT
  a.treatment_name,
  a.id AS qbo_company_id,
  MIN(DATE(a.first_timestamp)) AS first_assignment_date
FROM ixp_dwh.ixp_first_assignment a
JOIN sbseg_dm.qbo_company_status q
  ON a.id = q.qbo_company_id
WHERE a.experiment_id = [XXXXX]
  AND q.qbo_region = 'United States'
GROUP BY a.treatment_name, a.id;
```

After creation, run a quick count by `treatment_name` to confirm balanced arms:

```sql
SELECT treatment_name, COUNT(*) AS cnt
FROM gbsg_ipd_sandbox.elm[XXXX]_assign
GROUP BY treatment_name
ORDER BY treatment_name;
```

### Step 2 — IPD Sanity Check Query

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
FROM gbsg_ipd_sandbox.elm[XXXX]_assign a
LEFT JOIN sbg_published.crm_company_ipd_detail ipd
  ON a.qbo_company_id = ipd.qbo_company_id
  AND LOWER(ipd.offername) LIKE '%elm[XXXX]%'
  AND ipd.action IN ('viewed', 'clicked', 'dismissed')
GROUP BY a.treatment_name
ORDER BY a.treatment_name;
```

Key points:
- Use `LEFT JOIN` so assignment counts include companies with no IPD activity.
- Filter IPDs in the `ON` clause (not `WHERE`) to preserve the left join.
- **Note**: `sbg_published.crm_company_ipd_detail` is refreshed by a daily ETL run. If the table is temporarily unavailable (TABLE_OR_VIEW_NOT_FOUND), it may be mid-refresh. Wait and retry, or fall back to `sbg_published.crm_company_ipd_detail_vij` which has the same schema.

## Output Format

**IMPORTANT**: Always show full offer IDs (e.g., `44c919c0-eb26-11f0-a6ac-a11db9cc8d6c`), never truncated. Always show full column names, access point names, and text — do not abbreviate to save space.

Access point names must be sourced from `sbg_published.crm_company_ipd_detail.accesspointname`, not derived from priority codes or copy_data.

Present results as a **table with treatment arms as rows** and metrics as columns:

```
| Treatment   | Assignments | Unq Viewed | Total Views | Unq Clicked | Total Clicks | Unq Dismissed | Total Dismissed |
|-------------|-------------|------------|-------------|-------------|--------------|---------------|-----------------|
| Control     | ...         | ...        | ...         | ...         | ...          | ...           | ...             |
| Treatment-1 | ...         | ...        | ...         | ...         | ...          | ...           | ...             |
```

After the table, provide brief observations:
- Whether assignments are balanced across arms
- IPD delivery rate (viewed / assignments)
- Any red flags (e.g., one arm has zero IPD activity, large asymmetry)

---

## Step 3 — Coverage Evaluation & Deep Diagnostics

After Step 2, compute the **IPD coverage rate** per arm:

```
coverage = unq_viewed / assignments
```

### Decision Gate

- **If coverage < 85% on any arm**: Inform the user that coverage is below threshold and **automatically proceed** to the three diagnostic checks below.
- **If coverage >= 85%**: Ask the user: *"Coverage looks healthy (≥ 85%). Would you still like me to run the three deep diagnostic checks (targeting attributes, QRS model usage, assignment pollution)?"*
  - If user says yes → proceed with all three checks.
  - If user says no → end the sanity check.

Before running Checks 0–3, **ask the user to provide**:
1. **Control offer ID(s)** and **Treatment offer ID(s)** (these are encrypted-looking strings like `57td3x...`, found in the `offerid` column of `sbg_published.crm_company_ipd_detail`).
2. **Workbook link or expected targeting attributes** (Google Drive link or pasted attribute list from the experiment design workbook).

Wait for the user to supply these before proceeding.

---

### Check 0 — Offer Publish Status

**Purpose**: Verify all offers are published and live. Unpublished (Draft) offers will never be served to users and are a common cause of zero-view offers.

**Data source**: `ued_pzn_campgn_mgmt_dwh.offer` table, `status` column.

```sql
SELECT
  id AS offer_id,
  name AS offer_name,
  status
FROM ued_pzn_campgn_mgmt_dwh.offer
WHERE id IN ('[OFFER_ID_1]', '[OFFER_ID_2]', ...)
ORDER BY status, id;
```

**How to interpret**:
- **`Published`**: The offer is live and can be served. This is the expected state.
- **Any other status (e.g., `Draft`, `Paused`, `Archived`)**: The offer is **not** live. Flag it immediately — it will never generate views. This is a critical setup issue.

Run this check **first** before the other diagnostics. If offers are in Draft, that directly explains zero views and should be flagged as the primary issue.

---

### Check 1 — Targeting Attributes Comparison

**Purpose**: Verify the IPD offer is configured with the correct audience targeting attributes, matching what the experiment workbook specifies.

**Data source**: `ued_pzn_campgn_mgmt_dwh.offer` table, `copy_data` column.

**Join key**: `ued_pzn_campgn_mgmt_dwh.offer.id` = the `offerid` from `sbg_published.crm_company_ipd_detail`.

```sql
SELECT
  id AS offer_id,
  copy_data
FROM ued_pzn_campgn_mgmt_dwh.offer
WHERE id IN ('[CONTROL_OFFER_ID]', '[TREATMENT_OFFER_ID]');
```

**How to analyze**:
1. Parse the `copy_data` value (JSON/JS payload) for each offer.
2. Extract the **targeting attribute names** (the field names used for audience segmentation, e.g., `qbo_region`, `tenure`, `sku`, `product_type`, etc.).
3. Compare these attribute names against the workbook's expected targeting attributes.
4. **Flag any differences**: missing attributes, extra attributes, or misspelled attribute names.
5. Present a side-by-side comparison to the user:

```
| Attribute       | Workbook | Control Offer | Treatment Offer |
|-----------------|----------|---------------|-----------------|
| qbo_region      | Yes      | Yes           | Yes             |
| tenure_months   | Yes      | Missing       | Yes             |
| ...             | ...      | ...           | ...             |
```

---

### Check 2 — QRS / Model-Driven Check

**Purpose**: Determine whether the offers use a QRS model for targeting, or rely on static rules only.

**Data source**: `ued_pzn_campgn_mgmt_dwh.offer` table, `offer_meta_data` column. Extract `offerTags` using:

```sql
SELECT
  id AS offer_id,
  get_json_object(offer_meta_data, '$.offerTags') AS offer_tags
FROM ued_pzn_campgn_mgmt_dwh.offer
WHERE id IN ('[OFFER_ID_1]', '[OFFER_ID_2]', ...)
ORDER BY offer_id;
```

**How to analyze**:
1. If `offerTags` contains a value (e.g., `payroll_attach-`, `payments_attch`, `payroll_sku_upgrade-`) → The offer is **QRS-driven** (model-based targeting). Report which tags are in use.
2. If `offerTags` is **NULL** or an **empty string** → The offer is **not** QRS-driven (static targeting only). Flag this to the user as a potential reason for low coverage.

Present the finding with full offer IDs:

```
| Offer ID (full)                              | Offer Tags             | QRS-Driven? |
|----------------------------------------------|------------------------|-------------|
| 44c919c0-eb26-11f0-a6ac-a11db9cc8d6c        | payroll_attach-        | Yes         |
| 6f3934b0-eb26-11f0-83cb-5d61a2079c70        | (null)                 | No          |
```

---

### Check 3 — Assignment Pollution (Control Seeing Treatment IPDs)

**Purpose**: Detect whether Control-arm companies are being served Treatment IPDs (or vice versa), which would indicate assignment pollution.

**How to run**:

Using the Control and Treatment offer IDs provided by the user, check for cross-contamination:

```sql
-- Control companies seeing Treatment offer IDs
SELECT
  COUNT(DISTINCT a.qbo_company_id) AS control_companies_seeing_treatment_ipd
FROM gbsg_ipd_sandbox.elm[XXXX]_assign a
JOIN sbg_published.crm_company_ipd_detail ipd
  ON a.qbo_company_id = ipd.qbo_company_id
  AND ipd.offerid IN ('[TREATMENT_OFFER_ID_1]', '[TREATMENT_OFFER_ID_2]')
  AND ipd.action = 'viewed'
WHERE a.treatment_name = 'Control';
```

```sql
-- Treatment companies seeing Control offer IDs
SELECT
  COUNT(DISTINCT a.qbo_company_id) AS treatment_companies_seeing_control_ipd
FROM gbsg_ipd_sandbox.elm[XXXX]_assign a
JOIN sbg_published.crm_company_ipd_detail ipd
  ON a.qbo_company_id = ipd.qbo_company_id
  AND ipd.offerid IN ('[CONTROL_OFFER_ID_1]', '[CONTROL_OFFER_ID_2]')
  AND ipd.action = 'viewed'
WHERE a.treatment_name = 'Treatment-1';
```

**How to interpret**:
- **If either count > 0**: Assignment pollution is confirmed. Report the count and percentage of polluted companies. This is a serious issue — the experiment's causal inference is compromised.
- **If both counts = 0**: No pollution detected. Report this as a clean result.

Present the findings:

```
| Direction                              | Polluted Companies | % of Arm |
|----------------------------------------|--------------------|----------|
| Control seeing Treatment IPDs          | X                  | X%       |
| Treatment seeing Control IPDs          | Y                  | Y%       |
```

If pollution is found, advise the user that experiment results may be biased and the experiment setup should be reviewed.

---

### Check 4 — Per-Offer View Counts

**Purpose**: Identify offers with abnormally low or zero views to pinpoint which access points are underperforming.

```sql
SELECT
  ipd.offerid,
  ipd.accesspointname,
  COUNT(DISTINCT ipd.qbo_company_id) AS unique_viewed,
  SUM(1) AS total_views
FROM sbg_published.crm_company_ipd_detail ipd
WHERE ipd.offerid IN ('[OFFER_ID_1]', '[OFFER_ID_2]', ...)
  AND ipd.action = 'viewed'
GROUP BY ipd.offerid, ipd.accesspointname
ORDER BY unique_viewed ASC;
```

For offers with zero views (not appearing in IPD data at all), retrieve their offer name from the PZN table:

```sql
SELECT id AS offer_id, name AS offer_name
FROM ued_pzn_campgn_mgmt_dwh.offer
WHERE id IN ('[ZERO_VIEW_OFFER_IDS]');
```

**How to interpret**:
- **Zero views**: Cross-reference with Check 0 (publish status). If Draft → that explains it. If Published → deeper investigation needed.
- **Very low views** (< 50): Flag as underperforming. These access points are contributing almost nothing to coverage.
- Present full offer IDs, full access point names (from `crm_company_ipd_detail.accesspointname`), and view counts.

---

### Check 5 — CTA URL Audit

**Purpose**: Verify all CTA URLs in the offers are correctly configured with the right ELM priority code and required parameters.

**Data source**: `ued_pzn_campgn_mgmt_dwh.offer` table, `copy_data` column. Extract CTA URLs:

```sql
SELECT
  id AS offer_id,
  COALESCE(
    get_json_object(copy_data, '$.ctaUrl'),
    get_json_object(copy_data, '$.primaryBtnUrl'),
    get_json_object(copy_data, '$.primaryCtaUrl')
  ) AS primary_cta_url,
  COALESCE(
    get_json_object(copy_data, '$.secondaryCtaUrl'),
    get_json_object(copy_data, '$.secondaryBtnUrl')
  ) AS secondary_cta_url,
  get_json_object(copy_data, '$.tertiaryCtaUrl') AS tertiary_cta_url
FROM ued_pzn_campgn_mgmt_dwh.offer
WHERE id IN ('[OFFER_ID_1]', '[OFFER_ID_2]', ...)
ORDER BY offer_id;
```

**What to flag**:
1. **Wrong ELM in priority code**: CTA URL references a different ELM than the current experiment (e.g., `ELM2980` instead of `ELM9056`).
2. **Missing `p_prioritycode` parameter**: Clicks will not be attributed to the experiment in tracking.
3. **Missing required query parameters**: e.g., `product=PAYROLL` missing from `/app/fode/purchase` URLs.
4. **Malformed priority codes**: Double underscores, blank access point names, or other formatting issues.
5. **Control offers pointing to Treatment CTA paths** (or vice versa): e.g., a Control offer using `/app/fode/purchase` instead of `/app/addpayroll`.

Present full CTA URLs — do not truncate.
