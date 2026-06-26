# INC-003: Webhook Not Firing on Form Submission

**Date:** 2025-01-09  
**Severity:** Medium  
**Category:** Integration / API  
**Status:** Resolved  
**Resolution Time:** 34 minutes  

---

## Reported Issue

An operations manager at Cliffside Care Partners reported that their internal CRM was no longer receiving patient intake form submissions. Their workflow relied on a webhook configured in the platform to POST form data to their CRM endpoint on every submission. The webhook had been working correctly for two months before going silent.

**Reported by:** Operations manager via HelpScout  
**Integration affected:** Cliffside CRM (third-party, customer-managed)  
**Last known working:** Approximately 6 days prior  
**Volume of missed submissions:** Unknown at time of report  

---

## Initial Triage

Three possible failure points for a silent webhook:

1. The webhook configuration in the platform was changed or disabled
2. The platform is attempting delivery but the customer's endpoint is rejecting or timing out
3. A platform-side code change broke the webhook dispatch for this event type

I asked the operations manager:
- Has anyone on your team made changes to the CRM endpoint URL or authentication recently?
- Are you seeing any errors in your CRM's incoming webhook log?
- Did any form submissions actually go through to your CRM in the past week?

She confirmed: no CRM-side changes, CRM log showed no incoming attempts at all (not rejections, but zero requests), and no submissions had reached them in six days.

Zero incoming attempts ruled out endpoint rejection. The platform was not sending the requests at all.

---

## Diagnostic Steps

### Step 1: Check the webhook configuration for this account

```sql
SELECT
    id,
    account_id,
    event_type,
    endpoint_url,
    is_active,
    secret_key_set,
    created_at,
    updated_at,
    last_triggered_at,
    last_response_code
FROM webhooks
WHERE account_id = (
    SELECT id FROM accounts WHERE name ILIKE '%cliffside care%'
)
ORDER BY updated_at DESC;
```

**Result:**

| id | account_id | event_type | endpoint_url | is_active | last_triggered_at | last_response_code |
|----|------------|------------|--------------|-----------|-------------------|--------------------|
| 782 | 3041 | intake_form_submitted | https://crm.cliffsidecare.com/hooks/intake | true | 2025-01-03 11:22:08 | 200 |

**Finding:** The webhook was active and correctly configured. Last trigger was January 3, with a 200 response. No delivery attempts after that date. Configuration was not the issue.

---

### Step 2: Check the webhook delivery log for recent attempts

```sql
SELECT
    id,
    webhook_id,
    event_type,
    payload_size_bytes,
    attempted_at,
    response_code,
    response_time_ms,
    error_message,
    retry_count
FROM webhook_delivery_log
WHERE webhook_id = 782
ORDER BY attempted_at DESC
LIMIT 10;
```

**Result:**

| id | webhook_id | event_type | attempted_at | response_code | error_message | retry_count |
|----|------------|------------|--------------|---------------|---------------|-------------|
| 94021 | 782 | intake_form_submitted | 2025-01-03 11:22:08 | 200 | NULL | 0 |
| 93887 | 782 | intake_form_submitted | 2025-01-03 09:45:31 | 200 | NULL | 0 |

**Finding:** No delivery attempts logged after January 3. The webhook dispatcher was not even attempting delivery. This meant the issue was upstream: either the trigger event was not being generated, or there were no form submissions.

---

### Step 3: Check whether intake form submissions exist after January 3

```sql
SELECT
    id,
    account_id,
    form_type,
    submitted_by,
    submitted_at,
    processing_status
FROM form_submissions
WHERE account_id = 3041
  AND form_type = 'intake'
  AND submitted_at > '2025-01-03'
ORDER BY submitted_at ASC;
```

**Result:**

| id | account_id | form_type | submitted_by | submitted_at | processing_status |
|----|------------|-----------|--------------|--------------|-------------------|
| 55109 | 3041 | intake | user_id_819 | 2025-01-04 10:13:02 | completed |
| 55234 | 3041 | intake | user_id_772 | 2025-01-06 14:57:44 | completed |
| 55401 | 3041 | intake | user_id_819 | 2025-01-08 09:30:11 | completed |

**Finding:** Three form submissions existed after January 3 — all with `processing_status = completed`. The forms were being submitted and processed correctly. The webhook delivery was simply not being triggered for these submissions.

---

### Step 4: Cross-reference submissions with webhook dispatch queue

```sql
SELECT
    fs.id AS submission_id,
    fs.submitted_at,
    wq.id AS queue_id,
    wq.status AS queue_status,
    wq.queued_at,
    wq.dispatched_at
FROM form_submissions fs
LEFT JOIN webhook_dispatch_queue wq
    ON wq.source_record_id = fs.id
    AND wq.event_type = 'intake_form_submitted'
WHERE fs.account_id = 3041
  AND fs.submitted_at > '2025-01-03';
```

**Result:**

| submission_id | submitted_at | queue_id | queue_status | queued_at | dispatched_at |
|---------------|--------------|----------|--------------|-----------|---------------|
| 55109 | 2025-01-04 10:13:02 | NULL | NULL | NULL | NULL |
| 55234 | 2025-01-06 14:57:44 | NULL | NULL | NULL | NULL |
| 55401 | 2025-01-08 09:30:11 | NULL | NULL | NULL | NULL |

**Finding:** All three submissions had `NULL` queue entries. The webhook dispatch queue was never populated for these events. The form submission completed successfully but the event that feeds the queue was not being fired.

---

### Step 5: Check platform changelog for recent deployments

Checked the internal deployment log in Notion. Found a release on January 4 that included:

> *"Refactored intake form submission handler to support new multi-step form flow. Event dispatching moved to post-processing hook."*

The refactor had introduced a regression: the `intake_form_submitted` event was no longer being emitted after the form processing completed, so nothing was populating the webhook dispatch queue.

This was a platform bug, not a configuration issue. Engineering escalation required.

---

## Escalation to Engineering

**Escalation message sent to #eng-support:**

> **[Webhook Regression - intake_form_submitted event not firing]**  
>
> Account: Cliffside Care Partners (account ID: 3041)  
> Webhook ID: 782 (active, correctly configured)  
>
> Root cause: The Jan 4 intake form handler refactor appears to have broken event emission for `intake_form_submitted`. 3 form submissions since Jan 4 all show NULL entries in `webhook_dispatch_queue` — the event is never queued, so the webhook never fires.  
>
> Pre-Jan-4 deliveries were working (last success: Jan 3, 200 response).  
>
> This likely affects all accounts using the `intake_form_submitted` webhook, not just Cliffside. Recommending a broader audit.  
>
> Queries and results attached.

Engineering confirmed the regression within 15 minutes. A hotfix was deployed within 2 hours. The three missed submissions were manually re-queued and delivered.

---

## Root Cause

The January 4 intake form handler refactor moved event dispatching to a post-processing hook but did not correctly wire the `intake_form_submitted` event emission in the new flow. All form submissions after January 4 completed successfully but produced no webhook events.

---

## Follow-Up Actions

| Action | Owner | Status |
|--------|-------|--------|
| Engineering to deploy hotfix restoring event emission | Engineering | Deployed Jan 9 |
| Manually re-queue 3 missed submissions for Cliffside | Sam (Support) | Done |
| Audit other accounts using intake_form_submitted webhook for missed deliveries | Engineering | 4 other accounts affected, all re-queued |
| Add webhook silence check to standard integration triage runbook | Sam (Support) | Done |
| Engineering to add automated test for event emission on form submission | Engineering | Raised in Linear |

---

## Communication Sent to User

> Hi [Name], I've tracked this down. A platform update on January 4 introduced a bug that prevented webhook events from firing after intake form submissions. Your configuration was correct the whole time. Engineering has deployed a fix, and I've re-delivered the three submissions that were missed. You should see those arrive in your CRM shortly. Going forward, the webhook will fire as expected. Sorry for the disruption — let me know once you've confirmed receipt in your system.

---

## Lessons Learned

- A working webhook going suddenly silent with no endpoint errors is almost always a platform-side event emission issue, not a configuration issue. Check the dispatch queue early.
- Correlating submissions against the dispatch queue (`LEFT JOIN` with NULL check) is the fastest way to confirm the event is never being generated.
- Deployment changelog review is a critical step when issues appear immediately after a release window.
- One affected account often means multiple — always recommend a cross-account audit when the root cause is a platform-level regression.
