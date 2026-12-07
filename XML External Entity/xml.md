## Title
GlobalTech - XML External Entity (XXE) Injection and Local File Read in Employee Search

## Description
**Affected URL:** https://xml.pwnedbox.site/index.php

An XML External Entity (XXE) injection vulnerability exists in the **Search Employees** endpoint (`POST /index.php`) on `xml.pwnedbox.site`. When searching the directory, the backend accepts `application/xml` requests and parses the XML payload with external entity resolution enabled, echoing the evaluated `<name>` parameter back inside the JSON response (`query.name`). Because DTD processing and external entities are not disabled, an attacker can define a `SYSTEM` entity referencing local server files (such as `file:///etc/passwd`) to read sensitive files directly from the host filesystem.

## Steps to Reproduce
1. Navigate to `https://xml.pwnedbox.site/index.php` and perform an employee search to capture the `POST /index.php` `application/xml` request in Burp Suite.
2. Send the request to Burp Repeater and define a `DOCTYPE` declaration containing an external entity pointing to a local file URI, referencing that entity inside the `<name>` XML element.
3. Send the modified request and observe the contents of `/etc/passwd` returned inside the `query.name` field of the JSON response.

## POC (Proof of Concept)
**Target Endpoint:** `https://xml.pwnedbox.site/index.php`

**HTTP Request:**
```http
POST /index.php HTTP/2
Host: xml.pwnedbox.site
Content-Type: application/xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [ <!ENTITY payload SYSTEM "<local_file_uri>"> ]>
<search>
  <name>&payload;</name>
  <department></department>
</search>
```

**HTTP Response Snippet:**
```json
{
  "status": "ok",
  "count": 0,
  "query": {
    "name": "root:x:0:0:root:/root:/bin/bash\ndaemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin\n...",
    "department": ""
  },
  "results": []
}
```

**Visual Evidence:**
- GlobalTech **Employee Directory** (`xml.pwnedbox.site/index.php`) search interface.
  <img width="1776" height="802" alt="image" src="https://github.com/user-attachments/assets/7ec1146d-cd42-463c-b8c6-b1732c9d0f5c" /><br><br>

- Burp Suite Repeater sending `POST /index.php` with an external entity inside `<name>` and receiving the contents of `/etc/passwd` reflected in `query.name`.
  <img width="1023" height="420" alt="image" src="https://github.com/user-attachments/assets/1a520248-e189-4611-b1f4-abf05a456b1e" /><br>

## Impact
Because the XML parser resolves arbitrary external entities and reflects parsed values in the API response:
- **Arbitrary Local File Disclosure:** Attackers can read sensitive local files from the server filesystem, including `/etc/passwd`, application source code, and configuration secrets.
- **Server-Side Request Forgery (SSRF):** Attackers can force the server to issue outbound HTTP/HTTPS requests to internal network services and cloud metadata endpoints.

## Remediation
1. **Disable External Entities and DTDs:** Configure the server-side XML parser to reject `DOCTYPE` declarations and disable external entity loading (e.g., setting `LIBXML_NONET` and disabling external entity resolution in PHP's `DOMDocument` / `SimpleXML` before parsing untrusted input).
2. **Adopt Safer Data Formats:** Use JSON (`application/json`) instead of XML for structured search queries where XML document features are not required.
