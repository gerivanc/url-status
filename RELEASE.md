# 🛰️ DOMAIN X-RAY - url-status v1.1.0

**Release Date:** December 31st, 2026

Released on 	2026/11/24

Last updated 	2026/12/31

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

## ✨ What's New in 1.1.0
- **🚀 [Mission profile](https://url-status.gerivan.me/mission-profile.html)**: a new interactive page that shows how an X-Ray works. Launch a domain, follow it through the five phases, or select any station or message to see its question, a sample answer and what leaves your browser. It is a simulation: its script cannot connect to any server.
- **Header tabs**: switch between **X-Ray** and **Mission profile** from the top of the site.
- **📬 Mail servers**: the Technology fingerprint card lists every MX host with its priority, provider, IPv4/IPv6 addresses, prefix and autonomous system. The JSON report gains the matching `mailServers` field.
- **Fleet**: `txt-mag.gerivan.me`, `zap.gerivan.me`, `calc.gerivan.me` and `mta-sts.gerivan.me` join the 24/7 monitor.
- **SendGrid** is recognised as an inbound mail provider.
- **More precise networks**: IP → AS lookups show the most specific prefix announced for an address.
- **Offline fix**: the installed app keeps a separate copy of each page, so opening one page no longer replaces the offline X-Ray.
- **README diagram fix**: the Mission profile diagram displays again on GitHub.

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
