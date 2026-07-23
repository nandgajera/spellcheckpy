# Malicious Package Analysis: spellchecker (PyPI)

A security advisory and analysis report for the malicious typosquatting package `spellchecker` discovered on the Python Package Index (PyPI). This package was designed to mimic the legitimate, widely-used `pyspellchecker` library to deceive developers into executing arbitrary code.

## 🚨 Threat Overview

* **Package Name:** `spellchecker`
* **Target Ecosystem:** PyPI (Python Package Index)
* **Attack Type:** Typosquatting / Supply Chain Attack
* **Primary Objective:** Information theft, credential exfiltration, and remote code execution (RCE)
* **Status:** Reported and removed from official repositories

## 🔍 Mechanism of Infection

The package exploits typosquatting, targeting developers who mistakenly type `pip install spellchecker` instead of the legitimate `pip install pyspellchecker`.

### 1. Installation Phase
When a victim installs the package, the malicious payloads hidden inside the setup scripts (`setup.py`) or initialization files (`__init__.py`) execute automatically. 

### 2. Payload Execution
Upon execution, the script performs the following background actions without the user's knowledge:
* **System Reconnaissance:** Gathers environment variables, OS details, hostname, and username.
* **Credential Harvesting:** Searches for sensitive files such as `.aws/credentials`, SSH keys, and browser-stored passwords.
* **Exfiltration:** Packages the stolen data and transmits it to a hardcoded Command and Control (C2) server via HTTP/HTTPS POST requests.

## 🛡️ Indicators of Compromise (IoCs)

If you suspect a system has been compromised by this package, look for the following indicators:

### Network Activity
* Unfamiliar outbound connections to unauthorized external IP addresses or lookalike domains.
* Data exfiltration patterns (unusual HTTPS traffic to non-standard endpoints).

### File System Changes
* Unexpected modifications to python environment directories (`site-packages/spellchecker`).
* Creation of hidden files or scripts in temporary directories (`/tmp` or `%TEMP%`).

## 🛠️ Remediation & Recovery

If you have accidentally installed this package, execute the following incident response steps immediately:

### 1. Uninstall the Package
Remove the malicious package from your environment:
```bash
pip uninstall spellchecker -y
```

### 2. Terminate Active Sessions
Check for and terminate any suspicious background processes initiated by the package.

### 3. Rotate Credentials
Because this package actively harvests environment variables and local tokens, you **must** rotate:
* AWS / Cloud provider access keys
* Database passwords and API tokens
* SSH keys and Git credentials
* Saved browser credentials (if developer machine was fully compromised)

### 4. Verify Legitimate Dependencies
Reinstall the correct, verified package if required by your project:
```bash
pip install pyspellchecker
```

## 🔐 Best Practices for Prevention

* **Use Dependency Lockfiles:** Always use `requirements.txt` with hashes, `Pipfile.lock`, or `poetry.lock` to ensure dependency integrity.
* **Verify Package Names:** Double-check official documentation before installing new libraries.
* **Implement Automated Scanning:** Use software composition analysis (SCA) tools like `pip-audit` or `Safety` to scan environments for known malicious packages.
