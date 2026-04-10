# Rule → Incident Mapping

| Rule ID | Incident Reference | Attack Stage | Severity |
|---------|-------------------|-------------|----------|
| 100001 | Bybit (2025), Mixin (2023) | Credential Access | 12 |
| 100002 | Bybit (2025) | Credential Access + Persistence | 14 |
| 100010 | Bybit (2025) | Impact — JS Tampering | 15 |
| 100011 | Bybit (2025) | Impact — JS Tampering | 15 |
| 100020 | Upbit (2019), KuCoin (2020) | Financial Theft | 13 |
| 100021 | Upbit (2019), KuCoin (2020) | Financial Theft | 15 |
| 100030 | Generic Lazarus TTP | Reconnaissance | 10 |
| 100031 | Generic Lazarus TTP | Persistence | 12 |
| 100040 | Ronin (2022), WazirX (2024) | Financial Theft | 14 |
| 100050 | Bybit (2025), Mixin (2023), Ronin (2022) | Initial Access | 10 |
| 100051 | Bybit (2025), Mixin (2023) | Execution | 13 |

## Severity Guide (Wazuh)
- 12–15: High — alert on-call immediately
- 8–11: Medium — review within 1 hour
- 4–7: Low — review daily
