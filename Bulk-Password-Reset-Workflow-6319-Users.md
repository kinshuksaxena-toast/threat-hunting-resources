# Bulk Password Reset Workflow — 6,319 + 6 Users

**Document Owner:** SOC Team
**Created:** 2026-02-24
**Status:** Planned
**Classification:** Internal — Confidential

---

## 1. Executive Summary

This document outlines the workflow for performing a bulk password reset and session revocation for **6,325 total user accounts** (6,319 from the master list + 6 additional accounts identified from a malicious visitor ID investigation). The operation will be executed by the SOC team using the **Torq automation platform** and will follow a phased rollout approach to minimize risk and ensure operational stability.

---

## 2. Scope

### 2.1 Primary User Set — 6,319 Users

All users listed in the **"Total"** tab of the master tracking spreadsheet:

> **Source Sheet:** [Bulk PW Reset — Total Tab](https://docs.google.com/spreadsheets/d/1bAnwlvxT10xPTmGG5TNZ4puLQN70rbT5ulcH3Oqucjo/edit?gid=906585079#gid=906585079)

### 2.2 Additional Users — 6 Accounts (Malicious Visitor ID)

The following 6 accounts were identified as recent accounts attempted from a malicious visitor ID and are to be included in the bulk password reset in addition to the 6,319 users above.

> **Source Sheet:** [Malicious Visitor ID — Recent Accounts](https://docs.google.com/spreadsheets/d/1By0NO2KXqY7ETfqHD8nY4yeGmxoTwdiLtDkASD0hXwI/edit?gid=0#gid=0)

| # | Timestamp (UTC) | Email | GUID |
|---|---|---|---|
| 1 | 2026-02-18T15:49:45Z | alexjacques2011@gmail.com | `892a92e4-99ac-4937-b5ba-80e8485b6f63` |
| 2 | 2026-02-20T17:39:19Z | chasebigam19@icloud.com | `a71adf6c-436c-4d83-9f68-00e3a6e247a4` |
| 3 | 2026-02-23T16:57:11Z | donatodrosario@gmail.com | `1fb578d3-62d9-49d0-967a-4c5ae706a99c` |
| 4 | 2026-02-23T21:10:14Z | devantefranklin10@gmail.com | `70f4d1e4-edc3-4c86-b63a-29d3e0114f55` |
| 5 | 2026-02-23T21:14:26Z | sheldondcobb151@gmail.com | `0dbc3dde-94ca-4550-bc31-c9572acc3aba` |
| 6 | 2026-02-23T21:16:22Z | moorejonathan2014@gmail.com | `45226140-30fa-4380-a567-571c28ed09ce` |

### 2.3 Total Affected Users

| Category | Count |
|---|---|
| Master List (Total Tab) | 6,319 |
| Malicious Visitor ID Accounts | 6 |
| **Grand Total** | **6,325** |

---

## 3. Phased Rollout Plan

The bulk password reset will follow a controlled, phased approach to minimize blast radius and allow for monitoring between batches.

### Phase 0 — Single Account Test

| Detail | Value |
|---|---|
| **Date** | Before Feb 27, 2026 |
| **Accounts** | 1 (internal test account) |
| **Purpose** | Validate the Torq workflow end-to-end: session revocation, password reset trigger, email delivery, and sheet logging |
| **Success Criteria** | Test account receives password reset email, sessions are revoked, entry is logged in the master tracking sheet |

### Phase 1 — First 100 Users

| Detail | Value |
|---|---|
| **Date** | February 27, 2026 |
| **Accounts** | First 100 users from the Total tab |
| **Purpose** | Controlled initial batch to validate at scale before full rollout |
| **Monitoring Window** | 2–3 business days post-execution |

**Monitoring criteria during the observation window:**
- Volume of support tickets / user complaints related to password resets
- Successful password change rate (tracked via Datadog alert + master sheet)
- Any anomalous login activity from previously compromised GUIDs
- Email delivery success rate (bounces, failures)
- System stability — no elevated error rates in Auth0 or Toastweb

### Phase 2 — Remaining Users (~6,225) in Batches

| Detail | Value |
|---|---|
| **Start Date** | To be determined after Phase 1 monitoring (post Feb 27) |
| **Batch Size** | ~1,000 users per batch |
| **Number of Batches** | 6 batches (approximate) |
| **Cadence** | 1 batch per day on scheduled dates |
| **Batch Schedule** | Dates to be confirmed after successful Phase 1 evaluation |

**Tentative batch breakdown:**

| Batch | User Count (approx.) | Scheduled Date |
|---|---|---|
| Batch 1 | ~1,038 | TBD (post Phase 1 monitoring) |
| Batch 2 | ~1,038 | TBD |
| Batch 3 | ~1,038 | TBD |
| Batch 4 | ~1,038 | TBD |
| Batch 5 | ~1,038 | TBD |
| Batch 6 | ~1,035 + 6 (malicious visitor ID accounts) | TBD |

> **Note:** The 6 additional malicious visitor ID accounts will be included in the final batch or may be prioritized earlier at SOC discretion.

---

## 4. Torq Automation Workflow

The bulk password reset and session revocation is fully automated through the **Torq** platform. The SOC team will execute the workflow from the Torq console.

**Workflow Name:** `Bulk Session Revoke and Reset Pwds`
**Workflow URL:** [https://app.torq.io/workflow/6b90a571-1d7c-44e2-aa2c-0681cd2cd9f2?account=toast](https://app.torq.io/workflow/6b90a571-1d7c-44e2-aa2c-0681cd2cd9f2?account=toast)

### 4.1 Workflow Steps

The Torq workflow performs the following steps in sequence for each user GUID in the batch:

```
┌─────────────────────────────────────────────────────┐
│  1. TRIGGER (On-Demand)                             │
│     SOC analyst triggers the workflow manually       │
│     from the Torq console for the target batch       │
├─────────────────────────────────────────────────────┤
│  2. GOOGLE SHEETS — Get Range Values                │
│     Reads the batch of user GUIDs from the source   │
│     Google Sheet (Total tab or specified range)       │
├─────────────────────────────────────────────────────┤
│  3. LOOP (per user GUID)                            │
│     Iterates through each GUID in the batch          │
│  ┌─────────────────────────────────────────────────┐│
│  │  3a. Generate Auth0 Auth Token (HTTP)           ││
│  │      Authenticates to Auth0 management API       ││
│  ├─────────────────────────────────────────────────┤│
│  │  3b. Generate Toastweb Token (HTTP)             ││
│  │      Authenticates to Toastweb API               ││
│  ├─────────────────────────────────────────────────┤│
│  │  3c. Generate Gmail Token                        ││
│  │      Authenticates to Gmail for sending emails   ││
│  ├─────────────────────────────────────────────────┤│
│  │  3d. Generate Bearer Token (Google Sheets)       ││
│  │      Authenticates for sheet write-back           ││
│  ├─────────────────────────────────────────────────┤│
│  │  3e. Get Basic User Info (HTTP)                  ││
│  │      Retrieves current user info by GUID from    ││
│  │      Auth0 — includes current email address       ││
│  ├─────────────────────────────────────────────────┤│
│  │  3f. Delete Sessions (Scripting)                 ││
│  │      Revokes all active sessions for the user    ││
│  ├─────────────────────────────────────────────────┤│
│  │  3g. Reset Password (Scripting)                  ││
│  │      Triggers a password reset for the user's    ││
│  │      CURRENT linked email address                ││
│  ├─────────────────────────────────────────────────┤│
│  │  3h. Send Message (Gmail)                        ││
│  │      Sends password reset notification email     ││
│  │      to the user                                  ││
│  ├─────────────────────────────────────────────────┤│
│  │  3i. Log to Google Sheet                          ││
│  │      Appends the user record to the master        ││
│  │      tracking sheet (auto-filled)                 ││
│  └─────────────────────────────────────────────────┘│
│  4. EXIT                                             │
└─────────────────────────────────────────────────────┘
```

### 4.2 Execution Instructions for SOC

1. Log in to the Torq console at [app.torq.io](https://app.torq.io)
2. Navigate to the workflow: **toast / Bulk Session Revoke and Reset Pwds**
3. Verify the correct Google Sheet range is configured for the target batch
4. Click **Test Run** for single-account validation (Phase 0), or **Publish** and trigger for batch execution
5. Monitor the **Run Log** tab in the Torq workflow designer for real-time status
6. Confirm entries are being appended to the master tracking sheet as the workflow progresses

---

## 5. Important Considerations

### 5.1 Email Address Changes

Some GUIDs may have changed their associated email addresses since the original incident. The Torq workflow handles this by design:

- **Step 3e (Get Basic User Info)** retrieves the **current** user information from Auth0 by GUID
- The password reset in **Step 3g** is performed against the **current linked email address**, not the original email that was associated with the GUID at the time of compromise
- This ensures the legitimate account holder (whoever currently owns the GUID) receives the reset, regardless of any email changes

### 5.2 Edge Cases to Monitor

| Scenario | Handling |
|---|---|
| GUID no longer exists in Auth0 | Workflow logs an error for that GUID; continues to next user |
| Email address has changed | Password reset sent to current email (by design) |
| User has already reset their password recently | Reset is still triggered; user receives another reset email |
| Email delivery failure (invalid/bounced) | Logged in master sheet; SOC to review and follow up manually |
| Auth0 / Toastweb API rate limiting | Torq workflow handles parallel execution throttling |

---

## 6. Tracking & Monitoring

### 6.1 Master Tracking Sheet (Auto-Filled)

A centralized Google Sheet will be maintained and auto-populated by the Torq workflow to track all users whose passwords have been reset.

> **Bulk PW Reset Master Sheet:** _[Sheet link to be added by Yash]_

**Auto-populated fields per user:**
- GUID
- Email address (current, at time of reset)
- Timestamp of password reset
- Batch number
- Session revocation status
- Password reset status
- Email notification delivery status

### 6.2 Datadog Monitoring — Post-Reset Password Change Alerts

A Datadog alert will go live **after** the password resets are executed. This alert monitors for successful password changes performed by the affected users.

| Configuration | Detail |
|---|---|
| **Data Type** | `data.type=scp` (Successful Credential/Password change) |
| **Trigger** | Any successful password change by a GUID in the reset list |
| **Action** | Automatically appends to the **Bulk PW Reset Master Sheet** |
| **Fields Logged** | GUID, email, date/time of password change, source IP address |
| **Purpose** | Track which users have completed their password reset and from where |

This provides visibility into:
- How many users have actually completed their password change
- The timeline of password resets (response rate)
- The IP addresses used for the password change (to flag any suspicious locations)

---

## 7. Rollback & Escalation

### 7.1 Rollback Criteria

Pause or halt the rollout if any of the following occur during the Phase 1 monitoring window:

- Support ticket volume exceeds acceptable threshold (TBD by SOC lead)
- Evidence of unintended account lockouts
- Auth0 or Toastweb service degradation correlated with the reset operations
- Confirmed false positives — accounts that should not have been included in the reset list

### 7.2 Escalation Path

| Level | Contact | Trigger |
|---|---|---|
| L1 | SOC Analyst on duty | Workflow errors, individual user issues |
| L2 | SOC Team Lead | Batch failures, elevated support tickets |
| L3 | Security Engineering | Platform issues, Auth0/Toastweb API problems |

---

## 8. Timeline Summary

```
         Feb 24         Feb 27        Mar 1-2        Mar 3+
           │               │              │              │
           ▼               ▼              ▼              ▼
    ┌──────────┐    ┌───────────┐   ┌──────────┐   ┌───────────────┐
    │ Phase 0  │    │ Phase 1   │   │ Monitor  │   │ Phase 2       │
    │ Test     │───▶│ First 100 │──▶│ 2-3 days │──▶│ 6 batches of  │
    │ Account  │    │ Users     │   │ Observe  │   │ ~1K users/day │
    └──────────┘    └───────────┘   └──────────┘   └───────────────┘
                                                          │
                                                          ▼
                                                   ┌───────────────┐
                                                   │ All 6,325     │
                                                   │ users reset   │
                                                   └───────────────┘
```

---

## 9. Approval & Sign-Off

| Role | Name | Date | Approval |
|---|---|---|---|
| SOC Team Lead | | | ☐ |
| Security Engineering Lead | | | ☐ |
| Operations / SRE | | | ☐ |

---

## 10. Revision History

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 2026-02-24 | SOC Team | Initial workflow document created |

---

*End of Document*
