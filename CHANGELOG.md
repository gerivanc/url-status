# Changelog

[![Keep a Changelog](https://img.shields.io/badge/Keep%20a%20Changelog-1.0.0-orange)](https://keepachangelog.com/en/1.0.0/)
[![Semantic Versioning](https://img.shields.io/badge/Semantic%20Versioning-2.0.0-blue)](https://semver.org/spec/v2.0.0.html)

All notable changes to the 🛰️ **DOMAIN X-RAY - url-status** project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html) (MAJOR.MINOR.PATCH): major versions for breaking changes (for example to the `status.json` format or the `#TYPE/domain` links), minor versions for new features and patch versions for fixes and small improvements. The version is the one in the header of [`docs/sw.js`](docs/sw.js), which also names the PWA cache (`url-status-vX.Y.Z`).

Entries for 1.0.0 to 1.0.5 were reconstructed from the commit history.

---

## [Unreleased]

### Added
- **Country of origin** in the Security grade card, under the domain name: flag, country and where it comes from. The registrant country (RDAP) comes first, then the country of a national domain ending such as `.br`, then the country of the server. The JSON report gains the matching `countryOfOrigin` field. The grade does not change.

### Changed
- When the registry discloses no registrant country and the domain ending is not a national one (for example `.com`), the scan also asks the registrar's RDAP server, which is linked from the registry's answer.

## [1.1.0] - 2026-12-31

### Added
- **Mission profile page** ([`docs/mission-profile.html`](docs/mission-profile.html)): the README diagram as an interactive simulation, with a tab in the site header. Launch a domain, step through the five phases, or select any station or message to see its question, a sample answer and what leaves the browser. It sends nothing (`connect-src 'none'`).
- **Mail servers** in the Technology fingerprint card: each MX host with its priority (first choice or fallback), provider, IPv4/IPv6 addresses, prefix and autonomous system. The JSON report gains the matching `mailServers` field. The grade does not change.
- SendGrid is now recognised as an inbound mail provider.
- `calc.gerivan.me` ([CalcDirect](https://github.com/gerivanc/CalcDirect)) joins the monitored fleet (`monitor/config.json`, the README fleet table and the fleet radar, in pink `#ff5c8a`), straight into the 24/7 workflow because its CNAME to `gerivanc.github.io` is already published.
- `zap.gerivan.me` ([ZapDirect](https://github.com/gerivanc/ZapDirect)) joins the monitored fleet (`monitor/config.json`, the README fleet table and the fleet radar), straight into the 24/7 workflow because its CNAME to `gerivanc.github.io` is already published.
- `txt-mag.gerivan.me` joins the monitored fleet (`monitor/config.json`, the README fleet table and the satellite's fleet radar).
- `mta-sts.gerivan.me` joins the monitored fleet (`monitor/config.json`, the README fleet table and the fleet radar).
- Repository community files: `SECURITY.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `RELEASE.md`, `XRAYCALCULATION.md` and GitHub issue templates (`.github/ISSUE_TEMPLATE/`).

### Changed
- IP → AS lookups now show the most specific announced prefix when an address is covered by more than one.
- Content-Security-Policy script hashes and the fleet screen text updated for the larger fleet; the radar header now reads **10 sites** (it still said 7 after the last additions).

### Fixed
- The service worker now caches each page under its own address. It used to store any page opened as the offline X-Ray, which a second page would have overwritten.
- The **Mission profile** diagram in the README is now a pre-rendered SVG (dark and light), so it no longer fails with GitHub's "svg element not in render tree" error. Its Mermaid source is in `.github/assets/mission-profile.mmd`.

---

## [1.0.5] - 2026-12-01

### Added
- `salveai.gerivan.me` joins the monitored fleet (`monitor/config.json`, README and fleet radar).

### Changed
- Attack surface: hostnames that are gone from DNS **and** whose certificates have all expired are treated as *retired* and hidden from the exposed-hostnames list. Dangling CNAMEs are never hidden.

### Fixed
- Subdomain probe on DNS hosts that answer NOERROR/NODATA for names that do not exist (e.g. Porkbun): a random canary label is checked first, so empty answers are read as "gone from DNS" instead of "exists, no A record".

## [1.0.4] - 2026-11-28

### Changed
- Improved desktop layout and custom scrollbar styles.

## [1.0.3] - 2026-11-27

### Added
- MTA-STS "postage stamp" in the footer.

## [1.0.2] - 2026-11-26

### Added
- **Fleet radar** with live monitoring of the `gerivan.me` fleet.
- Progressive Web App: service worker (`docs/sw.js`), web app manifest and a full favicon / app icon set.

### Changed
- New header and footer layout; "CURRENT ZULU TIME" clock label.
- Refined Content-Security-Policy and date display.

## [1.0.0] - 2026-11-24

### Added
- **DOMAIN X-RAY**: the status page was renamed and expanded into an on-demand scanner for any domain: registration (RDAP), infrastructure (IP → ASN, geolocation), email security (SPF, DMARC, DKIM, MTA-STS, TLS-RPT, BIMI, Null MX), technology fingerprint, Certificate Transparency attack surface with subdomain-takeover detection, security grade, Domain DNA and global propagation from 26 vantage points.
- **24/7 DNS monitor** (`.github/workflows/dns-monitor.yml`, `monitor/check.mjs`, `monitor/config.json`): DNS, HTTPS and TLS checks every 15 minutes, telemetry on the `data` branch, uptime history and incident issues as e-mail alerts, with push retries.
- Custom domain `url-status.gerivan.me` served from `docs/` on GitHub Pages (`.nojekyll`).

### Changed
- Project moved from `gerivan-status` to `url-status`.

### Removed
- The unused Jekyll and npm-publish workflows.

---

#### Copyright © 2025-2026 Gerivan Costa dos Santos
