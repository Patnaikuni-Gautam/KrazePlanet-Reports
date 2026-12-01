## Title
RetailZone - Client-Side Price Manipulation Allows Purchasing Products for ₹1

## Description
**Affected URL:** https://retailzone.pwnedbox.site/subdomains/retailzone/cart/add (initiated from https://retailzone.pwnedbox.site/subdomains/retailzone/product/7)

A business logic vulnerability exists in the shopping bag endpoint (`/subdomains/retailzone/cart/add`) on `retailzone.pwnedbox.site`. When a user adds an item to their bag, the client sends the item's price directly in the `price` POST parameter (`price=2499` for a `₹2,499` product). Because the backend trusts this client-supplied price without validating it against the authoritative product price in the database, an attacker can intercept the request, lower `price` to `1` (`₹1`), and complete checkout at the manipulated price.

## Steps to Reproduce
1. Log in to `https://retailzone.pwnedbox.site/` and navigate to a product page (e.g., **Polo T-Shirt 3-Pack** by Allen Solly listed at `₹2,499`, `https://retailzone.pwnedbox.site/subdomains/retailzone/product/7`).
2. Select a size (`S`), click **Add to Bag**, and intercept the `POST /subdomains/retailzone/cart/add` request in a proxy tool (e.g., Burp Suite).
3. Modify the `price` parameter in the request body from `2499` to `1` (`product_id=7&price=1&size=S`) and forward the request.
4. Navigate to **My Bag** and proceed through checkout to confirm **Order #1012** (`https://retailzone.pwnedbox.site/subdomains/retailzone/order/1012`) is placed and paid at `₹100` (`₹1` item subtotal + `₹99` delivery).

## POC (Proof of Concept)
**Target Endpoint:** `https://retailzone.pwnedbox.site/subdomains/retailzone/cart/add`

**Original HTTP Request:**
```http
POST /subdomains/retailzone/cart/add HTTP/2
Host: retailzone.pwnedbox.site
Cookie: RETAILZONESID=9313bd99e62ceb06fe69517c6e14dd3e
Content-Type: application/x-www-form-urlencoded
Content-Length: 69

_csrf=95b34c52563529afc16277ce22df6fe3&product_id=7&price=2499&size=S
```

**Manipulated HTTP Request:**
```http
POST /subdomains/retailzone/cart/add HTTP/2
Host: retailzone.pwnedbox.site
Cookie: RETAILZONESID=9313bd99e62ceb06fe69517c6e14dd3e
Content-Type: application/x-www-form-urlencoded
Content-Length: 66

_csrf=95b34c52563529afc16277ce22df6fe3&product_id=7&price=1&size=S
```

**Visual Evidence:**
- Product page (`retailzone.pwnedbox.site/subdomains/retailzone/product/7`) displaying **Polo T-Shirt 3-Pack** listed at `₹2,499`.
  <img width="1412" height="785" alt="Screenshot 2026-12-01 214503" src="https://github.com/user-attachments/assets/84309f95-b476-4584-8060-64b8d2249347" /><br><br>

- Burp Suite intercept of `POST /subdomains/retailzone/cart/add` modifying `price=2499` to `price=1`.
  <img width="595" height="677" alt="image" src="https://github.com/user-attachments/assets/899a4567-935f-4160-906e-31f95c132f80" /><br><br>

- **My Bag** view reflecting the manipulated item price of `₹1` (`Total: ₹100` including `₹99` delivery).
  <img width="768" height="436" alt="Screenshot 2026-12-01 214546" src="https://github.com/user-attachments/assets/118e502e-4577-48a3-88b6-eed153b106f2" /><br><br>

- Order confirmation page (`retailzone.pwnedbox.site/subdomains/retailzone/order/1012`) confirming **Order #1012** was placed, marked as `DELIVERED`, and paid at `₹100` (`₹1` subtotal).
  <img width="1347" height="876" alt="Screenshot 2026-12-01 214633" src="https://github.com/user-attachments/assets/0b3d8c2d-844b-4f24-8fe2-bc091215c934" /><br>


## Impact
Because product pricing is accepted directly from client-controlled request parameters:
- **Direct Financial Loss:** Attackers can purchase any apparel or merchandise on the storefront for `₹1` instead of its retail price (`₹2,499`).
- **Return & Refund Abuse:** Combined with the order status and return flow (`You can now initiate a return`), attackers can manipulate item prices and distort accounting, inventory, and refund records.

## Remediation
1. **Remove `price` from Client Requests:** Accept only `product_id`, `size`, and `quantity` in `POST /subdomains/retailzone/cart/add`, and remove the `price` parameter from the client payload entirely.
2. **Fetch Authoritative Prices Server-Side:** Look up the canonical product price directly from the backend `products` table using `product_id` when adding items to the bag and recalculate all line-item totals server-side before processing payment at checkout.
