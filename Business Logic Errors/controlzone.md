## Title
ControlZone - Negative Quantity Manipulation in Shopping Cart Allows Arbitrary Order Total Reduction

## Description
**Affected URL:** https://controlzone.pwnedbox.site/cart/update (initiated from https://controlzone.pwnedbox.site/cart)

A business logic vulnerability exists in the shopping cart update endpoint (`/cart/update`) on `controlzone.pwnedbox.site`. When a user updates the quantity of an item in their cart, the application fails to validate that the `quantity` parameter is a positive integer. By intercepting the `POST /cart/update` request and setting `quantity` to a negative value (such as `-1`), an attacker generates a negative subtotal (`-₹2,149`) that offsets the cost of other items in the cart, allowing them to purchase expensive merchandise for a minimal amount (`₹13` instead of `₹4,311`).

## Steps to Reproduce
1. Log in to `https://controlzone.pwnedbox.site/` and add two products to the shopping cart (e.g., **Nextech Klutch One Gamepad Controller** at `₹2,162` and **Zebronics Max Link Pro Wireless Controller** at `₹2,149`, totaling `₹4,311`).
2. Navigate to the **Shopping Cart** (`https://controlzone.pwnedbox.site/cart`), click **Update** next to one of the items, and intercept the `POST /cart/update` request in a proxy tool (e.g., Burp Suite).
3. Modify the `quantity` parameter in the request body from `1` to `-1` (`product_id=3&quantity=-1`) and forward the request.
4. Observe that the cart calculates a negative subtotal of `-₹2,149` for the second item, reducing the order total from `₹4,311` to `₹13`.
5. Click **Checkout** and complete the payment to confirm **Order #1014** (`https://controlzone.pwnedbox.site/order/1014`) is processed and paid at `₹13`.

## POC (Proof of Concept)
**Target Endpoint:** `https://controlzone.pwnedbox.site/cart/update`

**Original HTTP Request:**
```http
POST /cart/update HTTP/2
Host: controlzone.pwnedbox.site
Cookie: PADHUBSESSID=70de15f11603253e1743e47253c6ea02
Content-Type: application/x-www-form-urlencoded
Content-Length: 62

_csrf=5fc552ae63bc9bd9f6af817d1c48fd04&product_id=3&quantity=1
```

**Manipulated HTTP Request:**
```http
POST /cart/update HTTP/2
Host: controlzone.pwnedbox.site
Cookie: PADHUBSESSID=70de15f11603253e1743e47253c6ea02
Content-Type: application/x-www-form-urlencoded
Content-Length: 63

_csrf=5fc552ae63bc9bd9f6af817d1c48fd04&product_id=3&quantity=-1
```

**Visual Evidence:**
- Shopping cart (`controlzone.pwnedbox.site/cart`) showing two controllers totaling `₹4,311` prior to manipulation.
  <img width="1490" height="892" alt="image" src="https://github.com/user-attachments/assets/14dd8a2a-fccb-4618-b304-a9870f98754c" /><br><br>

- Burp Suite intercept of `POST /cart/update` modifying `quantity=1` to `quantity=-1` for `product_id=3`.
  <img width="512" height="610" alt="image" src="https://github.com/user-attachments/assets/4e894fc4-601c-445d-a29b-0b0097b7edc3" /><br><br>

- Updated shopping cart displaying `QTY: -1` and `SUBTOTAL: -₹2,149`, reducing the final **Total** to `₹13`.
  <img width="1620" height="686" alt="image" src="https://github.com/user-attachments/assets/4fc4e741-ffe8-4b2b-9d13-318b89be8698" /><br><br>

- Order confirmation screen (`controlzone.pwnedbox.site/order/1014`) confirming **Order #1014** was successfully placed and paid at `₹13` for the `₹2,162` gamepad controller.
  <img width="1662" height="762" alt="Screenshot 2026-12-01 212739" src="https://github.com/user-attachments/assets/9a6775f7-2139-4128-aa6d-97d797878573" /><br>


## Impact
Because the backend fails to reject negative quantities in cart updates and checkout calculations:
- **Direct Financial Loss:** Attackers can offset the price of high-value products using negative-quantity items in the same cart, purchasing hardware for virtually nothing (e.g., paying `₹13` for a `₹2,162` controller).
- **Inventory & Accounting Corruption:** Orders containing negative quantities and negative line-item subtotals distort inventory tracking, fulfillment workflows, and financial reconciliation.

## Remediation
1. **Enforce Positive Integer Validation:** Validate `quantity` strictly on the backend in both `/cart/update` and checkout endpoints to ensure it is a positive integer (`quantity >= 1`), rejecting `0` or negative values with a `400 Bad Request` error (or treating `0` explicitly as item removal).
2. **Enforce Minimum Order Total Checks:** Add server-side assertions during checkout calculation verifying that every line-item subtotal is strictly positive (`subtotal > 0`) and that the final order total equals the sum of valid positive line items before initiating payment.
