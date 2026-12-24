# Hardening Checklist — ShopSecure

Only test in an authorized staging environment. Record date, tester, environment, result, evidence and follow-up issue for every check.

## Critical / high priority
- [ ] Enforce server-side role-based and object-level authorization on every protected endpoint.
  - Verify: Customer A cannot read or change Customer B's profile, cart or orders; customer role cannot use admin operations.
- [ ] Recalculate product prices and order totals on the server.
  - Verify: A test request with a changed client-side total does not change the server-calculated amount.
- [ ] Verify payment notifications using the provider's documented signature and transaction validation.
  - Verify: Invalid or duplicate notifications do not mark an order paid twice or incorrectly.
- [ ] Protect personal data with least-privilege access and appropriate encryption.
  - Verify: Review database permissions and encryption configuration.

## Medium priority
- [ ] Secure authentication: modern password hashing, administrator MFA and rate limits.
  - Verify: Review configuration and confirm administrator sign-in requires MFA.
- [ ] Use input validation and parameterized database queries.
  - Verify: Safe negative test inputs are rejected or handled without changing data.
- [ ] Secure sessions and cookies.
  - Verify: Session cookies use Secure, HttpOnly and an appropriate SameSite policy.
- [ ] Keep logs useful but free of passwords, tokens and unnecessary personal information.
  - Verify: Review sample logs and access permissions.

## Ongoing controls
- [ ] Monitor service health and suspicious activity.
  - Verify: Generate an approved test event and confirm the alert workflow.
- [ ] Maintain backups and test restoration.
  - Verify: Record a successful restore test in a safe environment.
- [ ] Patch application, operating system and dependencies.
  - Verify: Review patch and dependency records.

## Evidence record template
| Check | Date | Environment | Result (Pass/Fail/Not tested) | Evidence | Follow-up |
|---|---|---|---|---|---|
| Example: Admin MFA | YYYY-MM-DD | Staging | Not tested | Add evidence link | Assign owner |
