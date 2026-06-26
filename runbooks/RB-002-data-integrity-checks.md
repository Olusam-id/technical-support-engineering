# RB-002: Data Integrity Check Runbook

**Version:** 1.1  
**Last Updated:** 2025-01-10  
**Owner:** Support Engineering  
**Applies to:** Incorrect record status, missing data, duplicate records, sync failures between related tables  

---

## Purpose

This runbook provides a structured approach to diagnosing data integrity issues in production. It covers the most common patterns encountered when a record appears incorrect, missing, or out of sync — and defines the boundary between support-resolvable issues and those requiring engineering escalation.

> **Important:** Support should never directly update production data without explicit engineering confirmation that a direct update is safe. Always diagnose first, escalate with full context, and let engineering approve or apply the fix.

---

## When to Use This Runbook

Use this runbook when a user reports any of the following:

- A record is showing incorrect status (e.g., active patient shown as discharged)
- Data from one part of the platform does not match another (e.g., scheduling shows different info than billing)
- A record appears to be missing or was "lost" after an action
- A workflow completed successfully but downstream data did not update
- Duplicate records are visible for the same entity
- Export or report data does not match what is shown in the platform UI

---

## Step 1: Gather Precise Details Before Touching the Database

Always confirm with the user:

- [ ] The exact record in question (patient ID, form ID, user ID, etc.)
- [ ] What the record currently shows vs. what it should show
- [ ] When it last appeared correct
- [ ] What action was taken before the issue appeared (admission, discharge, form submission, import, etc.)
- [ ] Whether anyone else has touched or edited the record

The more specific the user can be, the faster the diagnosis. A vague "the data looks wrong" requires follow-up before any queries run.

---

## Step 2: Confirm the Record Exists and Inspect Its Current State

Always start with a direct lookup of the primary record. Replace table and column names with the relevant entity.

```sql
-- Generic pattern: adapt to the relevant table
SELECT *
FROM <primary_table>
WHERE id = <record_id>
   OR external_id = '<external_id>';
```

**What to look for:**

| Field | What to Check |
|-------|--------------|
| `status` | Does it match what the user reports? Does it match what it should be? |
| `updated_at` | When was it last changed? |
| `updated_by` or `last_updated_by` | Was it changed by a user, an admin, or `system` (automated process)? |
| Soft delete fields (`deleted_at`, `is_deleted`) | Is the record soft-deleted even though it appears accessible? |
| Key date fields | Are dates (admission, discharge, created, expired) logically consistent? |

---

## Step 3: Check the Audit / History Log

Most production platforms maintain a change log. Check it for the affected record before drawing conclusions.

```sql
SELECT
    id,
    record_type,
    record_id,
    field_changed,
    old_value,
    new_value,
    changed_at,
    changed_by
FROM audit_log
WHERE record_type = '<table_name>'
  AND record_id = <record_id>
ORDER BY changed_at DESC
LIMIT 20;
```

**Interpret results:**

| Finding | Implication |
|---------|-------------|
| Change was made by a named user | A human edited the record — confirm with that user whether it was intentional |
| Change was made by `system` | An automated process triggered the change — identify which workflow |
| No log entries exist for this field | The change may have bypassed the audit log (data pipeline import, direct DB write) — escalate |
| Log shows the record was correct until a specific timestamp | Cross-reference with deployment log for releases around that time |

---

## Step 4: Check Related Tables for Sync Gaps

Most integrity issues arise from a parent table and a child table falling out of sync. Use a LEFT JOIN to surface records where the relationship has broken down.

```sql
-- Pattern: find parent records whose status does not match their most recent child record
SELECT
    p.id AS parent_id,
    p.status AS parent_status,
    c.id AS child_id,
    c.status AS child_status,
    c.created_at AS child_created_at
FROM <parent_table> p
LEFT JOIN <child_table> c
    ON c.parent_id = p.id
WHERE p.status != c.status
  AND c.id IS NOT NULL
ORDER BY c.created_at DESC;
```

Adapt this pattern to the specific tables in question. Common pairs to check:

| Parent Table | Child Table | Common Sync Issue |
|---|---|---|
| `patients` | `patient_admissions` | Re-admission does not update parent status |
| `users` | `user_roles` | Role assignment does not propagate to permissions cache |
| `forms` | `form_submissions` | Submission recorded but parent form status not updated |
| `orders` | `order_line_items` | Line item added/removed but order total not recalculated |

---

## Step 5: Check for Duplicate Records

When a user reports seeing duplicate data or conflicting information across views:

```sql
-- Find duplicates based on a unique business key
SELECT
    <unique_business_key_field>,
    COUNT(*) AS record_count,
    MIN(id) AS first_record_id,
    MAX(id) AS latest_record_id,
    MIN(created_at) AS first_created,
    MAX(created_at) AS latest_created
FROM <table>
GROUP BY <unique_business_key_field>
HAVING COUNT(*) > 1;
```

**Common causes of duplicates:**

- Import/bulk upload ran twice
- Re-admission or re-enrollment created a new record instead of updating the existing one
- A unique constraint was temporarily relaxed during a migration

> Do not delete or merge duplicate records without engineering sign-off. Surface the duplicates and escalate.

---

## Step 6: Validate Foreign Key Integrity

When a record references another record that may no longer exist or has changed:

```sql
-- Find orphaned records: child records whose parent no longer exists
SELECT c.*
FROM <child_table> c
LEFT JOIN <parent_table> p ON p.id = c.parent_id
WHERE p.id IS NULL;
```

Orphaned records can cause silent failures — the child record exists, references a parent, but nothing in the UI knows how to display it correctly.

---

## Step 7: Check Export and Report Accuracy

When a user reports that a data export does not match what they see in the UI:

1. Identify the query or process that generates the export (check Notion or ask engineering)
2. Re-run the export query manually for the affected account or date range
3. Compare the output to what the user sees in the platform UI
4. Look for filter conditions in the export query that may be excluding records incorrectly (e.g., filtering on `status = 'active'` when the record is incorrectly marked `discharged`)

---

## Escalate to Engineering If:

- The root cause requires an update to production data and there is no admin panel action available
- Audit log shows no record of how the change occurred (possible pipeline or direct DB write)
- Multiple records are affected (run an audit query and include the count in your escalation)
- The issue appeared immediately after a deployment
- Duplicate records need to be merged or deleted
- A foreign key integrity issue is present

**When escalating, always include:**

- Record type, ID, and current vs. expected state
- SQL queries run and their results
- Audit log findings
- Your hypothesis on root cause
- An audit query to check for other affected records
- Whether the issue is time-sensitive (e.g., billing export tonight)

---

## Diagnostic SQL Reference Card

A quick reference for the most-used diagnostic patterns:

```sql
-- 1. Inspect a record
SELECT * FROM <table> WHERE id = <id>;

-- 2. Check audit history
SELECT * FROM audit_log WHERE record_id = <id> ORDER BY changed_at DESC LIMIT 20;

-- 3. Check for NULL foreign keys
SELECT * FROM <table> WHERE <parent_id_column> IS NULL;

-- 4. Find orphaned child records
SELECT c.* FROM <child> c LEFT JOIN <parent> p ON p.id = c.parent_id WHERE p.id IS NULL;

-- 5. Find duplicates
SELECT <key_field>, COUNT(*) FROM <table> GROUP BY <key_field> HAVING COUNT(*) > 1;

-- 6. Find records updated by system process in a time window
SELECT * FROM <table>
WHERE last_updated_by = 'system'
  AND updated_at BETWEEN '<start>' AND '<end>';

-- 7. Check sync between parent and child status
SELECT p.id, p.status, c.status, c.created_at
FROM <parent> p
JOIN <child> c ON c.parent_id = p.id
WHERE p.status != c.status;
```

---

## Resolution Checklist

Before closing any data integrity ticket:

- [ ] The affected record now shows the correct state
- [ ] Root cause has been identified and documented
- [ ] An audit query was run to check for other affected records
- [ ] If other records were found, engineering has been notified
- [ ] If a bug was confirmed, it has been raised in Linear with full context
- [ ] Runbook updated if a new scenario or query pattern was encountered

---

## Related Resources

- [INC-002: Patient Record Showing Incorrect Status](../incident-investigations/INC-002-corrupted-record-status.md)
- [RB-001: User Access Reset Runbook](./RB-001-user-access-reset.md)
- Engineering escalation channel: `#eng-support`
- Deployment changelog: `[internal Notion link]`
