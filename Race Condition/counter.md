## Title
CodeShack - Race Condition in OTP Resend Limit Bypass

## Description
**Affected URL:** https://counter.pwnedbox.site/resend.php (initiated from https://counter.pwnedbox.site/verify.php)

A Race Condition vulnerability exists in the OTP verification resend mechanism on `counter.pwnedbox.site`. While the application enforces a maximum limit of 3 OTP resends and a 30-second cooldown per request, the `/resend.php` endpoint does not lock or atomically update the resend counter during request processing. By sending multiple concurrent `POST /resend.php` requests in parallel, an attacker can bypass both the resend limit and cooldown restriction, triggering far more verification emails than permitted.

## Steps to Reproduce
1. Log in or register an account on `https://counter.pwnedbox.site/` to reach the OTP verification page (`https://counter.pwnedbox.site/verify.php`), which displays `3 resends left`.
2. Click **Resend Code** and intercept the resulting `POST /resend.php` request in a proxy tool (e.g., Burp Suite).
3. Duplicate the request across multiple Repeater tabs (e.g., 12 requests) and send the entire group simultaneously using **Send group (parallel)** (HTTP/2 single-packet attack).
4. Observe multiple `200 OK` responses returning `"success": true` with `"resend_count"` exceeding the limit of 3 (e.g., `"resend_count": 9`), and verify that 10+ verification code emails arrive in the victim's inbox simultaneously.

## POC (Proof of Concept)
**Target Endpoint:** `https://counter.pwnedbox.site/resend.php`

**HTTP Request (Sent Concurrently in Parallel):**
```http
POST /resend.php HTTP/2
Host: counter.pwnedbox.site
Cookie: PHPSESSID=9d5f698830cc0338507cc493a9fb821c
Content-Length: 0
Origin: [https://counter.pwnedbox.site](https://counter.pwnedbox.site)
Referer: [https://counter.pwnedbox.site/verify.php](https://counter.pwnedbox.site/verify.php)
```

**HTTP Response (Bypassing the 3-Resend Limit):**
```json
{
    "status": 200,
    "success": true,
    "message": "A new 6-digit verification code has been sent to your email.",
    "resend_count": 9,
    "remaining_resends": 0,
    "cooldown_seconds": 30
}
```

**Visual Evidence:**
- Verification page (`counter.pwnedbox.site/verify.php`) showing the initial limit of `3 resends left` before triggering the race condition.
  <img width="950" height="1032" alt="image" src="https://github.com/user-attachments/assets/c10d2044-8c3e-4a89-b32e-88fcbaabcc72" /><br><br>

- Burp Suite Repeater sending a group of 12 parallel `POST /resend.php` requests and receiving `"resend_count": 9` with `"status": 200` and `"success": true`.
  <img width="1510" height="810" alt="image" src="https://github.com/user-attachments/assets/a12b0e35-3a3f-4a26-a6a7-ab10dc19403d" /><br><br>

- Target email inbox receiving 11 verification code emails (`344019`, `329089`, `409273`, `324717`, `896065`, `802867`, `704928`, `779627`, `636905`, `710793`, plus the initial code) at the exact same timestamp (`05:29 am`).
  <img width="420" height="946" alt="Screenshot 2026-11-30 053340" src="https://github.com/user-attachments/assets/d4cd65d4-a334-488d-ad1d-3565adf808d2" />


## Impact
Because the resend counter and cooldown check suffer from a Time-of-Check to Time-of-Use (TOCTOU) flaw:
- **Email/SMS Flooding & Denial of Service:** Attackers can spam a victim's inbox with dozens of automated verification emails in seconds, degrading user experience or causing mail delivery blocks.
- **Financial & Resource Exhaustion:** Abuse of transactional email/SMS infrastructure can exhaust third-party provider quotas and incur unnecessary operational costs.
- **OTP Validation Weakening:** Generating multiple valid or overlapping OTP codes within the same window increases the likelihood of brute-force collisions if old codes are not strictly invalidated.

## Remediation
1. **Use Atomic Database Operations:** Enforce the resend limit and cooldown atomically at the database layer (e.g., `UPDATE users SET resend_count = resend_count + 1, last_resend_at = NOW() WHERE id = ? AND resend_count < 3 AND (last_resend_at IS NULL OR last_resend_at <= NOW() - INTERVAL 30 SECOND)`) and only send the email if `affected_rows === 1`.
2. **Implement Distributed Locking / Mutexes:** Acquire a per-user or per-session lock (such as a Redis `SET NX` lock or database row lock via `SELECT ... FOR UPDATE`) before reading and updating the resend state.
3. **Add Infrastructure-Level Rate Limiting:** Apply strict per-IP and per-account rate limits at the reverse proxy or API gateway level to throttle bursts of simultaneous requests to `/resend.php`.
