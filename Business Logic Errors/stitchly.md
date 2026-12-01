## Title
Stitchly - Client-Side Price Manipulation Allows Purchasing Products at Arbitrary Prices

## Description
**Affected URL:** https://stitchly.pwnedbox.site/index.php?action=add-to-cart (initiated from https://stitchly.pwnedbox.site/index.php?action=product&id=2)

A business logic vulnerability exists in the shopping cart endpoint (`/index.php?action=add-to-cart`) on `stitchly.pwnedbox.site`. When a user adds a product to the cart, the client sends the item's price directly in the `unit_price_cents` POST body parameter (`unit_price_cents=6400` for a `$64.00` product). Because the backend trusts this client-supplied price without validating it against the authoritative product price in the database, an attacker can intercept the request and lower `unit_price_cents` to an arbitrary amount (such as `005` for `$0.05`) and complete checkout at the manipulated price.

## Steps to Reproduce
1. Log in to `https://stitchly.pwnedbox.site/` and navigate to a product page (e.g., **Striped Dress Shirt** listed at `$64.00`, `https://stitchly.pwnedbox.site/index.php?action=product&id=2`).
2. Select a size and quantity, click **ADD TO CART**, and intercept the `POST /index.php?action=add-to-cart` request in a proxy tool (e.g., Burp Suite).
3. Modify the `unit_price_cents` parameter in the request body from `6400` (`$64.00`) to `005` (`$0.05`) and forward the request.
4. Navigate to **Cart** (`https://stitchly.pwnedbox.site/index.php?action=cart`) and proceed through checkout (`https://stitchly.pwnedbox.site/index.php?action=order&id=6`) to confirm the order is placed and charged at the manipulated item price (`$0.05` subtotal + `$8.00` shipping = `$8.05`).

## POC (Proof of Concept)
**Target Endpoint:** `https://stitchly.pwnedbox.site/index.php?action=add-to-cart`

**Original HTTP Request:**
```http
POST /index.php?action=add-to-cart HTTP/2
Host: stitchly.pwnedbox.site
Cookie: PHPSESSID=85758cfdcf0fc6fcfedf3a2259663702
Content-Type: application/x-www-form-urlencoded
Content-Length: 47

product_id=2&unit_price_cents=6400&size=S&qty=1
```

**Manipulated HTTP Request:**
```http
POST /index.php?action=add-to-cart HTTP/2
Host: stitchly.pwnedbox.site
Cookie: PHPSESSID=85758cfdcf0fc6fcfedf3a2259663702
Content-Type: application/x-www-form-urlencoded
Content-Length: 47

product_id=2&unit_price_cents=005&size=S&qty=1
```

**Visual Evidence:**
- Product page (`stitchly.pwnedbox.site/index.php?action=product&id=2`) showing the **Striped Dress Shirt** priced at `$64.00`.
  <img width="1466" height="737" alt="Screenshot 2026-12-01 211719" src="https://github.com/user-attachments/assets/b59717e2-1fb0-48bb-9116-986b59156dde" /><br><br>

- Burp Suite intercept of `POST /index.php?action=add-to-cart` modifying `unit_price_cents=6400` to `unit_price_cents=005`.
  <img width="537" height="732" alt="image" src="https://github.com/user-attachments/assets/593273c1-c415-42b1-b628-bae0f79faa1f" /><br><br>

- Cart view (`stitchly.pwnedbox.site/index.php?action=cart`) reflecting the manipulated item price of `$0.05` (`$8.05` total with shipping).
  <img width="832" height="661" alt="image" src="https://github.com/user-attachments/assets/523c1889-e1d4-4534-a4f9-ae795c17031c" /><br><br>

- Order confirmation page (`stitchly.pwnedbox.site/index.php?action=order&id=6`) confirming **Order #6** was successfully placed and charged `$8.05` for `1× Striped Dress Shirt (S) @ $0.05`.
  <img width="1543" height="566" alt="Screenshot 2026-12-01 212001" src="https://github.com/user-attachments/assets/cdd7e9a6-c99c-4d04-84a2-ebff590a9ce5" /><br>


## Impact
Because product pricing is accepted directly from client-controlled request parameters:
- **Direct Financial Loss:** Attackers can purchase any merchandise on the platform for a fraction of its retail value (e.g., buying a `$64.00` dress shirt for `$0.05`).
- **Inventory & Order Integrity Compromise:** Legitimate orders are processed and fulfilled at unauthorized prices, distorting revenue accounting and inventory valuation.

## Remediation
1. **Remove Price Parameters from Client Requests:** Accept only `product_id`, `size`, and `qty` in `POST /index.php?action=add-to-cart`, and remove `unit_price_cents` from the client payload entirely.
2. **Fetch Authoritative Prices Server-Side:** Look up the canonical `unit_price_cents` directly from the backend `products` table using `product_id` both when adding items to the cart and again when calculating the final payment total at checkout.
3. **Validate Quantities & Monetary Values:** Enforce strict server-side validation to reject non-positive integers (`qty <= 0`) or unexpected parameter tampering.
