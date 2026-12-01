## Title
Lovable - Pro-Only "View Access" Invite Link Restriction Bypass via Parameter Manipulation

## Description
**Affected URL:** https://lovable.pwnedbox.site/index.php?action=magic-codes&project_id=8 (initiated from https://lovable.pwnedbox.site/index.php?action=project&id=8)

A business logic and subscription tier enforcement vulnerability exists in the project sharing endpoint (`/index.php?action=magic-codes&project_id=8`) on `lovable.pwnedbox.site`. In the **Share project** modal, setting an invite link to **View access** (`Anyone with link becomes viewer`) is restricted to **Pro** subscribers, whereas free users are limited to **Edit access** (`"access_level":"write"`) or **Disabled**. However, the backend fails to verify the user's subscription plan when processing `POST /index.php?action=magic-codes&project_id=8`. By intercepting the request and modifying `"access_level":"write"` to `"access_level":"read"`, a free user can bypass the Pro paywall, configure a read-only invite link, and invite collaborators as **Viewers**.

## Steps to Reproduce
1. Log in to `https://lovable.pwnedbox.site/` with a standard (non-Pro) account and open a project (`https://lovable.pwnedbox.site/index.php?action=project&id=8`).
2. Open the **Share project** modal and observe that **View access** under the **Invite link** dropdown is locked behind a **Pro** badge.
3. Select **Edit access** (`"access_level":"write"`) to trigger `POST /index.php?action=magic-codes&project_id=8` and intercept the request in a proxy tool (e.g., Burp Suite).
4. Modify the JSON payload from `{"access_level":"write"}` to `{"access_level":"read"}` and forward the request.
5. Refresh or inspect the **Share project** modal and observe that the **Invite link** is now set to **View access**, allowing users (e.g., `ziadmomen188@gmail.com`) to be added with **Viewer** permissions without a Pro subscription.

## POC (Proof of Concept)
**Target Endpoint:** `https://lovable.pwnedbox.site/index.php?action=magic-codes&project_id=8`

**Original HTTP Request:**
```http
POST /index.php?action=magic-codes&project_id=8 HTTP/2
Host: lovable.pwnedbox.site
Cookie: PHPSESSID=7628f424d7ad42ab177f6cd88096e2c6
Content-Type: application/json
Content-Length: 24

{
  "access_level":"write"
}
```

**Manipulated HTTP Request:**
```http
POST /index.php?action=magic-codes&project_id=8 HTTP/2
Host: lovable.pwnedbox.site
Cookie: PHPSESSID=7628f424d7ad42ab177f6cd88096e2c6
Content-Type: application/json
Content-Length: 23

{
  "access_level":"read"
}
```

**Visual Evidence:**
- **Share project** modal (`lovable.pwnedbox.site/index.php?action=project&id=8`) showing **View access** gated behind a **Pro** badge while intercepting `POST /index.php?action=magic-codes&project_id=8` with `"access_level":"write"`.
  <img width="1024" height="438" alt="image" src="https://github.com/user-attachments/assets/050f0ec5-2f29-40e4-b09d-0b0c596388af" /><br><br>

- Burp Suite intercept modifying the JSON body to `{"access_level":"read"}`.
  <img width="647" height="760" alt="image" src="https://github.com/user-attachments/assets/cdb56e7c-ab8a-4971-bdd9-4544bee60ce8" /><br><br>
<br>
- Updated **Share project** modal confirming **Invite link** is set to **View access** and an invited collaborator (`Ziad (User)` / `ziadmomen188@gmail.com`) is assigned the **Viewer** role.
  <img width="1024" height="300" alt="image" src="https://github.com/user-attachments/assets/9f7f5bd5-87fa-434f-95e1-dabd41e0e219" /><br>

## Impact
Because subscription-tier restrictions on sharing permissions are enforced only in the frontend UI rather than on the backend API:
- **Paid Feature / Subscription Paywall Bypass:** Free-tier users can unlock and use Pro-restricted read-only sharing (`View access` / `Viewer` role assignment) without upgrading their subscription.
- **Unauthorized Access Control Configuration:** Bypasses product-tier entitlement checks on project collaboration endpoints.

## Remediation
1. **Enforce Server-Side Entitlement Checks:** In `POST /index.php?action=magic-codes`, verify the authenticated user's active subscription tier on the backend before accepting `"access_level": "read"`, returning `403 Forbidden` if the account does not hold an active **Pro** plan.
2. **Validate Allowed Access Levels by Plan:** Maintain an explicit server-side mapping of permitted `access_level` values per subscription tier rather than relying on disabled UI controls in the Share modal.
