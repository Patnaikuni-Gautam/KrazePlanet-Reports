## Title
ContentForge Marketplace - Negative Item Quantity in Bulk Purchase Endpoint Allows Order Total Reduction

## Description
**Affected URL:** https://marketplace.pwnedbox.site/index.php?action=purchases-bulk (initiated from https://marketplace.pwnedbox.site/index.php?action=review-order)

A business logic vulnerability exists in the bulk purchase endpoint (`/index.php?action=purchases-bulk`) on `marketplace.pwnedbox.site`. When a user confirms an order on the review page, the frontend sends a JSON payload mapping item identifiers to their quantities (`{"items":{"article_1500":1,"expert_1000":1}}`). Because the backend fails to validate that item quantities are positive integers (`quantity >= 1`), an attacker can intercept the JSON request and change a secondary item's quantity to `-1`, generating a negative line-item charge (`-$95.00`) that offsets the cost of the primary service (`$100.00`) and reduces the wallet deduction from `$195.00` to `$5.00`.

## Steps to Reproduce
1. Log in to `https://marketplace.pwnedbox.site/` with a funded wallet (`$300.00` balance) and add two content packages to the order builder (e.g., **1500 Words** at `$100.00` and **Expert Writer — 1000 Words** at `$95.00`, totaling `$195.00`).
2. Navigate to **Review your order** (`https://marketplace.pwnedbox.site/index.php?action=review-order`), click **Confirm & pay**, and intercept the `POST /index.php?action=purchases-bulk` JSON request in Burp Suite.
3. Modify the quantity for `expert_1000` in the JSON body from `1` to `-1` (`"expert_1000":-1`) and forward the request.
4. Observe the order confirmation screen (`Order #18`) confirming only `$5.00` (`$100.00 - $95.00`) was deducted from the wallet, leaving a `$295.00` balance.

## POC (Proof of Concept)
**Target Endpoint:** `https://marketplace.pwnedbox.site/index.php?action=purchases-bulk`

**Original HTTP Request:**
```http
POST /index.php?action=purchases-bulk HTTP/2
Host: marketplace.pwnedbox.site
Cookie: PHPSESSID=bb81f251a21e7d0164eb5d7873bad924
Content-Type: application/json
Content-Length: 44

{
  "items":{
    "article_1500":1,
    "expert_1000":1
  }
}
```

**Manipulated HTTP Request:**
```http
POST /index.php?action=purchases-bulk HTTP/2
Host: marketplace.pwnedbox.site
Cookie: PHPSESSID=bb81f251a21e7d0164eb5d7873bad924
Content-Type: application/json
Content-Length: 45

{
  "items":{
    "article_1500":1,
    "expert_1000":-1
  }
}
```

**Visual Evidence:**
- Order review screen (`marketplace.pwnedbox.site/index.php?action=review-order`) showing an initial order total of `$195.00` (`1× 1500 Words` + `1× Expert Writer — 1000 Words`) against a `$300.00` wallet balance.
  <img width="1227" height="788" alt="image" src="https://github.com/user-attachments/assets/b5d50084-cb42-4761-934b-0388cf25f044" /><br><br>

- Burp Suite intercept of `POST /index.php?action=purchases-bulk` modifying `"expert_1000":1` to `"expert_1000":-1`.
  <img width="1345" height="778" alt="image" src="https://github.com/user-attachments/assets/ec810bd6-ec08-42d7-9982-02301825aeb6" /><br><br>

- Order confirmation page (**Order #18**) displaying *"Order placed! $5.00 was deducted from your wallet."* with `-1× Expert Writer — 1000 Words @ $95.00` (`-$95.00`) offsetting the `$100.00` article order (`Wallet balance after: $295.00`).
  <img width="671" height="511" alt="image" src="https://github.com/user-attachments/assets/5e1fcd05-ec20-4427-8a5a-e6c60edfc798" /><br>


## Impact
Because the backend deducts wallet funds based on unvalidated client-supplied item quantities:
- **Direct Financial & Wallet Balance Abuse:** Attackers can purchase `$100.00` content services for `$5.00` by pairing them with negative-quantity items in the same bulk request, preserving `$295.00` of their `$300.00` wallet balance.
- **Order & Fulfillment Corruption:** Submitting negative item quantities (`-1× Expert Writer — 1000 Words`) corrupts writer assignment queues, order records, and platform accounting.

## Remediation
1. **Enforce Positive Integer Validation:** Validate every item quantity in `POST /index.php?action=purchases-bulk` on the backend to ensure each value is a positive integer (`quantity >= 1`), rejecting `0` or negative values with a `400 Bad Request` error.
2. **Validate Minimum Line-Item & Order Totals:** Add server-side assertions confirming that every line-item subtotal is strictly positive (`subtotal > 0`) and that the final wallet deduction equals the sum of valid positive items before debiting the user's balance.
