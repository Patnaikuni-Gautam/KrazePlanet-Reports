## Title
Slack - Race Condition in Survey Credit Redemption

## Description
**Affected URL:** https://race-condition.pwnedbox.site/survey.php

A Race Condition vulnerability exists in the workspace setup survey credit redemption endpoint (`/survey.php`) on `race-condition.pwnedbox.site`. Completing the survey is intended to grant a one-time `$100` promotional credit per workspace. However, the server does not lock or atomically validate the survey completion state before crediting the workspace balance. By sending multiple concurrent `POST /survey.php` requests in parallel, an attacker can redeem the `$100` promotional reward multiple times for a single workspace.

## Steps to Reproduce
1. Log in to a workspace on `https://race-condition.pwnedbox.site/` and navigate to the setup survey at `https://race-condition.pwnedbox.site/survey.php`.
2. Fill out the survey options, submit the form, and intercept the `POST /survey.php` request in a proxy tool (e.g., Burp Suite).
3. Duplicate the captured request across multiple Repeater tabs (e.g., 10 tabs) and send the entire group simultaneously using **Send group (parallel)** (HTTP/2 single-packet attack).
4. Navigate to the workspace billing ledger (`History` tab) and observe that multiple `$100` credits have been applied to the account (e.g., `$1,000` total from 10 concurrent requests).

## POC (Proof of Concept)
**Target Endpoint:** `https://race-condition.pwnedbox.site/survey.php`

**HTTP Request (Sent Concurrently in Parallel):**
```http
POST /survey.php HTTP/2
Host: race-condition.pwnedbox.site
Cookie: PHPSESSID=0d46a5d3a9d2d244ec4d5c6dde219c8a
Content-Type: application/x-www-form-urlencoded
Content-Length: 335
Origin: [https://race-condition.pwnedbox.site](https://race-condition.pwnedbox.site)
Referer: [https://race-condition.pwnedbox.site/survey.php](https://race-condition.pwnedbox.site/survey.php)

done2=1&crumb=s-1473199596-f5b4521138-%E2%98%83&referral_options%5B%5D=Airport&referral_options%5B%5D=Radio&interest_options%5B%5D=Works+seamlessly+across+all+devices&interest_options%5B%5D=Improve+productivity&software_options%5B%5D=Google+Hangouts%2FChat&software_options%5B%5D=Yammer&company_size=1-9&company_industry=Consumer+Goods
```

**Visual Evidence:**
- Survey page (`race-condition.pwnedbox.site/survey.php`) displaying the one-time `$100` workspace credit promotion and the *"Survey Already Completed"* notice after submission.
  <img width="1667" height="1078" alt="Screenshot 2026-11-30 055302" src="https://github.com/user-attachments/assets/badaefe7-a1a5-463c-b7e4-7d54517fd400" /><br><br>
- Proxy capture showing the `POST /survey.php` request with the form parameters and `crumb` token sent in parallel.
  <img width="1484" height="817" alt="image" src="https://github.com/user-attachments/assets/1ab919cd-7137-4259-96dd-3531394c4b13" /><br><br>
- Billing history ledger confirming 10 separate `Survey completed — Credited $100` entries dated `2026-11-30`, inflating the workspace credit balance to `$1,000`.
  <img width="1350" height="977" alt="Screenshot 2026-11-30 055347" src="https://github.com/user-attachments/assets/9c9af4e8-5a54-4caa-9f9e-0cae35057861" />


## Impact
Because the promotional credit check suffers from a Time-of-Check to Time-of-Use (TOCTOU) flaw:
- **Direct Financial Loss & Credit Fraud:** Attackers can generate arbitrary amounts of promotional billing credits (`$1,000+`) on a single workspace without paying.
- **Unauthorized Service Abuse:** Accumulated fraudulent credits can be used to upgrade workspaces to paid subscription tiers at no cost.
- **Ledger & Accounting Integrity:** Duplicate credit transactions corrupt billing history records and promotional campaign tracking.

## Remediation
1. **Enforce Database Uniqueness Constraints:** Add a `UNIQUE` constraint on `(workspace_id, promo_type)` in the billing ledger or survey completion table so the database strictly rejects duplicate redemptions at the storage layer.
2. **Use Atomic Transactions & Row Locking:** Wrap the survey completion check and balance credit update inside a single database transaction using `SELECT ... FOR UPDATE` on the workspace record (or an atomic conditional `UPDATE workspaces SET survey_completed = 1, credit_balance = credit_balance + 100 WHERE id = ? AND survey_completed = 0`).
3. **Implement Idempotency Keys / One-Time Nonces:** Invalidate the form `crumb` token immediately upon its first receipt using an atomic cache delete (`DEL` / `GETDEL` in Redis) before processing the credit logic.
