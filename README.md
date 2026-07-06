# aws-lab-01-account-hardening
docs: account hardening baseline (root MFA, IAM admin, budget alert)

Goal

Secure a fresh AWS account against the most common account-level risks —
root exposure, missing MFA, and surprise billing — before building anything
on top of it.

Architecture / Setup


1 AWS account (free tier), account alias rizalganie12
Scope: account-level (IAM Security Credentials is global — no region binding)
Tools: AWS Console, IAM, AWS Budgets


Steps


Enabled MFA (virtual) on the root user.
Confirmed root has zero access keys (none existed — kept it that way).
Set a strong IAM account password policy.
Created an IAM admin user + admin group; stopped using root for daily work.
Set up a monthly AWS Budget + billing alert.


Errors I hit & fixes

No hard errors this round — the account came up clean. The real friction was
conceptual, not technical: I couldn't see why you'd separate the root user
from an admin IAM user if the admin already has full access. That confusion is
answered below.

What I learned

The point of not using root isn't about how much power root has — it's about
what you can't do to root.


Root cannot be governed. IAM policies, permission boundaries, and conditions
do not apply to the root user. You cannot scope it down or revoke its power.
Root cannot be cleanly recovered. If a root credential leaks, there's no
policy you can attach to contain it — the attacker owns the whole account with
no guardrails.
An IAM admin user is different. Even with AdministratorAccess, it's still
under IAM: I can rotate it, disable it, require MFA, attach a permission
boundary, and read exactly what it did in CloudTrail.


So the pattern is: treat root as a "break-glass" identity — lock it down
(MFA on, no access keys, strong password) and only use it for the handful of
root-only tasks. Do all daily work through an IAM identity. This is
least privilege and blast-radius reduction applied at the account level.

Next


Enable CloudTrail (multi-region trail) — right now there is no audit log.
Enable IAM Access Analyzer to catch unintended external access.
Next lab: least-privilege IAM policies (move the admin user off blanket
AdministratorAccess).
