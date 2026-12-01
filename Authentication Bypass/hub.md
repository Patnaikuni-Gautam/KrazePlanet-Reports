## Title
ControlHub - Administrator Authentication Bypass via Response Manipulation

## Description
**Affected URL:** https://hub.pwnedbox.site/index.php (initiated from https://hub.pwnedbox.site/)

A broken authentication / client-side trust vulnerability exists in the administrator login flow on `hub.pwnedbox.site`. When a user submits credentials to `POST /index.php`, the server returns a JSON response containing `"status": "0"` and `"user_type": ""` for invalid login attempts, and the frontend relies solely on these response values to establish an authenticated administrator view without validating a server-side session. By intercepting the HTTP response and changing `"status": "0"` to `"status": "1"` and `"user_type": ""` to `"user_type": "admin"`, an unauthenticated attacker can bypass login authentication completely and gain full administrative access.

## Steps to Reproduce
1. Navigate to `https://hub.pwnedbox.site/` and enter `admin` with any invalid password (e.g., `12345`) into the **Administrator Login** form.
2. Click **Sign In** and intercept the server response to `POST /index.php` in a proxy tool (e.g., Burp Suite).
3. Modify the JSON response body from `{"status":"0","user_type":""}` to `{"status":"1","user_type":"admin"}` and forward the response to the browser.
4. Observe that the application grants immediate access to the **Enterprise Management Console** with an active `ADMIN SESSION`.

## POC (Proof of Concept)
**Target Endpoint:** `https://hub.pwnedbox.site/index.php`

**HTTP Request:**
```http
POST /index.php HTTP/2
Host: hub.pwnedbox.site
Content-Type: application/json
Content-Length: 39

{
    "username":"admin",
    "password":"12345"
}
```

**Original HTTP Response:**
```json
{
    "status": "0",
    "user_type": ""
}
```

**Manipulated HTTP Response:**
```json
{
    "status": "1",
    "user_type": "admin"
}
```

**Visual Evidence:**
- Administrator Login screen (`hub.pwnedbox.site`) submitting invalid credentials (`admin` / `12345`).
  <img width="1636" height="940" alt="Screenshot 2026-12-01 052950" src="https://github.com/user-attachments/assets/894a9d85-c7ce-4e08-8813-121157208033" /><br><br>

- Proxy capture showing the original `200 OK` JSON response (`"status":"0"`, `"user_type":""`) and the manipulated response (`"status":"1"`, `"user_type":"admin"`).
  <img width="1480" height="552" alt="Screenshot 2026-12-01 053002" src="https://github.com/user-attachments/assets/da8ef3a1-f159-4858-8423-a63d606bb4cc" /><br>
  <img width="1486" height="530" alt="Screenshot 2026-12-01 053016" src="https://github.com/user-attachments/assets/edcf1573-edee-4e93-af02-10feb8de6069" /><br><br>

- Authenticated ControlHub Enterprise Management Console confirming `ADMIN SESSION` access with full administrative privileges and visibility into the **User Management** table.
  <img width="1901" height="830" alt="Screenshot 2026-12-01 053032" src="https://github.com/user-attachments/assets/84b1e10a-742f-4b79-9850-a76667a7a6c5" /><br>


## Impact
Because administrator login verification relies on client-side response values rather than server-side session enforcement:
- **Complete Administrator Authentication Bypass:** Any unauthenticated attacker can bypass the login screen without valid credentials and access the Enterprise Management Console.
- **Full Privilege Escalation & Data Exposure:** Attackers gain full administrative privileges (`Super Admin` / `ADMIN SESSION`), exposing internal user management records (`admin@controlhub.local`, `jdoe@controlhub.local`, etc.) and server infrastructure controls.

## Remediation
1. **Enforce Server-Side Session Authentication:** Validate credentials strictly on the backend and issue a cryptographically signed session cookie (`Set-Cookie` with `HttpOnly`, `Secure`, and `SameSite=Strict`) only after database password verification succeeds.
2. **Never Trust Client-Side Response Flags:** Authorize access to administrative views and backend APIs exclusively via server-side session and role checks rather than frontend JSON flags (`"status":"1"`, `"user_type":"admin"`).
3. **Implement Login Rate Limiting & Account Lockout:** Add brute-force protections and progressive delays on `POST /index.php` to prevent automated credential guessing.
