## Title
Hacker101 CTF - Race Condition in Flag Submission Point Multiplier

## Description
**Affected URL:** https://dropper.pwnedbox.site/submit.php (initiated from https://dropper.pwnedbox.site/index.php)

A Race Condition vulnerability exists in the CTF flag submission endpoint (`/submit.php`) on `dropper.pwnedbox.site`. Submitting a valid flag is intended to award points once and mark the flag as already submitted (`?error=already_submitted`). However, the server does not lock or atomically validate whether the flag has already been redeemed before incrementing the player's score and challenge completion count. By sending multiple concurrent `POST /submit.php` requests in parallel, an attacker can redeem the exact same flag multiple times and inflate their score.

## Steps to Reproduce
1. Log in to `https://dropper.pwnedbox.site/index.php` and obtain a valid challenge flag (e.g., `FLAG^a1b2c3d4e5f6g7h8^`).
2. Enter the flag in the **Submit Flag** modal, submit it, and intercept the `POST /submit.php` request in a proxy tool (e.g., Burp Suite).
3. Duplicate the captured request across multiple Repeater tabs (e.g., 30 requests) and send the entire group simultaneously using **Send group (parallel)** (HTTP/2 single-packet attack).
4. Refresh `https://dropper.pwnedbox.site/index.php` and observe that the challenge completion counter exceeds the maximum (`6 / 1` with a `Race Triggered` badge) and the player's score is multiplied accordingly (`6 / 26 points`).

## POC (Proof of Concept)
**Target Endpoint:** `https://dropper.pwnedbox.site/submit.php`

**HTTP Request (Sent Concurrently in Parallel):**
```http
POST /submit.php HTTP/2
Host: dropper.pwnedbox.site
Cookie: PHPSESSID=994e693fc89e43959a2c05100a48a16e
Content-Type: application/x-www-form-urlencoded
Content-Length: 31
Origin: [https://dropper.pwnedbox.site](https://dropper.pwnedbox.site)
Referer: [https://dropper.pwnedbox.site/index.php](https://dropper.pwnedbox.site/index.php)

flag=FLAG%5Ea1b2c3d4e5f6g7h8%5E
```

**HTTP Response (Successful Concurrent Requests):**
```http
HTTP/2 302 Found
Location: index.php?congrats=many
```

**Visual Evidence:**
- Initial CTF dashboard (`dropper.pwnedbox.site/index.php`) showing `0 / 26 points` and `0 / 1` completion for *"A little something to get you started"* prior to submission.
  <img width="1907" height="852" alt="Screenshot 2026-11-30 153654" src="https://github.com/user-attachments/assets/323fdbab-b039-4f9c-b58a-045941eddb72" /><br><br>

- Burp Suite Repeater sending a group of 30 parallel `POST /submit.php` requests and receiving `302 Found` redirects to `index.php?congrats=many`.
  <img width="1760" height="551" alt="image" src="https://github.com/user-attachments/assets/8934a2c3-862a-43f6-8a28-87a93aa90aca" /><br><br>

- Updated CTF dashboard displaying `6 / 1` completion (`Race Triggered`), `6 / 26 points` earned from a single 1-point flag, and the *"You have already submitted this flag."* warning on subsequent requests.
  <img width="1896" height="867" alt="image" src="https://github.com/user-attachments/assets/73bbea75-dd81-452e-9bbc-1fc7ceaf97fe" /><br>


## Impact
Because the flag redemption check suffers from a Time-of-Check to Time-of-Use (TOCTOU) flaw:
- **Leaderboard & Score Manipulation:** Attackers can arbitrarily inflate their CTF score by repeatedly redeeming trivial flags in parallel.
- **Unauthorized Private Invitation Unlock:** By multiplying points from a single trivial flag past the `26 points` threshold, an attacker can unlock private HackerOne invitations without solving the remaining challenges.
- **Platform Integrity Compromise:** Undermines fair competition and invalidates challenge completion metrics across the CTF platform.

## Remediation
1. **Enforce Database Uniqueness Constraints:** Add a composite `UNIQUE` constraint on `(user_id, flag_id)` in the flag submissions table so the database strictly rejects duplicate flag redemptions at the storage layer.
2. **Use Atomic Transactions & Row Locking:** Wrap the submission check, insertion, and score calculation inside a single database transaction using `SELECT ... FOR UPDATE` on the user record (or `INSERT IGNORE` / `ON CONFLICT DO NOTHING`, awarding points only when `affected_rows === 1`).
3. **Derive Total Points Dynamically:** Calculate user point totals directly from distinct solved flags (`SUM(DISTINCT flag.points)`) rather than incrementally adding points on each request.
