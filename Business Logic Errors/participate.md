## Title
BugBridge - 2FA Requirement Bypass for Program Participation via Report Collaborator Invitation

## Description
**Affected URL:** https://participate.pwnedbox.site/index.php?action=submit-report&slug=ledgerly (and https://participate.pwnedbox.site/index.php?action=invitations)

A business logic vulnerability exists in the report submission and collaborator invitation workflow on `participate.pwnedbox.site`. Bug bounty programs such as **Ledgerly** enforce a mandatory Two-Factor Authentication policy (*"This program requires 2FA to submit reports"*), preventing researchers with `2FA off` from submitting reports or participating in the program. However, when a researcher with `2FA on` (`@alice`) submits a report and adds a user without 2FA (`@mallory`, `2FA off`) as a collaborator, the backend fails to verify whether the invited collaborator satisfies the program's 2FA security requirement—both during invitation creation and when the collaborator accepts the invitation. As a result, `@mallory` gains full collaborator access to the report inside **Ledgerly** and splits the `$300 – $10k` bounty despite having `2FA off`.

## Steps to Reproduce
1. Log in as a researcher with Two-Factor Authentication enabled (`@alice`, `2FA on`) and navigate to the report submission page for a 2FA-restricted program (`https://participate.pwnedbox.site/index.php?action=submit-report&slug=ledgerly`).
2. Fill in the report details (**Title**, **Severity**, **Vulnerability details**), enter a username whose account has 2FA disabled (`mallory`) in the **Collaborators (optional)** field, and click **Submit report**.
3. Log in as `@mallory` (`2FA off`), navigate to **Invitations** (`https://participate.pwnedbox.site/index.php?action=invitations`), and click **Accept** on the collaboration invitation for **Test** under **Ledgerly**.
4. View the report (`https://participate.pwnedbox.site/index.php?action=report&id=10`) and observe that `@mallory (2FA off)` is listed as an **Accepted** collaborator splitting the `$300 – $10k` bounty inside the 2FA-protected **Ledgerly** program.

## POC (Proof of Concept)
**Target Endpoints:**
- `https://participate.pwnedbox.site/index.php?action=submit-report&slug=ledgerly`
- `https://participate.pwnedbox.site/index.php?action=invitations`
- `https://participate.pwnedbox.site/index.php?action=report&id=10`

**Visual Evidence:**
- Report submission form (`submit-report&slug=ledgerly`) displaying the restriction *"This program requires 2FA to submit reports"*, submitted by `@alice` (`2FA on`) with `mallory` listed under **Collaborators**.
  <img width="1531" height="1085" alt="image" src="https://github.com/user-attachments/assets/820916da-56a8-4320-be2f-46b968fef410" /><br><br>

- Report view (`report&id=10`) showing `@mallory (2FA off)` added with a `Pending` collaboration status.
  <img width="1432" height="831" alt="image" src="https://github.com/user-attachments/assets/6beb6674-7ad2-40fe-95ea-ce272eb0e49c" /><br><br>

- Invitations page (`action=invitations`) logged in as `@mallory` (`2FA off`), allowing acceptance of the **Ledgerly** collaboration invite.
  <img width="1380" height="463" alt="image" src="https://github.com/user-attachments/assets/881a87e4-4565-4daa-89e3-d103005fef6e" /><br><br>

- Accepted report view (`report&id=10`) confirming `@mallory (2FA off)` has `Accepted` status and shares the `$300 – $10k` bounty (*"split 2 ways (reporter + 1 collaborator)"*).
  <img width="1523" height="976" alt="image" src="https://github.com/user-attachments/assets/cce5a7ea-b5fa-4071-933d-7ba03620230f" /><br><br>


## Impact
Because program-level 2FA enforcement is checked only against the primary report submitter and omitted from the collaborator invitation and acceptance flows:
- **Program Security Policy Bypass:** Researchers without Two-Factor Authentication (`2FA off`) can participate in private or restricted programs that mandate 2FA, gain access to confidential vulnerability reports, and receive bounty payouts.
- **Weakened Access Control on Sensitive Vulnerability Data:** Accounts lacking 2FA protection gain persistent read/collaborator access to sensitive program reports (`Ledgerly`), increasing the risk of unauthorized disclosure if the collaborator's account is compromised.

## Remediation
1. **Enforce Program 2FA Policies on Collaborator Invitations:** When adding a collaborator during report submission or via the **Add collaborator** endpoint on an existing report, verify on the backend that the target user has `2FA` enabled if the program requires 2FA, rejecting non-compliant users with a clear error message.
2. **Re-Validate 2FA Status Upon Invitation Acceptance:** Perform a server-side check when a user clicks **Accept** on `/index.php?action=invitations` to ensure their account still has `2FA` enabled before granting collaborator access to the report and bounty split.
