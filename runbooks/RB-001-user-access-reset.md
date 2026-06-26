# RB-001: User Access Reset Runbook

**Version:** 1.2  
**Last Updated:** 2025-01-10  
**Owner:** Support Engineering  
**Applies to:** Account lockouts, password reset failures, permission changes, access provisioning issues  

---

## Purpose

This runbook covers the most common user access issues encountered in production. It is designed to enable support to resolve the majority of access-related cases independently, without engineering escalation, within a 30-minute target resolution window.

---

## When to Use This Runbook

Use this runbook when a user reports any of the following:

- Cannot log in despite correct credentials
- Password reset completed but login still fails
- Account appears disabled or locked
- Missing access to a feature or section they previously had
- New user cannot access the platform after being onboarded
- User role changed but permissions did not update

---

## Prerequisites

Before starting, collect the following from the user:

- [ ] Email address used to log in
- [ ] Approximate time when the issue started
- [ ] Any error message displayed (exact wording or screenshot)
- [ ] Whether they recently completed a password reset
- [ ] Whether their role or team assignment changed recently

---

## Step 1: Confirm the Account Exists

```sql
SELECT
    id,
    email,
    status,
    role,
    created_at,
    last_login_at
FROM users
WHERE email = '<user_email>';
```

**Interpret results:**

| Finding | Next Step |
|---------|-----------|
| No row returned | Account does not exist — go to Step 1a |
| `status = active` | Account exists and is active — continue to Step 2 |
| `status = inactive` | Account has been deactivated — go to Step 1b |
| `status = pending` | Account was never activated — go to Step 1c |

### Step 1a: Account does not exist
- Confirm with the user that they are using the correct email address
- If email is correct and account should exist, check if it was created under a different email or was deleted
- If account should be created: use admin panel to provision (see Onboarding section below)

### Step 1b: Account is inactive
- Confirm with the user's team lead or admin whether the deactivation was intentional
- If reactivation is approved: Admin Panel > Users > Search > Reactivate Account
- Document the reactivation reason in HelpScout

### Step 1c: Account is pending
- Resend the activation email: Admin Panel > Users > Search > Resend Activation Email
- Confirm with user that they can receive email at that address
- Activation links expire after 48 hours — check `activation_token_expires_at`

---

## Step 2: Check for Account Lockout

```sql
SELECT
    id,
    email,
    failed_login_attempts,
    locked_at,
    password_reset_requested_at,
    password_reset_completed_at
FROM users
WHERE email = '<user_email>';
```

**Interpret results:**

| Finding | Next Step |
|---------|-----------|
| `locked_at` is NULL | No lockout — continue to Step 3 |
| `locked_at` is populated | Account is locked — go to Step 2a |
| `failed_login_attempts >= 5` | Lockout threshold reached — go to Step 2a |

### Step 2a: Clear account lockout
- **Via admin panel (preferred):** Admin Panel > Users > Search > Account Actions > Clear Lockout
- Confirm with user that login now succeeds
- Note: password reset does not automatically clear lockouts (known gap — ENG-884). If user completed a reset and is still locked out, clearing the lockout is the correct resolution.

---

## Step 3: Verify Role and Permissions

If the user can log in but cannot access a specific feature or section:

```sql
SELECT
    u.id,
    u.email,
    u.role,
    r.permissions
FROM users u
JOIN roles r ON r.name = u.role
WHERE u.email = '<user_email>';
```

Cross-reference `r.permissions` against what the user reports they cannot access.

**Common scenarios:**

| Scenario | Resolution |
|----------|------------|
| Role changed but permissions did not update | Log out and back in; if persists, clear session cache via Admin Panel > Users > Invalidate Sessions |
| User was assigned a role without the required permission | Confirm correct role with team lead, then update: Admin Panel > Users > Edit Role |
| Permission exists in role but feature still hidden | Check if feature is behind a feature flag for this account — escalate to engineering |

---

## Step 4: Validate Session State

For users experiencing intermittent access issues or stale permissions:

- Admin Panel > Users > Search > Invalidate All Sessions
- Ask the user to log in fresh
- This clears any cached session tokens that may be holding outdated role data

---

## Step 5: New User Onboarding Checklist

For users who cannot access the platform after being onboarded:

- [ ] Account created and activation email sent
- [ ] Activation email received and link clicked (links expire in 48 hours)
- [ ] Correct role assigned (confirm with team lead)
- [ ] Account status is `active` (confirm via Step 1 query)
- [ ] User has logged in at least once successfully
- [ ] User can access their expected sections (confirm role permissions via Step 3)

If the activation email was not received:
1. Check spam/junk folder
2. Confirm email address is correct
3. Resend via Admin Panel > Users > Resend Activation Email
4. If still not received, check with IT if the domain has email filtering that may be blocking the platform domain

---

## Escalate to Engineering If:

- Account exists, is not locked, has correct role, but login still fails with no clear cause
- Permissions appear correct but access is still denied after session invalidation
- Multiple users from the same account are affected simultaneously
- Any database update beyond admin panel actions is required
- The issue appears to be tied to a recent deployment

**When escalating, always include:**
- User email and internal user ID
- Error message and timing
- SQL query results from Steps 1 to 3
- What you have already tried and ruled out

---

## Resolution Checklist

Before closing any access ticket:

- [ ] User has confirmed they can log in successfully
- [ ] User can access all sections appropriate to their role
- [ ] Root cause has been identified and documented in HelpScout
- [ ] If a bug or gap was found, it has been raised to engineering or product
- [ ] Runbook updated if a new scenario was encountered

---

## Related Resources

- [INC-001: User Cannot Log In After Password Reset](../incident-investigations/INC-001-user-login-failure.md)
- [RB-002: Data Integrity Check Runbook](./RB-002-data-integrity-checks.md)
- Admin Panel URL: `[internal link]`
- Engineering escalation channel: `#eng-support`
