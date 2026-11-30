## Title
Blinkit - Mobile OTP Verification Bypass via Response Manipulation

## Description
**Affected URL:** https://mobile.pwnedbox.site/?action=verify (initiated from https://mobile.pwnedbox.site/)

A broken authentication / client-side trust vulnerability exists in the mobile OTP login and registration flow on `mobile.pwnedbox.site`. When a user submits a 6-digit verification code to `POST /?action=verify`, the server returns a JSON response containing `"verify": false` for invalid codes, and the frontend relies solely on this client-side boolean flag to grant account access without verifying authentication state on the backend. By intercepting the HTTP response and changing `"verify": false` to `"verify": true`, an attacker can bypass mobile OTP authentication and log in or register as any phone number without access to the victim's SMS inbox.

## Steps to Reproduce
1. Navigate to `https://mobile.pwnedbox.site/`, enter a name (e.g., `Rockey`) and any target mobile number (e.g., `+91 9876543213`), and request an OTP.
2. On the **Verify your number** screen, enter an arbitrary 6-digit OTP (e.g., `123456`), click **Verify OTP**, and intercept the response to `POST /?action=verify` in a proxy tool (e.g., Burp Suite).
3. Modify the JSON response body from `{"verify":false,"message":"Incorrect OTP. Please try again."}` to `{"verify":true}` and forward it to the browser.
4. Observe that the application bypasses OTP validation and logs the attacker directly into the account (`Profile` page for `+91 98765 43213`).

## POC (Proof of Concept)
**Target Endpoint:** `https://mobile.pwnedbox.site/?action=verify`

**HTTP Request:**
```http
POST /?action=verify HTTP/2
Host: mobile.pwnedbox.site
Content-Type: application/json
Content-Length: 40

{
    "phone":"+919876543213",
    "otp":"123456"
}
```

**Original HTTP Response:**
```json
{
    "verify": false,
    "message": "Incorrect OTP. Please try again."
}
```

**Manipulated HTTP Response:**
```json
{
    "verify": true
}
```


**Visual Evidence:**
- Login/Sign up screen (`mobile.pwnedbox.site`) initiating OTP verification for `Rockey` (`+91 9876543213`).
  <img width="523" height="571" alt="Screenshot 2026-12-01 052212" src="https://github.com/user-attachments/assets/9f2d22d2-4703-4ec4-854c-cb0f926bb6f2" /><br><br>

- OTP verification screen submitting an invalid code (`123456`) for `+91 98765 43213`.
  <img width="542" height="446" alt="Screenshot 2026-12-01 052221" src="https://github.com/user-attachments/assets/b44dc696-5787-4a2d-b259-90d7645c3a9b" /><br><br>

- Proxy capture showing the original `200 OK` JSON response (`"verify":false`) and the manipulated response (`"verify":true`).
  <img width="1490" height="642" alt="Screenshot 2026-12-01 052234" src="https://github.com/user-attachments/assets/659e2933-0f63-4ed1-8822-304704828fe6" /><br>
  <img width="1482" height="641" alt="Screenshot 2026-12-01 052249" src="https://github.com/user-attachments/assets/bb205dff-1a47-4f7b-bdda-e0f4308100dc" /><br><br>

- Authenticated Blinkit profile dashboard confirming unauthorized access to the account associated with `+91 98765 43213`.
  <img width="1912" height="700" alt="Screenshot 2026-12-01 052306" src="https://github.com/user-attachments/assets/b1a28944-8d5d-4ae1-ae18-fcd57e78775e" /><br>


## Impact
Because OTP authentication relies on a client-side boolean response value rather than server-side session validation:
- **Full Account Takeover:** An attacker knowing only a victim's mobile number can bypass SMS OTP verification and gain complete access to their account, order history, saved addresses, and wallet balance.
- **Unauthorized Account Creation:** Attackers can register accounts using arbitrary phone numbers they do not own.

## Remediation
1. **Enforce Server-Side Session Authentication:** Validate the submitted OTP strictly on the backend and issue a cryptographically signed session token (`Set-Cookie` with `HttpOnly`, `Secure`, and `SameSite=Strict`) only after the server confirms the OTP matches.
2. **Never Trust Client-Side Response Flags:** Ensure all protected endpoints (`Shop`, `Orders`, `Addresses`, `Wallet`, `Profile`) verify a valid server-side authenticated session rather than relying on frontend state triggered by `"verify": true`.
3. **Implement OTP Attempt Limits & Expiration:** Enforce a strict maximum number of failed verification attempts (e.g., 5 tries) and invalidate the OTP immediately upon expiration or successful use.
