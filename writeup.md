I thought root and admin user were the same. Why separate them?
Today I started my journey into cloud security, aiming for a remote AWS role. The first thing I had to do was make my own account so I could build real labs. AWS gives new users $200 in credit — of course I took that.
So, talking about cloud security in AWS: before a fresh account can be used, the first job is to secure it. And "securing" a fresh AWS account basically means understanding and configuring IAM.
I did a few basic account-security steps: enabled MFA on the root user, confirmed the account had zero access keys, and then separated the root account from an administrator account. What's the difference? The permissions I set are almost the same — but I don't use root for daily work.
So why bother, if they can both do everything?
Here's what clicked for me. Root access can't be governed. IAM policies, permission boundaries, conditions — none of them apply to the root user. You can't scope it down, and you can't take its power away. An admin user is different: even with full access, it's still under IAM. I can rotate it, disable it, force MFA on it, or shrink its permissions later. If it ever gets compromised, I can revoke it.
Root has no such brake. If a root credential leaks, the attacker owns the whole account with nothing to stop them.
That's why root is a "break-glass" identity — you lock it down (MFA on, no access keys, strong password) and only touch it for the few tasks that require root. Everything else runs through an identity you can actually control. It's least privilege applied at the account level, and it took me building the account myself to actually feel why it matters.
I documented the full setup here: github.com/rizzalaulia/aws-lab-01-account-hardening
Next: enabling CloudTrail — right now I have no audit log of who did what.
