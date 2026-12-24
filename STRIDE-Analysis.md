# STRIDE Analysis — ShopSecure

| Category | Meaning | ShopSecure example | Mitigation |
|---|---|---|---|
| Spoofing | Pretending to be another identity | Sign in as another customer | Secure password hashing, MFA, rate limits, secure sessions |
| Tampering | Unauthorized modification | Change product price or order total | Server-side calculation, validation, authorization |
| Repudiation | Denying an action | Dispute an admin order change | Protected, timestamped audit logs |
| Information Disclosure | Exposing protected information | View another customer's address | Object-level authorization, encryption, data minimization |
| Denial of Service | Preventing legitimate use | Excessive requests disrupt checkout | Rate limits, resource limits, monitoring |
| Elevation of Privilege | Gaining permissions improperly | Customer accesses admin functions | Server-side RBAC, least privilege, authorization tests |

Additional cases:
- Sensitive data or secrets accidentally written to logs.
- Forged or repeated payment notifications changing order status.

See `README.md` for full details, assets, data flows and mitigations.
