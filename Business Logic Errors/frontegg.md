## Title
Frontegg - Domain Restriction Policy Bypass via Unicode Homograph (`yopmaİl.com`)

## Description
**Affected URL:** https://frontegg.pwnedbox.site/index.php?action=invite

A business logic and input normalization vulnerability exists in the user invitation feature on `frontegg.pwnedbox.site`. While the organization (`matix`) enforces an invite policy blocking the `yopmail.com` domain (`test@yopmail.com`), the domain blocklist performs a strict ASCII string comparison without normalizing Unicode characters or converting internationalized domain names (IDNs) to Punycode. By substituting the Latin lowercase `i` with a Unicode Latin capital letter I with dot above (`İ`, `U+0130`) in `test@yopmaİl.com`, an attacker bypasses the domain restriction policy, delivers the invitation email, and activates an unauthorized member account.

## Steps to Reproduce
1. Log in to `https://frontegg.pwnedbox.site/index.php?action=invite` under the `matix` organization, where invites to `yopmail.com` are blocked by organization policy.
2. Attempt to invite `test@yopmail.com` and observe the rejection message: *"Blocked: test@yopmail.com — Sorry, you can't invite users with this domain due to your organization's restrictions."*
3. Enter `test@yopmaİl.com` (replacing the ASCII `i` with the Unicode dotted capital `İ` / `U+0130`) in the **Email & Role** field, select `Member`, and click **Send invites**.
4. Observe that the invite bypasses the blocklist (*"Invite sent to test@yopmaİl.com"*), arrives in the webmail inbox, and allows clicking **Activate** to join `matix` as a `Member`.

## POC (Proof of Concept)
**Target Endpoint:** `https://frontegg.pwnedbox.site/index.php?action=invite`

**Blocked Input:**
```text
test@yopmail.com
```

**Bypass Payload (Unicode `U+0130` Homograph):**
```text
test@yopmaİl.com
```

**Visual Evidence:**
- Invite Users interface (`frontegg.pwnedbox.site/index.php?action=invite`) blocking `test@yopmail.com` due to organization domain restrictions.<br>
  <img width="727" height="476" alt="image" src="https://github.com/user-attachments/assets/ec8b5c9e-9964-4fef-b4ca-7e05dc629355" /><br><br>

- Successful invite submission using `test@yopmaİl.com` showing *"✓ Invite sent to test@yopmaİl.com"* and the delivered activation email in Webmail.
  <img width="1501" height="646" alt="image" src="https://github.com/user-attachments/assets/8d1d6794-12d9-4b0b-8d17-71a7272f298e" /><br><br>

- Account activation confirmation displaying *"Account activated — test@yopmaİl.com has joined matix as Member."*
  <img width="1345" height="445" alt="image" src="https://github.com/user-attachments/assets/1822d63a-e7e3-4372-827f-2fa52634a609" /><br>


## Impact
Because domain restriction checks fail to normalize Unicode homographs or enforce Punycode/NFKC canonicalization:
- **Organization Security Policy Bypass:** Users can invite external or disposable email domains explicitly prohibited by the organization's allowlist/blocklist policies.
- **Unauthorized Workspace Access:** Unapproved external accounts can onboard into the `matix` tenant as active `Member` users, gaining access to internal organization resources.

## Remediation
1. **Normalize & Canonicalize Email Domains:** Apply Unicode NFKC normalization (`Normalizer::FORM_KC`) and convert internationalized domain names to ASCII Punycode (`idn_to_ascii()`) before evaluating email addresses against domain allowlists or blocklists.
2. **Use Strict Domain Allowlisting:** Where possible, enforce an explicit allowlist of approved corporate domains (e.g., `@matix.com`) rather than relying solely on a blocklist of known disposable providers.
