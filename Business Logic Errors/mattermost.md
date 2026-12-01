## Title
Mattermost - Email OTP Verification Bypass via Response Manipulation

## Description
**Affected URL:** https://mattermost.pwnedbox.site/api/v1/users/verify-email-complete (initiated from https://mattermost.pwnedbox.site/)

A broken authentication / client-side trust vulnerability exists in the email verification flow on `mattermost.pwnedbox.site`. When a user submits a 6-digit verification code to `POST /api/v1/users/verify-email-complete`, the server returns a JSON payload containing `"ok": false` for invalid tokens, and the frontend relies solely on this response object to grant account access without enforcing verification state on the backend. By intercepting the HTTP response and replacing `"ok": false` with `"ok": true` alongside an `account` JSON object (`email`, `name`, `company`), an attacker can bypass email OTP verification using any arbitrary email address without owning the inbox.

## Steps to Reproduce
1. Navigate to `https://mattermost.pwnedbox.site/` and initiate account sign-up using any target email address (e.g., `testing@test.com`) until reaching the **Verify your email** screen.
2. Enter an invalid 6-digit verification code (e.g., `123456`) and intercept the server response to `POST /api/v1/users/verify-email-complete` in a proxy tool (e.g., Burp Suite).
3. Modify the JSON response body from `{"ok":false,"message":"The verification code is incorrect or has expired."}` to `{"ok":true,"account":{"email":"testing@test.com","name":"testing","company":"matix"}}` and forward it to the browser.
4. Observe that the application bypasses OTP validation and logs the user directly into the authenticated Mattermost account dashboard for `matix` (`testing@test.com`).

## POC (Proof of Concept)
**Target Endpoint:** `https://mattermost.pwnedbox.site/api/v1/users/verify-email-complete`

**HTTP Request:**
```http
POST /api/v1/users/verify-email-complete HTTP/2
Host: mattermost.pwnedbox.site
Content-Type: application/json
Content-Length: 45

{
  "email": "testing@test.com",
  "token": "123456"
}
```

**Original HTTP Response:**
```json
{
  "ok": false,
  "message": "The verification code is incorrect or has expired."
}
```

**Manipulated HTTP Response:**
```json
{
  "ok": true,
  "account": {
    "email": "testing@test.com",
    "name": "testing",
    "company": "matix"
  }
}
```

**Visual Evidence:**
- Email verification screen (`mattermost.pwnedbox.site`) submitting an invalid 6-digit token (`123456`) for `testing@test.com` (while the actual email code is `524600`).
  <img width="1882" height="762" alt="image" src="https://github.com/user-attachments/assets/16110a55-262b-4b24-b552-d5c776e3f335" /><br><br>

- Proxy capture showing the original `200 OK` JSON response (`"ok":false`) and the manipulated response (`"ok":true` with the `account` object).
  <img width="1117" height="731" alt="image" src="https://github.com/user-attachments/assets/0b184be8-50b0-426f-aeff-b4dce449cc9f" /><br><br>

- Authenticated Mattermost workspace portal confirming unauthorized access to the `matix` account (`Subscriptions`, `Purchase History`, `Profile`, `Password`, `Company Information`, `Billing & Payment`) under `testing@test.com`.
  <img width="1905" height="550" alt="image" src="https://github.com/user-attachments/assets/04655d43-3bcb-438d-8662-3917ac5ff763" /><br>

## Impact
Because email OTP verification relies on a client-side response payload rather than server-side session authentication:
- **Email Verification Bypass & Account Registration Abuse:** Attackers can register and activate accounts using arbitrary, unowned, or victim email addresses without access to the verification inbox.
- **Unauthorized Workspace Access:** Bypassing the verification gate grants immediate access to account settings, company information, and subscription management views under an unverified email identity.

## Remediation
1. **Enforce Server-Side Verification & Session Creation:** Validate the submitted 6-digit `token` strictly on the backend, mark the user's email as verified in the database only upon cryptographic match, and issue a signed session cookie (`Set-Cookie` with `HttpOnly`, `Secure`, and `SameSite=Strict`) from the server.
2. **Never Trust Client-Side Response Payloads:** Authorize access to authenticated dashboard views (`Subscriptions`, `Profile`, `Company Information`, `Billing & Payment`) and backend APIs exclusively via server-side session checks rather than frontend state hydrated from `"ok": true`.
3. **Implement OTP Attempt Limits & Expiration:** Enforce a strict maximum number of failed verification attempts (e.g., 5 tries) and invalidate the token immediately upon expiration or successful verification.
