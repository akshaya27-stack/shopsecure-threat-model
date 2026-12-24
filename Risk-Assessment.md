# Risk Assessment — ShopSecure

## Scoring
Likelihood: Low=1, Medium=2, High=3. Impact: Low=1, Medium=2, High=3.  
Risk score = Likelihood × Impact.  
1–2 Low; 3–4 Medium; 6 High; 9 Critical.

| Threat | Likelihood | Impact | Score | Rating | Priority |
|---|---:|---:|---:|---|---:|
| Customer gains admin access | 3 | 3 | 9 | Critical | 1 |
| Customer data exposed | 2 | 3 | 6 | High | 2 |
| Forged payment status | 2 | 3 | 6 | High | 3 |
| Account impersonation | 2 | 3 | 6 | High | 4 |
| Price/order tampering | 2 | 3 | 6 | High | 5 |
| Service disruption | 2 | 2 | 4 | Medium | 6 |
| Actions cannot be traced | 2 | 2 | 4 | Medium | 7 |
| Sensitive data in logs | 1 | 3 | 3 | Medium | 8 |

These are illustrative estimates for a fictional design, not measured probabilities. Reassess when real architecture and controls are available.
