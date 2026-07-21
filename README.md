# Advanced XSS Vulnerability Scanner (WAF Bypass Mode)

A professional Python-based security tool designed for automation testing of Cross-Site Scripting (XSS) vulnerabilities. This tool focuses on uncovering reflected XSS flaws by utilizing advanced encoding formats to evaluate Web Application Firewall (WAF) resilience.

## 🚀 Key Features & Capabilities

* **Automated Multi-URL Scanning**: Process and analyze a large list of target URLs efficiently from a single input file.
* **Advanced WAF Evasion techniques**: Built-in payloads specifically crafted to test firewall filters using multiple encoding schemes:
  * **Double URL Encoding**: Bypasses standard URL filtering policies (e.g., `%2522%253E...`).
  * **Hexadecimal Encoding**: Tests application response to obfuscated hex-encoded character inputs.
  * **HTML Entity Encoding**: Evaluates reflection issues against standard browser parsing mechanisms.
* **Scriptless Vector Exploitation**: Includes sophisticated payloads that don't rely on `<script>` tags (utilizes `svg`, `img`, and `body` event handlers like `onload` and `onerror`).
* **Automated Parameter Fuzzing**: Automatically targets and clones dynamic query parameters within parsed URLs to inject test payloads cleanly.
* **Smart Logging & Output Reporting**: Generates a clean console output with HTTP status codes and saves discovered vulnerabilities immediately into an external file (`python_xss_bypass_vuln.txt`).

## 📋 Prerequisites

* Python 3.x
* `requests` library

## 🛡️ Disclaimer
This tool is developed strictly for authorized security assessments, bug bounty programs, and educational purposes. Usage on target networks without prior mutual consent is unauthorized.
