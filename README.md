# wazuh-cex-rules

Custom Wazuh detection rules cho môi trường crypto exchange (CEX) — thiết kế từ phân tích các vụ hack lớn trong ngành.

Companion project của [security-template](https://github.com/fee-191/security-template) (Semgrep rules cho code) và [cex-incident-research](https://github.com/fee-191/cex-incident-research) (phân tích incidents).

---

## Tổng quan

| | |
|---|---|
| Rules | 11 detection rules |
| MITRE ATT&CK | 10 techniques |
| Incidents covered | Bybit · Mixin · Ronin · Upbit · KuCoin · WazirX |
| Severity range | 10–15 (High) |

---

## Incidents được phân tích

| Vụ | Năm | Thiệt hại | Pattern phát hiện |
|----|-----|-----------|------------------|
| Bybit | 2025 | $1.5B | Off-hours cloud login + S3 JS write |
| Mixin | 2023 | $200M | Stolen GCP credentials + unsafe Python exec |
| Ronin | 2022 | $625M | Unusual validator signing frequency |
| WazirX | 2024 | $235M | Multisig custody manipulation |
| Upbit | 2019 | $50M | Large withdrawal velocity |
| KuCoin | 2020 | $281M | Hot wallet drain pattern |

---

## Cài đặt

```bash
# Copy rule file vào Wazuh Manager
cp rules/cex-threat-detection.xml /var/ossec/etc/rules/

# Validate
/var/ossec/bin/ossec-analysisd -t

# Restart Wazuh Manager
systemctl restart wazuh-manager
```

---

## Rule Categories

### 1. Credential & Session Theft (100001–100002)
Detect stolen cloud credentials và off-hours logins — pattern của Bybit 2025 (AWS session token) và Mixin 2023 (GCP credentials).

### 2. Supply Chain — S3 Tampering (100010–100011)
Alert khi JavaScript file bị ghi vào production S3 bucket — detect Bybit attack pattern ngay khi JS injection xảy ra.

### 3. Hot Wallet Drain (100020–100021)
Velocity check cho large withdrawals — pattern của Upbit 2019 và KuCoin 2020.

### 4. IAM Enumeration & Abuse (100030–100031)
Detect attacker reconnaissance và privilege escalation sau khi có initial access.

### 5. Validator / Multisig Anomaly (100040)
Bất thường trong signing frequency — detect Ronin 2022 và WazirX 2024 pattern.

### 6. Phishing / Malicious Execution (100050–100051)
Detect job scam content trên privileged workstation và unsafe Python execution từ download paths — Lazarus Group TTP.

---

## Tài liệu liên quan

- [Phân tích chi tiết từng vụ hack →](https://github.com/fee-191/cex-incident-research)
- [Semgrep rules cho code security →](https://github.com/fee-191/security-template)
- [Wazuh rule syntax documentation →](https://documentation.wazuh.com/current/user-manual/ruleset/ruleset-xml-syntax/rules.html)
