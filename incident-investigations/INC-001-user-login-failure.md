# INC-001: User Cannot Log In After Password Reset

**Date:** 2024-11-14  
**Severity:** High  
**Category:** Access Management  
**Status:** Resolved  
**Resolution Time:** 18 minutes  

---

## Reported Issue

A clinician at Maplewood Home Health reported that she was unable to log in to the platform after completing a password reset flow. She confirmed receiving the reset email, clicking the link, and setting a new password, but the login page returned a generic "Invalid credentials" error every attempt.

**Reported by:** Clinical user via HelpScout  
**User role:** Field Nurse (read-only clinical access tier)  
**Environment:** Production  

---

## Initial Triage

Before touching any backend system, I asked the user three quick questions to rule out client-side causes:

1. Are you using the same email address you received the reset link on?
2. Are you copying and pasting the password or typing it manually?
3. Have you tried a different browser or incognito mode?

User confirmed: same email, typing manually, same result in Chrome incognito.

This ruled out browser caching, clipboard issues, and email mismatch. The problem was likely server-side.

---

## Diagnostic Steps

### Step 1: Confirm the user account exists and check its status

```sql
SELECT
    id,
    email,
    status,
    role,
    created_at,
    last_login_at,
    password_reset_requested_at,
    password_reset_completed_at,
    failed_login_attempts,
    locked_at
FROM users
WHERE email = 'clinician@maplewoodhh.com';
```

**Result:**

| id | email | status | role | failed_login_attempts | locked_at |
|----|-------|--------|------|-----------------------|-----------|
| 4821 | clinician@maplewoodhh.com | active | field_nurse | 5 | 2024-11-14 09:03:22 UTC |

**Finding:** The account was active and existed, but `failed_login_attempts` was at 5 and `locked_at` was populated. The account had been automatically locked by the platform's brute-force protection policy after 5 failed attempts — likely triggered before the user initiated the reset.

---

### Step 2: Confirm the password reset token was consumed correctly

```sql
SELECT
    token,
    user_id,
    created_at,
    expires_at,
    used_at,
    invalidated
FROM password_reset_tokens
WHERE user_id = 4821
ORDER BY created_at DESC
LIMIT 3;
```

**Result:**

| token | user_id | created_at | expires_at | used_at | invalidated |
|-------|---------|------------|------------|---------|-------------|
| a7f3...c12 | 4821 | 2024-11-14 09:15:00 | 2024-11-14 10:15:00 | 2024-11-14 09:22:41 | false |

**Finding:** The reset token was valid, within its expiry window, and had been used successfully at 09:22. The password was changed. But the lockout from `locked_at` was never cleared during the reset flow — the reset process updated the password hash but did not reset `failed_login_attempts` or clear `locked_at`.

---

### Step 3: Verify this is a known behaviour or a bug

Checked the runbook index and engineering Slack history. Found a note from the engineering team dated 3 weeks prior:

> *"Password reset flow currently does not auto-clear account lockouts. This is a known gap — tracked in Linear as ENG-884. Workaround: support team can manually unlock via the admin panel or direct DB update."*

This was not yet in the support runbook. Confirmed: independent resolution was within support scope.

---

## Resolution

### Immediate fix (admin panel)

Navigated to the internal admin panel:  
`Admin > Users > Search: clinician@maplewoodhh.com > Account Actions > Clear Lockout`

This reset `failed_login_attempts` to 0 and cleared `locked_at`.

### Verification SQL (post-fix)

```sql
SELECT
    id,
    email,
    status,
    failed_login_attempts,
    locked_at
FROM users
WHERE id = 4821;
```

**Confirmed:** `failed_login_attempts = 0`, `locked_at = NULL`.

Notified the user. She confirmed successful login within 2 minutes.

---

## Root Cause

The password reset flow does not clear account lockout state. A user who triggers brute-force protection before or during a reset cycle will successfully change their password but remain locked out, receiving a misleading "Invalid credentials" error with no indication that the account is locked.

---

## Follow-Up Actions

| Action | Owner | Status |
|--------|-------|--------|
| Add lockout-after-reset scenario to support runbook | Sam (Support) | Done — see RB-001 |
| Engineering to fix reset flow to auto-clear lockout | Engineering (ENG-884) | In backlog |
| Flag to product: error message should distinguish "wrong password" from "account locked" | Product | Raised in #product-feedback |

---

## Communication Sent to User

> Hi [Name], thanks for reaching out. I've located the issue on our end — your account had an automatic security lock that wasn't cleared during the password reset. I've manually unlocked it now. You should be able to log in with your new password. Let me know if you run into anything else.

---

## Lessons Learned

- The password reset flow has a known gap not yet reflected in the runbook. Documented now.
- The "Invalid credentials" error is ambiguous — it surfaces for both wrong passwords and locked accounts. This should be a product improvement request.
- Resolution was fully within support scope and did not require engineering escalation.
