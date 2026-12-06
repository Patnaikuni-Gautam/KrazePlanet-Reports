## Title
SecureAuth - Redirect-Based Server-Side Request Forgery (SSRF) via Callback URL Validation Bypass

## Description
**Affected URL:** https://fetch.pwnedbox.site/

A redirect-based Server-Side Request Forgery (SSRF) vulnerability exists in the **Callback URL** testing feature on `fetch.pwnedbox.site`. While the application enforces a domain allowlist permitting only URLs under `secureauth.io`, validation is performed solely on the initial submitted URL, and the backend HTTP client follows HTTP redirects without re-validating the redirect target. By supplying an allowlisted URL that performs an open redirect to an internal address, an attacker bypasses the domain restriction and forces the server to issue requests to arbitrary internal endpoints.

## Steps to Reproduce
1. Navigate to `https://fetch.pwnedbox.site/` and open the **Applications** section (`Application: CRM Portal`).
2. Under **Callback URL**, enter a URL hosted on the permitted `secureauth.io` domain containing an open redirect parameter pointing to an internal target, click **Test Callback**, and intercept the `POST /` request.
3. Observe in the response under **Test Result** (`REDIRECT DETECTED`) that the server validates the initial `secureauth.io` host and follows the `302` redirect response, returning the full HTTP headers and response body from the target destination.

## POC (Proof of Concept)
**Target Endpoint:** `https://fetch.pwnedbox.site/`

**HTTP Request:**
```http
POST / HTTP/2
Host: fetch.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

url=<encoded_allowlisted_redirect_url>&test_callback=1
```

**Visual Evidence:**
- SecureAuth **Applications** interface (`fetch.pwnedbox.site`) enforcing the `secureauth.io` domain restriction on **Callback URL** while submitting an allowlisted redirect URL.
- Rendered **Test Result** panel confirming `REDIRECT DETECTED` alongside raw HTTP headers and response data returned after following the `302` redirect.

## Impact
Because outbound HTTP redirects are followed without re-validating destination hosts against the domain allowlist:
- **Domain Allowlist Bypass & Internal Network Access:** Attackers can bypass the `secureauth.io` restriction to reach loopback services, internal network hosts, and cloud metadata endpoints.
  <img width="1879" height="1006" alt="image" src="https://github.com/user-attachments/assets/4a8de99e-0fc2-471d-a335-e79035ce783b" /><br><br>

- **Sensitive Response Disclosure:** Full HTTP response headers and body contents from redirected destinations are rendered directly in the **Test Result** panel.
  <img width="1848" height="702" alt="image" src="https://github.com/user-attachments/assets/6b9624f4-e1ae-4b15-95bc-ae81fbd12cc0" /><br>


## Remediation
1. **Disable Automatic Redirects or Validate Every Hop:** Configure the HTTP client (`CURLOPT_FOLLOWLOCATION = false`) not to follow redirects automatically, or inspect every `Location` header manually against the `secureauth.io` allowlist and private IP blocklists before issuing subsequent requests.
2. **Restrict Raw Response Output:** Return only the final HTTP status code rather than rendering raw response headers and bodies in the callback test UI.
