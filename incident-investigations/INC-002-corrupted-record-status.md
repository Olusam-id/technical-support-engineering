# INC-002: Patient Record Showing Incorrect Status

**Date:** 2024-12-03  
**Severity:** Critical  
**Category:** Data Integrity  
**Status:** Resolved (Engineering Escalation)  
**Resolution Time:** 47 minutes (triage + escalation) | Full fix deployed in 4 hours  

---

## Reported Issue

A care coordinator at Riverside Clinical Group reported that a patient's record was showing a status of `Discharged` even though the patient was actively receiving home health visits. Two field nurses had already visited the patient that week and logged their visits, but the platform was surfacing the patient as discharged across all views, including the scheduling dashboard and billing export.

**Reported by:** Care coordinator via Slack support channel  
**Urgency stated:** "This is affecting billing and our nurses are confused — we need this fixed today"  
**Environment:** Production  
**Patient record ID:** Provided by coordinator (redacted here as `PAT-XXXXX`)  

---

## Initial Triage

This was flagged as Critical immediately because:

1. Incorrect discharge status can block active visit scheduling
2. It can corrupt billing exports sent to payers
3. It affects clinical staff trust in the platform

I asked the coordinator:
- When did the status last appear correctly as active?
- Has any administrator manually edited this patient's record recently?
- Has there been any recent admission or re-admission workflow triggered for this patient?

Coordinator confirmed: status appeared correct as of last Friday, no manual edits that she was aware of, and the patient had been re-admitted after a brief hospitalisation the previous week.

**Re-admission** was the key detail.

---

## Diagnostic Steps

### Step 1: Inspect the patient record and current status

```sql
SELECT
    id,
    external_id,
    full_name,
    status,
    admission_date,
    discharge_date,
    last_status_changed_at,
    last_updated_by
FROM patients
WHERE external_id = 'PAT-XXXXX';
```

**Result:**

| id | external_id | status | admission_date | discharge_date | last_status_changed_at | last_updated_by |
|----|-------------|--------|----------------|----------------|------------------------|-----------------|
| 10934 | PAT-XXXXX | discharged | 2024-09-15 | 2024-11-29 | 2024-11-29 18:42:03 | system |

**Finding:** Status was set to `discharged` on November 29 by `system` (an automated process), not by a human user. Discharge date matched the hospitalisation date. The re-admission had not updated the status back to `active`.

---

### Step 2: Check the admission history for this patient

```sql
SELECT
    id,
    patient_id,
    admission_type,
    admission_date,
    discharge_date,
    status,
    created_at,
    created_by
FROM patient_admissions
WHERE patient_id = 10934
ORDER BY admission_date DESC;
```

**Result:**

| id | patient_id | admission_type | admission_date | discharge_date | status | created_by |
|----|------------|----------------|----------------|----------------|--------|------------|
| 5521 | 10934 | re-admission | 2024-12-01 | NULL | active | coordinator_uid_209 |
| 5498 | 10934 | initial | 2024-09-15 | 2024-11-29 | discharged | system |

**Finding:** A re-admission record (`id: 5521`) was correctly created on December 1 with `status = active`. However, the parent `patients` table still reflected the old discharge status. The re-admission did not trigger an update to the top-level patient record.

---

### Step 3: Check the visit records to confirm clinical activity continued

```sql
SELECT
    id,
    patient_id,
    nurse_id,
    visit_date,
    visit_type,
    status
FROM visits
WHERE patient_id = 10934
  AND visit_date >= '2024-12-01'
ORDER BY visit_date ASC;
```

**Result:**

| id | patient_id | nurse_id | visit_date | visit_type | status |
|----|------------|----------|------------|------------|--------|
| 88201 | 10934 | 341 | 2024-12-02 | routine | completed |
| 88447 | 10934 | 341 | 2024-12-04 | routine | completed |

**Finding:** Two completed visits existed post re-admission, confirming the patient was clinically active. The data inconsistency was isolated to the `patients` status field not syncing with the `patient_admissions` re-admission record.

---

### Step 4: Determine if this was safe to fix directly or required engineering escalation

I checked the runbooks. There was no documented procedure for manually correcting patient status after a re-admission sync failure. Given:

- This was a `patients` table record in production
- The root cause was a potential bug in the re-admission workflow
- The fix required understanding whether a direct SQL update was safe or whether downstream systems needed to react to a status change event

I escalated to engineering with full diagnostic context rather than applying a direct update.

---

## Escalation to Engineering

**Escalation message sent to #eng-support in Slack:**

> **[CRITICAL - Patient Record Status Mismatch]**  
> Patient `PAT-XXXXX` (internal ID: 10934) is showing `discharged` in the `patients` table despite an active re-admission record created on Dec 1 (admission ID: 5521). Two completed visits have been logged since re-admission.  
>
> Root cause appears to be: re-admission workflow creates a record in `patient_admissions` but does not update the parent `patients.status` field or `patients.discharge_date`.  
>
> Affected: scheduling dashboard, billing export, all views surfacing patient status.  
>
> Coordinator needs this corrected urgently — billing export runs tonight.  
>
> Diagnostic queries attached. Safe to do a direct `patients` update or does a status-change event need to fire?

Engineering confirmed within 8 minutes: a status-change event needed to fire to sync downstream services. They deployed a targeted fix within 4 hours that updated the patient record and triggered the event correctly.

---

## Root Cause

The re-admission workflow created a new `patient_admissions` record correctly but did not update the parent `patients` table status or clear the `discharge_date`. This was a gap in the re-admission handler — it assumed the top-level patient record would be updated by a separate process that was not functioning as expected.

---

## Follow-Up Actions

| Action | Owner | Status |
|--------|-------|--------|
| Engineering to patch re-admission handler to update parent record | Engineering | Deployed same day |
| Add re-admission status mismatch to data integrity runbook | Sam (Support) | Done — see RB-002 |
| Verify billing export captured correct status before end-of-day run | Sam (Support) | Confirmed with coordinator |
| Check for other patients with same mismatch pattern | Engineering | Audit query run — 2 other records found and corrected |

---

## Audit Query (Provided to Engineering)

Used to identify other patients potentially affected by the same issue:

```sql
SELECT
    p.id,
    p.external_id,
    p.status AS patient_status,
    pa.status AS admission_status,
    pa.admission_date AS re_admission_date
FROM patients p
JOIN patient_admissions pa ON pa.patient_id = p.id
WHERE p.status = 'discharged'
  AND pa.status = 'active'
  AND pa.admission_type = 're-admission'
  AND pa.discharge_date IS NULL;
```

**Result:** 2 additional records identified. Both corrected by engineering as part of the same fix.

---

## Lessons Learned

- Re-admission workflow gap was not previously documented. Now captured in RB-002.
- Escalation was the right call here: direct SQL update would have fixed the visible status but missed downstream event propagation, potentially corrupting billing further.
- Providing a complete diagnostic package to engineering (exact IDs, queries, results, root cause hypothesis) meant they could act in minutes rather than spending time reproducing the issue.
- An audit query should always accompany a bug like this to check for other affected records.
