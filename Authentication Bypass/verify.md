## Title
SecureApp - OTP Verification Bypass via Response Manipulation

## Description
**Affected URL:** https://verify.pwnedbox.site/?action=verify (initiated from https://verify.pwnedbox.site/)

A broken authentication / client-side trust vulnerability exists in the email OTP verification flow on `verify.pwnedbox.site`. When a user submits a 6-digit verification code to `POST /?action=verify`, the server returns a JSON payload containing `"verify": false` for invalid codes, and the frontend relies entirely on this boolean value in the HTTP response to grant access to the dashboard without enforcing server-side verification state. By intercepting the server response and changing `"verify": false` to `"verify": true`, an attacker can bypass email OTP verification using any arbitrary email address without owning the inbox.

## Steps to Reproduce
1. Navigate to `https://verify.pwnedbox.site/` and register an account using any arbitrary email address (e.g., `gt@test.com`).
2. On the **Verify Email** screen, enter an invalid 6-digit OTP (e.g., `123456`), submit the form, and intercept the server response to `POST /?action=verify` in a proxy tool (e.g., Burp Suite).
3. Modify the JSON response body from `{"verify":false,"message":"Invalid OTP. Please try again."}` to `{"verify":true}` and forward the response to the browser.
4. Observe that the application immediately redirects to the authenticated dashboard with the account marked as **Email Verified**.

## POC (Proof of Concept)
**Target Endpoint:** `https://verify.pwnedbox.site/?action=verify`

**HTTP Request:**
```http
POST /?action=verify HTTP/2
Host: verify.pwnedbox.site
Content-Type: application/json
Content-Length: 38

{
    "email":"gt@test.com",
    "otp":"123456"
}
```

**Original HTTP Response:**
```json
{
    "verify": false,
    "message": "Invalid OTP. Please try again."
}
```

**Manipulated HTTP Response:**
```json
{
    "verify": true
}
```

**Visual Evidence:**
- Account registration page (`verify.pwnedbox.site`) registering `gt@test.com`.
  <img width="1648" height="1097" alt="image" src="https://github.com/user-attachments/assets/0983e70d-cc9c-4315-9c25-f4b68f3bebaf" /><br><br>

- Email verification screen submitting an invalid OTP (`123456`) for `gt@test.com`.
  <img width="607" height="418" alt="image" src="https://github.com/user-attachments/assets/d4f4f6e5-4cd4-4236-a276-6fb12b7e9ba9" /><br><br>

- Proxy capture showing the original `200 OK` response (`"verify":false`) and the modified response (`"verify":true`).
  <img width="1517" height="630" alt="image" src="https://github.com/user-attachments/assets/6595366f-2157-4093-938a-a06a5cae72ff" /><br>
  <img width="1515" height="565" alt="image" src="https://github.com/user-attachments/assets/9b4ef7c4-d531-4c9f-a4cd-d06740f434b1" /><br><br>


- Authenticated SecureApp dashboard confirming unauthorized access with the `Email Verified` badge displayed for `gt@test.com`.
  <img width="1906" height="537" alt="image" src="https://github.com/user-attachments/assets/a4d7f908-748c-444e-aadd-5e52d70d566b" /><br>


## Impact
Because OTP verification enforcement relies on a client-side boolean flag rather than server-side session state:
- **Email Verification & Onboarding Bypass:** Attackers can register and verify accounts using arbitrary, unowned, or victim email addresses without ever receiving the 6-digit OTP.
- **Unauthorized Dashboard & Organization Access:** Bypassing the verification gate grants immediate access to internal dashboard features, projects, and organization data (`9` team members visible on the overview screen).

## Remediation
1. **Enforce Server-Side Verification State:** Track email verification status strictly in the server-side database/session upon validating the OTP on the backend, and check that server-side `is_verified` flag on every protected dashboard endpoint before rendering content or issuing an authenticated session token.
2. **Never Trust Client-Side Response Flags:** Do not rely on a frontend JSON boolean (`"verify": true`) to control authentication transitions or issue session cookies; instead, have the backend establish an authenticated session (`Set-Cookie`) only after cryptographic/database verification of the OTP succeeds.
3. **Implement OTP Rate Limiting & Expiration:** Enforce a strict attempt limit (e.g., max 5 failed guesses) and short expiration window (e.g., 5–10 minutes) per generated OTP on the server.
