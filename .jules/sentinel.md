## 2025-02-01 - PII Leakage in README
**Vulnerability:** Personal phone number exposed in the profile README.
**Learning:** This repository repeatedly suffers from PII (phone number) leakage in the README.md file.
**Prevention:** Implement a secret/PII scanner in the CI/CD pipeline or use pre-commit hooks to detect and block commits containing phone numbers.
