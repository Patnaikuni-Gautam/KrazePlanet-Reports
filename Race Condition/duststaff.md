## Title
Dust - Race Condition in Folder Creation Limit and Uniqueness Bypass

## Description
**Affected URL:** https://duststaff.pwnedbox.site/api/folders.php (initiated from https://duststaff.pwnedbox.site/index.php#)

A Race Condition vulnerability exists in the folder creation API endpoint (`/api/folders.php`) on `duststaff.pwnedbox.site`. Within the restricted "Engineering Space", the application enforces both a maximum quota of `10 folders` and a uniqueness constraint requiring folder names to be distinct (`Folder name must be unique`). However, the server fails to lock or atomically validate the folder count and name uniqueness before inserting new records. By sending multiple concurrent `POST /api/folders.php` requests in parallel, an attacker can bypass both restrictions—creating multiple duplicate folders with the exact same name (`Team 10`) and exceeding the 10-folder workspace limit.

## Steps to Reproduce
1. Log in to `https://duststaff.pwnedbox.site/index.php#`, navigate to **Engineering Space > Folders**, and click to open the **Create Folder** drawer (noting the `8 / 10 folders` limit and the `Folder name must be unique` notice).
2. Enter a folder name (e.g., `Team 10`), click **Save**, and intercept the resulting `POST /api/folders.php` JSON request in a proxy tool (e.g., Burp Suite).
3. Duplicate the captured request across multiple Repeater tabs (e.g., 31 requests) and send the entire group simultaneously using **Send group (parallel)** (HTTP/2 single-packet attack).
4. Refresh the **Folders** view on `https://duststaff.pwnedbox.site/index.php#` and observe that multiple duplicate folders named `Team 10` are created and the total folder count exceeds the 10-folder maximum (reaching `16` folders).

## POC (Proof of Concept)
**Target Endpoint:** `https://duststaff.pwnedbox.site/api/folders.php`

**HTTP Request (Sent Concurrently in Parallel):**
```http
POST /api/folders.php HTTP/2
Host: duststaff.pwnedbox.site
Cookie: PHPSESSID=ab91f2364dcc38e6e024f3bc890c5efa
Content-Type: application/json
Content-Length: 48
Origin: [https://duststaff.pwnedbox.site](https://duststaff.pwnedbox.site)
Referer: [https://duststaff.pwnedbox.site/index.php](https://duststaff.pwnedbox.site/index.php)

{
    "name":"Team 10",
    "description":"",
    "space_id":4
}
```

**HTTP Response (Bypassing Quota & Uniqueness):**
```json
{
    "status": 200,
    "success": true,
    "message": "Folder created successfully.",
    "folder": {
        "id": 58,
        "name": "Team 10",
        "description": "",
        "total_folders": 16
    }
}
```

**Visual Evidence:**
- Engineering Space folder view (`duststaff.pwnedbox.site/index.php#`) showing the initial `8 / 10 folders` quota and the *"Folder name must be unique"* requirement in the **Create Folder** panel.
  <img width="1913" height="945" alt="Screenshot 2026-11-30 155715" src="https://github.com/user-attachments/assets/79e608e9-3727-4fa2-a7c6-0f0c9dbc57df" /><br><br>

- Burp Suite Repeater sending a group of 31 parallel `POST /api/folders.php` requests and receiving `"status": 200`, `"success": true`, and `"total_folders": 16`.
  <img width="1823" height="583" alt="image" src="https://github.com/user-attachments/assets/7acdc0bc-78f7-4392-a54f-e0b5f56d5c7d" /><br><br>

- Updated Engineering Space folder list displaying 8 duplicate folders all named `Team 10`, pushing the workspace well past its 10-folder limit.
  <img width="1862" height="1077" alt="image" src="https://github.com/user-attachments/assets/dab44d9f-5ef4-454e-9c9c-772b673b354a" /><br>


## Impact
Because the folder quota and name uniqueness checks suffer from a Time-of-Check to Time-of-Use (TOCTOU) flaw:
- **Plan & Quota Limit Bypass:** Attackers can exceed workspace storage or resource limits (`16+` folders instead of `10`) without upgrading their subscription tier.
- **Data Integrity & Namespace Collision:** Creating multiple folders with identical names within the same `space_id` breaks uniqueness assumptions, potentially causing ambiguous lookups, broken references, or UI confusion when attaching knowledge sources.

## Remediation
1. **Enforce Database Uniqueness Constraints:** Add a composite `UNIQUE` constraint on `(space_id, name)` in the `folders` table so the database strictly rejects duplicate folder names within the same space at the storage layer.
2. **Use Atomic Transactions & Row Locking:** Wrap the folder count check and insertion inside a single database transaction using `SELECT ... FOR UPDATE` on the parent space record (`spaces.id = 4`) so concurrent requests execute sequentially and cannot exceed the 10-folder cap.
