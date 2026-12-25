# Audits - Prime Numbers Ecosystem

> Last updated: 25 December 2026

***

### <mark style="color:purple;">Overview</mark>

Each review covers specific code at a specific date. It does not cover later changes, and it does not guarantee that a contract has no vulnerabilities.

***

### <mark style="color:purple;">Audit Summary</mark>

| Module / Contract        | Auditor                                                       | Status      | Date (completed / started) | Report / Reference                                                                                 |
| ------------------------ | ------------------------------------------------------------- | ----------- | -------------------------- | -------------------------------------------------------------------------------------------------- |
| **XDC Staking**          | QuillAudits                                                   | ✅ Completed | 06 Apr 2025                | [See report](https://www.quillaudits.com/leaderboard/prime-numbers/prime-numbers-staking-contract) |
| **PRFI Token**           | QuillAudits                                                   | ✅ Completed | 24 Apr 2025                | [See report](https://www.quillaudits.com/leaderboard/prime-numbers/prime-numbers-token-contract)   |
| **PrimeFi – Pre-audit**  | [Gerard Persoon / Code4rena](https://code4rena.com/@gpersoon) | ✅ Completed | Feb 2025                   | [Warden profile](https://github.com/gpersoon/PrimeFi)                                              |
| **PrimeFi – Full audit** | PeckShield                                                    | ✅ Completed | May 2025                   | [See report](https://drive.google.com/file/d/1TLig0aCVzmdpwOvYbE_S3JX-BOYIGwVG/view)               |
| **PrimeFi – Earlier rewards controller** | QuillAudits | ✅ Completed | 07 Jun 2025 | [See report](https://www.quillaudits.com/leaderboard/prime-numbers/prime-numbers-v3) |
| **PrimeFi – Reward system** | QuillAudits | ⏳ Not finished | — | No final report yet |
| **Custody contracts**    | Nethermind Security                                           | ✅ Completed | Mar 2026                   | Report available upon request                                                                      |

***

### <mark style="color:purple;">PrimeFi</mark>

The completed PrimeFi audits above cover v2 code from 2025. The June 2025 QuillAudits report covers `RewardDistributionController`, an earlier rewards contract. The audit of the reward system is not finished.

v2 was later hit by bad debt and exploits, and it has been [withdraw-only](https://docs.primefi.xyz/security/market-status) since 23 December 2026. The [PrimeFi audits page](https://docs.primefi.xyz/reference/audits) explains the scope of each review.
