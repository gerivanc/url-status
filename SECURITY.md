# Security Policy for 🛰️DOMAIN X-RAY - url-status

We take security seriously in the **DOMAIN X-RAY (url-status)** project. This document outlines how to report security vulnerabilities, which versions are supported and how the satellite and the 24/7 monitor are hardened.

---

## 🔒 Reporting a Vulnerability

If you discover a security vulnerability in **DOMAIN X-RAY**, please report it privately to ensure responsible disclosure. Do not create a public issue for security-related matters.

- **How to Report**:
  - Email the maintainer at [ask@gerivan.me](mailto:ask@gerivan.me) with a detailed description of the vulnerability, or open a [private security advisory](https://github.com/gerivanc/url-status/security/advisories/new) on GitHub.
  - Include steps to reproduce (the domain or `#TYPE/domain` link used, browser and version), potential impact, and any suggested fixes.
  - Use the subject line: `[Security Vulnerability] DOMAIN X-RAY url-status`.

- **What to Expect**:
  - We will acknowledge receipt of your report within 48 hours.
  - We will investigate and provide updates on the resolution process.
  - If the vulnerability is confirmed, we will work on a fix and publish it as soon as possible. The live site is served from the `main` branch, so a fix reaches every visitor on the next GitHub Pages deployment.
  - We will credit you (if desired) in the changelog, unless you prefer to remain anonymous.

### In scope
- `docs/index.html` (the satellite at [url-status.gerivan.me](https://url-status.gerivan.me/)) and `docs/mission-profile.html`, their Content-Security-Policy, the service worker (`docs/sw.js`) and the web app manifest.
- Cross-site scripting or HTML injection through a scanned domain, a DNS/RDAP/CT answer or the `#TYPE/domain` link.
- The 24/7 monitor: `.github/workflows/dns-monitor.yml`, `monitor/check.mjs`, `monitor/config.json` and the telemetry published to the `data` branch.

### Out of scope
- Findings about **third-party domains** you scanned with the satellite. Report those to the domain owner (the Registration card shows the registrar abuse contact).
- Outages or rate limits of the public data sources (DNS-over-HTTPS resolvers, rdap.org, Team Cymru, ipwho.is, Cert Spotter, crt.sh).
- DNS-over-HTTPS being blocked by a local filter, firewall or browser extension (see *Troubleshooting* in the [README](README.md)).

---

## 🛡️ Supported Versions

The satellite is a single static page; the live site always serves the latest version, and the installed app (PWA) updates itself the next time it is opened online.

| Version | Supported          | Notes                                         |
|---------|--------------------|-----------------------------------------------|
| 1.1.x (latest, `main`) | :white_check_mark: | Live at [url-status.gerivan.me](https://url-status.gerivan.me/) |
| 1.0.x and older        | :x:                | Reload the page or reopen the PWA online to update |

The version is shown in the header of [`docs/sw.js`](docs/sw.js) and recorded in the [CHANGELOG](CHANGELOG.md).

---

## 🌐 Satellite Hardening

- **Hash-locked Content-Security-Policy**: `default-src 'none'`, and a `script-src` that only allows the SHA-256 hashes of the inline scripts. Any injected or altered script is refused by the browser. `base-uri 'none'` and `form-action 'none'` block base-tag and form hijacking.
- **No backend, no cookies, no analytics, no accounts.** Nothing you type is sent to a server owned by this project.
- **Minimal disclosure**: third parties only receive the domain being scanned or the **server** IPs being located, never the visitor's IP data beyond what any HTTPS request carries.
- **Untrusted data is rendered as text**: DNS, RDAP and Certificate Transparency answers are inserted as text nodes, not as HTML; the few `innerHTML` assignments carry only the page's own static markup or escaped hostnames.
- **Local memory only**: DNA baselines and scan history live in the browser's `localStorage` and never leave it.
- **Service worker** caches only same-origin page files; scan results (all cross-origin) are never served from cache.

## 📡 Monitor Hardening

- The workflow runs with the minimum permissions it needs (`contents: write` for the `data` branch, `issues: write` for incident alerts) and the short-lived `GITHUB_TOKEN`. No other secrets are used.
- `monitor/check.mjs` has **zero dependencies** (Node.js 20 standard library only), so there is no third-party package supply chain to compromise.
- The `data` branch is overwritten with a single commit on every run; do not store anything there by hand.

---

## 📊 Security Best Practices for Domain Owners

DOMAIN X-RAY grades a domain on the same controls it recommends:
- Enable **DNSSEC** and publish the DS record at the registrar.
- Publish **CAA** records limited to the certificate authorities you actually use.
- Enforce **SPF** (`-all`), **DMARC** (`p=quarantine` or `p=reject` with `rua=` reports) and **DKIM** with 2048-bit keys; add **MTA-STS** and **TLS-RPT**.
- Keep a **registrar transfer lock** and **auto-renew** on, and protect the registrar account with a phishing-resistant second factor (FIDO2 security key).
- Remove **dangling CNAMEs** as soon as the target resource is deleted, to prevent subdomain takeover.

See [XRAYCALCULATION.md](XRAYCALCULATION.md) for how each control is weighted.

---

## 📬 Contact

For questions or further assistance, reach out to [ask@gerivan.me](mailto:ask@gerivan.me).

Thank you for helping keep **DOMAIN X-RAY** secure! 🛰️🔐

---

#### Copyright © 2025-2026 Gerivan Costa dos Santos
