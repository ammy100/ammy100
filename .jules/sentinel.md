## 2025-02-02 - Persistent PII leakage in Profile README
**Vulnerability:** Personal phone numbers were being shared in the public `README.md` file under the "How to reach me" section.
**Learning:** This is a recurring issue in this repository, as evidenced by multiple previous `sentinel-remove-pii-*` branches. Users may not realize the privacy implications of sharing their phone number in a public profile README, or they may be using it as a primary contact method without considering security risks like phishing or harassment.
**Prevention:** Implement automated scanning for phone number patterns (e.g., regex-based) in GitHub Action workflows to prevent commits containing potential PII from being merged or to alert the user immediately.
