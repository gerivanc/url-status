---
name: Bug Report
about: Report a bug or unexpected behavior in the DOMAIN X-RAY satellite or the 24/7 monitor.
title: "[Bug] "
labels: bug
---

# 🛰️ DOMAIN X-RAY - Bug Report

Thank you for reporting a bug in **DOMAIN X-RAY**! Please provide detailed information to help us diagnose and fix the issue. See [CONTRIBUTING.md](https://github.com/gerivanc/url-status/blob/main/CONTRIBUTING.md) for guidelines.

> Scanning a domain and finding a weakness **in that domain** is not a bug here: report it to the domain owner. For vulnerabilities in DOMAIN X-RAY itself, use [SECURITY.md](https://github.com/gerivanc/url-status/blob/main/SECURITY.md).

---

## 📌 Bug Description
Describe the bug clearly. For example:
- "Scanning `example.com` shows DKIM as *Not found*, but the domain publishes `selector1._domainkey`."
- "The fleet radar shows `stale data` although the DNS monitor ran 5 minutes ago."

**Description**:
[Enter description here]

---

## 🔄 Steps to Reproduce
1. Open: `https://url-status.gerivan.me/#A/example.com`
2. Wait for the scan to finish.
3. Open the card: `[Registration / Infrastructure / Email / Attack surface / Grade / DNA / Propagation]`
4. Observe: `[What you see]`

**Steps**:
1. [Step 1]
2. [Step 2]
3. [Step 3]

---

## ✅ Expected Behavior
Describe what should happen, and how you checked it (e.g. `dig TXT _dmarc.example.com`, another DNS tool, the registrar panel).

**Expected Behavior**:
[Enter expected behavior here]

---

## 🖥️ Environment Details
- **Link scanned**: [e.g., https://url-status.gerivan.me/#MX/example.com]
- **Browser**: [e.g., Chrome 131, Firefox 133, Safari 18]
- **Operating System**: [e.g., Windows 11, Android 15, macOS Sequoia]
- **Opened as**: [browser tab / installed app (PWA)]
- **Satellite version**: [e.g., 1.0.5 — see the header of docs/sw.js]
- **Network filters**: [e.g., NextDNS, AdGuard, Pi-hole, corporate firewall, none]
- **Monitor run** (for monitor bugs): [link to the Actions run]

---

## 📸 Screenshots or Logs
Paste the *Live recon log*, the browser console output (especially any CSP violation) or a screenshot:
```text
[Insert output here]
```

---

## 🔒 Security Note
For security vulnerabilities, report privately via [SECURITY.md](https://github.com/gerivanc/url-status/blob/main/SECURITY.md).

---

**Upvote or comment** to prioritize this bug. Thank you! 🛰️🔐

---

#### Copyright © 2025-2026 Gerivan Costa dos Santos
