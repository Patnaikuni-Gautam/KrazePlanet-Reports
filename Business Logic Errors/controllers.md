## Title
PCHub Store - Race Condition / Coupon Stacking Allows Unlimited Discount Reuse

## Description
**Affected URL:** https://controllers.pwnedbox.site/subdomains/controllers/cart/apply-coupon (initiated from https://controllers.pwnedbox.site/subdomains/controllers/cart)

A business logic and race condition vulnerability exists in the coupon redemption endpoint (`/subdomains/controllers/cart/apply-coupon`) on `controllers.pwnedbox.site`. While the application states *"Only one coupon can be used per order"* and limits the `WELCOME20` promotional code to a single 20% discount, the backend fails to atomically lock or validate whether the coupon has already been applied to the active cart session—and further permits re-application via trailing whitespace (`WELCOME20+`). By sending multiple concurrent `POST` requests in parallel, an attacker can stack the `WELCOME20` coupon dozens of times (`31×` times), wiping out nearly the entire item subtotal (`-₹29,968` off a `₹29,998` subtotal) and completing checkout for only the shipping fee plus `₹30`.

## Steps to Reproduce
1. Log in to `https://controllers.pwnedbox.site/subdomains/controllers/cart` with items in the shopping cart (e.g., `2× Samsung 990 Pro 2TB NVMe` totaling `₹29,998` subtotal + `₹9,900` shipping = `₹39,898`).
2. Enter the promotional code `WELCOME20` in the **Coupons & Offers** field, click **Apply**, and intercept the `POST /subdomains/controllers/cart/apply-coupon` request in Burp Suite.
3. Send the captured request to Burp Repeater, duplicate it across 30 tabs (with `coupon_code=WELCOME20+`), and execute them simultaneously using **Send group (parallel)**.
4. Refresh the **Shopping Cart** page and observe multiple *"Coupon WELCOME20 applied successfully."* banners, reducing the subtotal by `₹29,968` (`Total: ₹9,930`).
5. Click **Checkout** and complete payment to confirm **Order #1007** (`https://controllers.pwnedbox.site/subdomains/controllers/order/1007`) is placed and paid at `₹9,930` (`KP{coupon_business_logic_bypass}`).

## POC (Proof of Concept)
**Target Endpoint:** `https://controllers.pwnedbox.site/subdomains/controllers/cart/apply-coupon`

**HTTP Request (Sent Concurrently in Parallel):**
```http
POST /subdomains/controllers/cart/apply-coupon HTTP/2
Host: controllers.pwnedbox.site
Cookie: PCHUBBID=6c3ceff7019af3810da36e5fcc1110cb
Content-Type: application/x-www-form-urlencoded
Content-Length: 61

_csrf=4d9d2b1373ae4073dalcd2b8e49cea96&coupon_code=WELCOME20+
```

**Visual Evidence:**
- Shopping cart (`controllers.pwnedbox.site/subdomains/controllers/cart`) showing an initial order total of `₹39,898` before applying `WELCOME20`.
  <img width="1885" height="882" alt="image" src="https://github.com/user-attachments/assets/73204cb8-e3c6-4cb2-8652-875c8c3b1939" /><br><br>

- Burp Suite Repeater sending a group of 30 parallel `POST /subdomains/controllers/cart/apply-coupon` requests (`HTTP/2 302 Found` redirecting back to `/cart`).
  <img width="912" height="937" alt="image" src="https://github.com/user-attachments/assets/e65095f5-de34-47d5-9375-7e9353c18235" /><br><br>

- Updated shopping cart showing stacked *"Coupon WELCOME20 applied successfully."* notifications and a `₹29,968` discount (`Total: ₹9,930`).
  <img width="1343" height="1036" alt="image" src="https://github.com/user-attachments/assets/06503080-59a4-42cf-9e34-cefdb54b3e06" /><br><br>

- Order confirmation page (`controllers.pwnedbox.site/subdomains/controllers/order/1007`) confirming **Order #1007** was paid at `₹9,930` after applying `WELCOME20` `31×` times.
  <img width="1340" height="811" alt="image" src="https://github.com/user-attachments/assets/0e423611-cd63-48f3-8668-3be72d8e4461" /><br><br>


## Impact
Because coupon redemption lacks input normalization, idempotency, and concurrency locking:
- **Near-Total Financial Loss on Orders:** Attackers can stack single-use percentage coupons repeatedly to reduce high-value merchandise subtotals to almost zero (`₹30` for `₹29,998` worth of NVMe SSDs).
- **Promotional Budget Abuse:** Bypasses single-coupon-per-order business rules (`Only one coupon can be used per order`) across the storefront.

## Remediation
1. **Normalize & Deduplicate Coupon Codes:** Trim whitespace (`trim()`) and normalize case (`strtoupper()`) on `coupon_code` before validation, and store applied coupons in a normalized set/table keyed by `(cart_id, coupon_code)` with a database `UNIQUE` constraint.
2. **Use Atomic Transactions & Row Locking:** Wrap coupon validation and discount calculation inside a database transaction using `SELECT ... FOR UPDATE` on the user's cart record so concurrent parallel requests cannot bypass the one-coupon-per-order check.
3. **Recalculate Discounts Idempotently:** Compute the order discount dynamically from the distinct active coupon(s) attached to the cart rather than subtracting a percentage from the running subtotal on every request.
