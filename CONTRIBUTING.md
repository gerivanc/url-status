# Contributing to 🛰️DOMAIN X-RAY - url-status

Thank you for your interest in contributing to **DOMAIN X-RAY**! This guide outlines the process for contributing to the project. Whether you're fixing bugs, adding a new check to the satellite, improving the 24/7 monitor or the documentation, your contributions are welcome!

---

## 📌 Getting Started

1. **Read the Documentation**:
   - Review the [README.md](https://github.com/gerivanc/url-status/blob/main/README.md) for an overview of the two orbits (on-demand X-Ray and 24/7 monitor).
   - Check [XRAYCALCULATION.md](https://github.com/gerivanc/url-status/blob/main/XRAYCALCULATION.md) for how the security grade, the Domain DNA and the monitor status are calculated.
   - See [RELEASE.md](https://github.com/gerivanc/url-status/blob/main/RELEASE.md) and [CHANGELOG.md](https://github.com/gerivanc/url-status/blob/main/CHANGELOG.md) for version details.

2. **Set Up Your Environment**:
   - Clone the repository:
     ```bash
     git clone https://github.com/gerivanc/url-status.git
     cd url-status
     ```
   - The satellite needs nothing but a modern browser and a local static server (Web Crypto and the service worker require `localhost` or HTTPS):
     ```bash
     python3 -m http.server 8000 --directory docs
     # open http://localhost:8000/#NS/example.com
     ```
   - The monitor needs **Node.js 20** and no packages:
     ```bash
     node --version            # v20.x or later
     DATA_DIR=/tmp/xray-data node monitor/check.mjs
     ```
     Without `GITHUB_TOKEN` the run still checks DNS, HTTPS and TLS and writes `status.json` to `DATA_DIR`; it only skips the incident issues.

3. **Check Coding Standards**:
   - **No backend, no build step, no dependencies.** The satellite stays a single static `docs/index.html`; the monitor stays a single zero-dependency `monitor/check.mjs`.
   - **Never add a third-party script.** Data sources are called with `fetch()` only; anything they return is untrusted and must be rendered as text (use the `el()` helper with `text:`), never through `innerHTML`.
   - Third parties may only receive the **domain being scanned** or **server IPs**. Do not send the visitor's data anywhere.
   - Every module must **degrade gracefully**: if a station is down or rate-limited, its card says so and the rest of the scan continues.
   - Cite the RFC or standard behind every new check and give a copy-paste fix for every finding.
   - Write all code comments and documentation in English.

4. **Satellite Guidelines** (`docs/`):
   - `docs/index.html` runs under a **hash-locked Content-Security-Policy**. Any change to an inline `<script>` requires recomputing its SHA-256 and updating `script-src` in the CSP `<meta>` tag, or the browser will refuse to run it. Use the snippet in the README section *Editing the satellite*. The hash covers the exact bytes, so keep LF line endings.
   - Edits to HTML or CSS alone do not change the hash.
   - `docs/mission-profile.html` mirrors `.github/assets/mission-profile.mmd`. Change both together. It has its own CSP hash.
   - When you change a file cached by the PWA, bump the `Version:` header and `CACHE_VERSION` (e.g. `url-status-v1.1.0`) in `docs/sw.js` so installed apps pick up the new version.

5. **Monitor Guidelines** (`monitor/`, `.github/workflows/`):
   - Hosts and thresholds live in [`monitor/config.json`](monitor/config.json). To add a subdomain to the fleet, add it there **and** to the fleet table in the README and the fleet list in `docs/index.html`.
   - Keep the workflow permissions minimal (`contents: write`, `issues: write`) and keep the schedule off the top of the hour.
   - Never edit the `data` branch by hand: it is overwritten on every run.

---

## 🤝 How to Contribute

1. **Fork the Repository**:
   - Fork the project on GitHub: [url-status](https://github.com/gerivanc/url-status/).
   - Clone your fork:
     ```bash
     git clone https://github.com/<your-username>/url-status.git
     ```

2. **Create a Branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make Changes** in `docs/` (satellite and PWA), `monitor/` (24/7 checker), `.github/` or the documentation files.

4. **Test Your Changes**:
   - Scan a few very different domains, for example a large provider, a domain with DNSSEC, one without mail (Null MX), a ccTLD without RDAP and a name that does not exist.
   - Check the browser console: **no errors and no CSP violations**.
   - Try the deep links (`#A/…`, `#MX/…`, `#NS/…`), the keyboard shortcuts (<kbd>/</kbd>, <kbd>R</kbd>, <kbd>E</kbd>), a phone-sized window and the installed app (PWA).
   - For monitor changes, run `node monitor/check.mjs` locally and inspect the generated `status.json`; then use **Actions → DNS monitor → Run workflow** on your fork.

5. **Commit and Push**:
   - Write clear commit messages, preferably in the [Conventional Commits](https://www.conventionalcommits.org/) style used in the history (`feat(monitor): …`, `fix: …`, `docs: …`):
     ```bash
     git commit -m "feat: describe your change"
     git push origin feature/your-feature-name
     ```

6. **Open a Pull Request**:
   - Go to [url-status](https://github.com/gerivanc/url-status/) and create a pull request from your branch.
   - Reference any related issues (e.g., "Fixes #123") and add an entry under `[Unreleased]` in [CHANGELOG.md](CHANGELOG.md).

---

## 🐛 Reporting Bugs

- Use the [Bug Report template](https://github.com/gerivanc/url-status/blob/main/.github/ISSUE_TEMPLATE/bug_report.md).
- Include the `#TYPE/domain` link, the browser and version, and the *Live recon log* output or a screenshot.
- Incident issues opened automatically by the monitor are not bug reports; they close themselves when the fleet recovers.

---

## 💡 Suggesting Features

- Use the [Issue Report template](https://github.com/gerivanc/url-status/blob/main/.github/ISSUE_TEMPLATE/issue_template.md) for new checks, data sources or improvements, with the standard (RFC) behind the idea when there is one.

---

## 🔒 Security Vulnerabilities

- For security issues, follow the instructions in [SECURITY.md](https://github.com/gerivanc/url-status/blob/main/SECURITY.md) to report privately.
- Do not disclose security vulnerabilities publicly until they are resolved.

---

## 📬 Contact

For questions or support, reach out to the maintainer at [ask@gerivan.me](mailto:ask@gerivan.me).

Thank you for helping improve **DOMAIN X-RAY**! 🛰️🔐

---

#### Copyright © 2025-2026 Gerivan Costa dos Santos
