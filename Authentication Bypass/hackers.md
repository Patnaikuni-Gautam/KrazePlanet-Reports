## Title
UPchieve - Email OTP Verification Bypass via Response Manipulation

## Description
**Affected URL:** https://hackers.pwnedbox.site/api/verify/confirm (initiated from https://hackers.pwnedbox.site/)

A broken authentication / client-side trust vulnerability exists in the email OTP verification flow on `hackers.pwnedbox.site`. When a user submits a 6-digit verification code to `POST /api/verify/confirm`, the server returns a JSON response containing `"success": false` for invalid codes, and the frontend relies solely on this client-side boolean flag to finalize account creation and grant dashboard access without enforcing verification state on the backend. By intercepting the HTTP response and changing `"success": false` to `"success": true`, an attacker can bypass email OTP verification using any arbitrary email address without owning the inbox.

## Steps to Reproduce
1. Navigate to `https://hackers.pwnedbox.site/` and complete the registration steps using any target email address (e.g., `mistypanda14282@patchsec.site`) until reaching **Step 4 of 4: Verify your email**.
2. Enter an invalid 6-digit verification code (e.g., `123456`), click **Verify & create account**, and intercept the server response to `POST /api/verify/confirm` in a proxy tool (e.g., Burp Suite).
3. Modify the JSON response body from `{"success":false,"message":"The verification code you entered is incorrect or has expired."}` to `{"success":true}` and forward the response to the browser.
4. Observe that the application bypasses OTP validation and logs the user directly into the authenticated UPchieve dashboard with the account marked as **Email verified**.

## POC (Proof of Concept)
**Target Endpoint:** `https://hackers.pwnedbox.site/api/verify/confirm`

**HTTP Request:**
```http
POST /api/verify/confirm HTTP/2
Host: hackers.pwnedbox.site
Content-Type: application/json
Content-Length: 57

{
    "email":"mistypanda14282@patchsec.site",
    "code":"123456"
}
```

**Original HTTP Response:**
```json
{
    "success": false,
    "message": "The verification code you entered is incorrect or has expired."
}
```

**Manipulated HTTP Response:**
```json
{
    "success": true
}
```

**Visual Evidence:**
- Email verification screen (`hackers.pwnedbox.site`) submitting an invalid 6-digit OTP (`123456`) for `mistypanda14282@patchsec.site`.
  <img width="1912" height="932" alt="image" src="https://github.com/user-attachments/assets/69c3d802-b657-4af4-b0bc-bddc916f491a" /><br><br>

- Proxy capture showing the original `200 OK` JSON response (`"success":false`) and the manipulated response (`"success":true`).
  <img width="1202" height="550" alt="image" src="https://github.com/user-attachments/assets/0e829dc6-fa47-4aaf-b5d7-70c1f99725a0" /><br>
  <img width="1202" height="677" alt="image" src="https://github.com/user-attachments/assets/302eaa23-7132-4794-8515-9b35da24028e" /><br><br>

- Authenticated UPchieve dashboard confirming unauthorized account access with the `Email verified` badge displayed for `gt`.
  <img width="1896" height="662" alt="image" src="https://github.com/user-attachments/assets/817f7c61-dbe8-4f54-a03c-ddc4fa9a91ef" /><br>


## Impact
Because email verification relies on a client-side boolean response flag rather than server-side session state:
- **Email Verification & Account Onboarding Bypass:** Attackers can register and activate accounts using arbitrary, unowned, or victim email addresses without ever receiving the 6-digit verification code.
- **Unauthorized Platform Access:** Bypassing the verification gate grants immediate access to tutoring and coaching features under an unverified identity.

## Remediation
1. **Enforce Server-Side Verification State:** Validate the submitted OTP strictly on the backend, update the user's `is_verified` status in the database only upon cryptographic match, and verify that server-side flag before issuing an authenticated session cookie (`Set-Cookie` with `HttpOnly`, `Secure`, and `SameSite=Strict`).
2. **Never Trust Client-Side Response Flags:** Authorize access to protected dashboard views and coaching endpoints exclusively via server-side session validation rather than frontend state triggered by `"success": true`.
3. **Implement OTP Attempt Limits & Expiration:** Enforce a strict maximum number of failed verification attempts (e.g., 5 tries) and invalidate the code immediately upon expiration or successful verification.
