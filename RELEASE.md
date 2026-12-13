# 🛰️ DOMAIN X-RAY - url-status v1.0.5

**Release Date:** December 1st, 2026

Released on 	2026/11/24

Last updated 	2026/12/08

Satellite 	[url-status.gerivan.me](https://url-status.gerivan.me/) · 🌐 [Mirror on gerivan.me](https://gerivan.me/status.html#NS/gerivan.me)

Telemetry 	[status.json](https://raw.githubusercontent.com/gerivanc/url-status/data/status.json)

Publisher 	[gerivanc](https://github.com/gerivanc/)

Contact 	[ask@gerivan.me](mailto:ask@gerivan.me)

Changelog [CHANGELOG.md](https://github.com/gerivanc/url-status/blob/main/CHANGELOG.md)

Release Notes [RELEASE.md](https://github.com/gerivanc/url-status/blob/main/RELEASE.md)

Reporting Issues	[Report an issue](https://github.com/gerivanc/url-status/issues/new/choose)

---

## 📋 Overview
**🛰️ DOMAIN X-RAY** is a personal satellite for any domain on the Internet. It works in two orbits:

- **On-demand orbit**: type any domain and the browser itself interrogates six ground stations (DNS-over-HTTPS, RDAP, Team Cymru, IP geolocation, Certificate Transparency and Web Crypto), then returns registration, infrastructure, email security, attack surface, a security grade, the Domain DNA and global DNS propagation.
- **Station-keeping orbit**: a GitHub Actions workflow checks the `gerivan.me` fleet every 15 minutes, publishes telemetry to the `data` branch and opens an issue (e-mail alert) when something breaks.

No backend, no API keys, no cookies and no analytics.

---

## ✨ What's New in 1.0.5
- **`salveai.gerivan.me`** joins the monitored fleet.
- **Retired hostnames**: names that are gone from DNS and whose certificates have all expired no longer clutter the attack surface list. Dangling CNAMEs are always shown.
- **Fix for "blank zone" DNS hosts**: providers that answer NOERROR/NODATA for names that do not exist (e.g. Porkbun) no longer make deleted subdomains look alive; a random canary label is probed first.
- Since 1.0.5, `txt-mag.gerivan.me`, `zap.gerivan.me`, `calc.gerivan.me` and `mta-sts.gerivan.me` have also joined the fleet (see `[Unreleased]` in the changelog).

### 🔁 Unchanged
- The security grade formula and weights ([XRAYCALCULATION.md](XRAYCALCULATION.md)).
- The `#TYPE/domain` deep links and the `status.json` format.
- The hash-locked Content-Security-Policy model.

---

# 🚀 Usage

Open **[url-status.gerivan.me](https://url-status.gerivan.me/)**, type a domain and press **X-RAY**, or link straight to a target:

```text
https://url-status.gerivan.me/#A/example.com      ← X-Ray + A-record propagation
https://url-status.gerivan.me/#MX/example.com     ← X-Ray + MX propagation
https://url-status.gerivan.me/#NS/gerivan.me      ← X-Ray + NS propagation
```

Keyboard: <kbd>/</kbd> search · <kbd>R</kbd> re-check · <kbd>E</kbd> export.

### 📱 Install as an app (PWA)
In Chrome or Edge use **Install** in the address bar or menu; on Android **⋮ → Add to Home screen**; on iPhone / iPad **Share → Add to Home Screen**. The installed app updates itself the next time it is opened online.

---

# 💾 Run it locally

```bash
git clone https://github.com/gerivanc/url-status.git
cd url-status

# the satellite
python3 -m http.server 8000 --directory docs
# open http://localhost:8000/

# the 24/7 monitor (Node.js 20, no dependencies)
DATA_DIR=/tmp/xray-data node monitor/check.mjs
```

---

## 🔒 Security
See [SECURITY.md](SECURITY.md) to report a vulnerability privately.

## 🤝 Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md).

---

#### Copyright © 2025-2026 Gerivan Costa dos Santos
