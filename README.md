# Threat Model and Secure Configuration
## Online Shopping Web Application — ShopSecure

**Track:** Cyber Security  
**Level:** Beginner-friendly  
**Project type:** Defensive security analysis  
**Status:** Design exercise; no live application was tested.

## 1. Introduction
ShopSecure is a fictional online shopping web application. Customers can register, sign in, browse products, manage a cart, place orders and pay through an external payment gateway. Administrators manage products and orders.

**Objective:** Identify realistic security threats, rank their risks, and propose a prioritized hardening plan with verification steps.

## 2. Scope and assumptions
### In scope
- Customer and administrator access
- Web application and API
- Customer, product and order data
- Database
- External payment gateway integration
- Security logging, backups and configuration

### Assumptions
- The application is accessed through a browser over HTTPS.
- The application server communicates with a database over a protected network connection.
- Payment card processing is delegated to a third-party payment provider. ShopSecure stores payment references/status only, not full card details.
- Customers and administrators have different roles.
- This is a conceptual design review, not a penetration test or audit of a deployed system.

## 3. Assets to protect
| Asset | Why it matters |
|---|---|
| Customer accounts and credentials | Prevent account takeover |
| Personal information and addresses | Protect customer privacy |
| Product catalogue and prices | Preserve integrity of listings |
| Orders and order history | Prevent unauthorized changes |
| Payment references and status | Protect transaction integrity |
| Administrator accounts | Prevent privileged misuse |
| Application availability | Keep shopping service usable |
| Logs and backups | Support investigation and recovery |

## 4. Architecture and data flow
See `Threat-Model-Diagram.png`.

1. Customer or administrator uses a browser to access ShopSecure.
2. Browser sends HTTPS requests to the web application.
3. The application authenticates the user and checks their role.
4. The application reads or updates permitted records in the database.
5. For checkout, the application communicates with the external payment gateway.
6. The gateway returns a payment result/reference; the application updates the order status.
7. Security events are recorded in protected logs and backups are maintained.

### Trust boundaries
- **TB1 — Internet to application:** Browser traffic crosses into the application environment. Validate requests, use HTTPS, authenticate sessions and apply rate limits.
- **TB2 — Application to data store:** The application accesses the database. Restrict network access, use least-privilege database accounts and parameterized queries.
- **TB3 — Application to payment provider:** Data leaves the application boundary for a third party. Use the provider's official API, authenticate requests, validate callbacks and avoid storing card data.

## 5. STRIDE threat analysis
| ID | STRIDE | Threat / abuse case | Affected asset | Recommended mitigation |
|---|---|---|---|---|
| S1 | Spoofing | An attacker attempts to sign in as another customer using stolen or guessed credentials. | Accounts | MFA where appropriate, secure password hashing, rate limiting, secure session handling and account recovery controls. |
| T1 | Tampering | A user changes a product price or order total in a request. | Prices and orders | Recalculate prices server-side; validate ownership and state; never trust client-supplied totals. |
| R1 | Repudiation | A user disputes an order or an administrator action cannot be traced. | Orders and audit records | Record timestamped, access-controlled audit events with actor, action and outcome; protect logs from alteration. |
| I1 | Information disclosure | One customer can view another customer's address or order history. | Personal and order data | Enforce object-level authorization on every request, minimize data returned, encrypt sensitive data and test access rules. |
| D1 | Denial of service | Excessive requests make the shopping service unavailable. | Availability | Rate limiting, request and resource limits, monitoring, resilient hosting and an incident response process. |
| E1 | Elevation of privilege | A customer obtains administrator-only functions due to missing role checks. | Admin functions and data | Server-side role-based access control, least privilege, MFA for admins and authorization tests. |
| I2 | Information disclosure | Secrets or personal data appear in application logs. | Secrets and personal data | Redact sensitive fields, restrict log access, set retention rules and scan configuration for exposed secrets. |
| T2 | Tampering | A forged or replayed payment notification marks an unpaid order as paid. | Payment status | Verify provider signatures, validate transaction IDs and amounts, use idempotency and reconcile payment status with provider records. |

## 6. Risk assessment and prioritization
### Scoring method
Likelihood and impact are each scored from 1 to 3:
- 1 = Low
- 2 = Medium
- 3 = High

**Risk score = Likelihood × Impact**

| Score | Rating |
|---:|---|
| 1–2 | Low |
| 3–4 | Medium |
| 6 | High |
| 9 | Critical |

Scores are qualitative estimates for this fictional design and should be revisited when real usage and controls are known.

| Threat | Likelihood | Impact | Score | Rating | Priority |
|---|---:|---:|---:|---|---:|
| E1 — Customer gains admin access | 3 | 3 | 9 | Critical | 1 |
| I1 — Customer data exposed | 2 | 3 | 6 | High | 2 |
| T2 — Forged payment status | 2 | 3 | 6 | High | 3 |
| S1 — Account impersonation | 2 | 3 | 6 | High | 4 |
| T1 — Price/order tampering | 2 | 3 | 6 | High | 5 |
| D1 — Service disruption | 2 | 2 | 4 | Medium | 6 |
| R1 — Actions cannot be traced | 2 | 2 | 4 | Medium | 7 |
| I2 — Sensitive data in logs | 1 | 3 | 3 | Medium | 8 |

### Prioritization rationale
1. **Critical:** Fix authorization gaps first because they can expose administrative capabilities and large amounts of data.
2. **High:** Protect customer data, payment status, account access and order integrity.
3. **Medium:** Improve availability, auditability and log hygiene. These remain important and should be scheduled, not ignored.

## 7. Prioritized hardening plan
| Priority | Action | Owner (suggested) | Completion evidence |
|---|---|---|---|
| P1 | Enforce server-side role and object-level authorization on every protected endpoint. | Application developer | Authorization test results for customer/admin and cross-customer access. |
| P1 | Recalculate prices and totals on the server; verify payment callbacks with the provider's signature and transaction details. | Application developer | Tests show client totals are ignored and invalid callbacks are rejected. |
| P1 | Protect customer data with least-privilege access and encryption in transit and at rest where appropriate. | Developer / administrator | Configuration review and access-control test results. |
| P2 | Use secure password hashing, MFA for administrators, rate limits and secure session cookie settings. | Identity / application owner | Authentication configuration review and test evidence. |
| P2 | Validate inputs and use parameterized database queries. | Application developer | Code review and safe negative test cases in a test environment. |
| P2 | Redact secrets and personal data from logs; restrict log access and retention. | Operations | Sample log review and access review. |
| P3 | Monitor service health and suspicious request patterns; prepare an incident response process. | Operations | Alert test and documented response procedure. |
| P3 | Maintain encrypted backups and periodically test restoration. | Operations | Dated restore-test record. |
| P3 | Patch the operating system, application framework and dependencies on a defined schedule. | Operations / developer | Dependency and patch records. |

## 8. Verification checklist
Use only an authorized test or staging environment. Do not test against a real shopping website without written permission.

- [ ] HTTPS is enforced and insecure HTTP requests are redirected.
- [ ] Administrator accounts use MFA.
- [ ] Passwords are stored using a modern password-hashing function, not plaintext.
- [ ] Customer A cannot view or modify Customer B's account, cart or orders.
- [ ] A customer cannot access administrator-only pages or API operations.
- [ ] Product prices and order totals are recalculated on the server.
- [ ] Payment callbacks are authenticated and duplicate notifications are handled safely.
- [ ] Invalid input is rejected safely; database access uses parameterized queries.
- [ ] Session cookies use Secure, HttpOnly and appropriate SameSite settings.
- [ ] Logs capture security-relevant events without storing passwords, tokens or unnecessary personal data.
- [ ] Backup restoration has been tested and documented.
- [ ] Dependencies and server software have a patching process.

For each check, record **date, tester, environment, result (Pass/Fail/Not tested), evidence link and follow-up issue**. Do not mark an item Pass without evidence.

## 9. Conclusion
This threat model identifies realistic risks for a small online shopping application and proposes controls in priority order. The most important protections are correct authorization, safe payment-state handling, customer-data protection and secure authentication. Verification evidence is required before claiming that a control is implemented.

## 10. Limitations
This is a beginner-friendly conceptual threat model for a fictional application. It does not establish that a real system is secure, and it is not a substitute for code review, configuration review, privacy assessment or an authorized security test.

## 11. Project files
- `README.md` — project overview and complete report
- `Threat-Model-Diagram.png` — architecture and trust boundaries
- `STRIDE-Analysis.md` — threat analysis table
- `Risk-Assessment.md` — scoring and priorities
- `Hardening-Checklist.md` — actions and verification checklist
