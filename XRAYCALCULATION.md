# 🛰️ DOMAIN X-RAY · How the Satellite Calculates

This document explains how **DOMAIN X-RAY** turns raw public data into a **security grade**, a **Domain DNA** fingerprint, a **propagation status** and, in the 24/7 monitor, the **fleet status and uptime**. Everything below is computed in the visitor's browser (`docs/index.html`) or in the GitHub Actions runner (`monitor/check.mjs`); no backend is involved.

---

## 🛡️ Security Grade (A+ to F)

Each scan produces a list of checks. Every check has a **weight** `w` (how much it matters) and a **value** `v` between 0 and 1 (how well the domain does). The score is the weighted average:

```text
score = round( Σ(w × v) / Σ(w) × 100 )
```

Only checks that apply to the domain are counted: a domain without mail is not penalised for missing DKIM, and a name without a website is not graded on HTTPS.

| Score | Grade | Verdict |
|---|---|---|
| ≥ 95 | **A+** | Fortress-grade configuration |
| ≥ 88 | **A** | Excellent security hygiene |
| ≥ 78 | **B** | Solid, with room to harden |
| ≥ 65 | **C** | Several gaps worth fixing |
| ≥ 50 | **D** | Weak: attackers will notice |
| < 50 | **F** | Critical issues: act now |

The country of origin shown in the same card is information only and does not affect the score.

A name that does not resolve (NXDOMAIN) gets no grade. When the network blocks DNS-over-HTTPS the grade shows ⛔ instead of a misleading score.

### Checks and weights

| Category | Check | Weight | Value |
|---|---|---|---|
| DNS | Nameserver redundancy | 1.5 | 1 with ≥ 2 NS, else 0 ([RFC 2182](https://www.rfc-editor.org/rfc/rfc2182) §5) |
| DNS | Nameserver diversity | 0.6 | 1 with ≥ 2 autonomous systems · 0.9 large anycast provider · 0.4 single network |
| DNS | DNSSEC | 2 | 1 validated · 0.2 unsigned · 0 DS present but broken |
| DNS | CAA | 1 | 1 with rules (own or inherited from the zone) · 0 none |
| Web | IPv6 | 0.5 | 1 dual-stack · 0.4 IPv4 only |
| Web | HTTPS | 2 | 1 online · 0 offline |
| Web | `www` host (apex only) | 0.5 | 1 resolves · 0.3 missing |
| Web | HTTP/3 (HTTPS record, [RFC 9460](https://www.rfc-editor.org/rfc/rfc9460)) | 0.25 | 1 when advertised (only counted if present) |
| Registry | Expiry | 1.5 | 1 > 60 days · 0.4 ≤ 60 days · 0 expired |
| Registry | Transfer lock | 1 | 1 `clientTransferProhibited` · 0.3 unlocked |
| Email | SPF | 2 | 1 `-all` · 0.75 `~all` or `redirect=` · 0.15 `?all` · 0 `+all`, missing, multiple records or > 10 lookups |
| Email | DMARC | 2 | 1 `p=reject` · 0.85 `p=quarantine` · 0.8 / 0.7 with `pct` < 100 · 0.35 `p=none` · 0 missing |
| Email | DKIM (domains with mail) | 1.5 | 1 all keys ≥ 2048 bits · 0.6 a weak key · 0.4 no key among the common selectors |
| Email | MTA-STS (domains with mail) | 0.6 | 1 enabled · 0.3 not set |
| Email | TLS-RPT (domains with mail) | 0.4 | 1 enabled · 0.3 not set |
| Email | BIMI (domains with mail) | 0.2 | 1 logo · 0.5 not set |
| Email | Null MX (domains without mail) | 0.3 | 0.5 when not declared ([RFC 7505](https://www.rfc-editor.org/rfc/rfc7505)) |
| Attack surface | Subdomain takeover | 2.5 | 1 none found · 0 any dangling CNAME |
| Attack surface | Third-party aliases | 0 | Informational only |

### Notes on individual checks

- **SPF lookups** are counted recursively through every `include:` and `redirect=`; more than 10 is a PermError ([RFC 7208](https://www.rfc-editor.org/rfc/rfc7208) §4.6.4).
- **DMARC** on a subdomain falls back to the organisational domain's policy (and its `sp=` tag) when the subdomain has none.
- **DKIM key size** is estimated from the length of the base64 public key (`p=`): about 1024, 2048, 3072 or 4096-bit RSA, or Ed25519.
- **CAA fix** suggestions are built from the certificate authorities found in the domain's own Certificate Transparency history.
- **Dangling CNAME**: a hostname seen in CT logs whose CNAME target no longer resolves. Some DNS hosts answer NOERROR/NODATA for names that do not exist; the satellite probes a random label first so those empty answers are read as "gone from DNS", not as takeover risks.

---

## 🧬 Domain DNA

The DNA is a SHA-256 fingerprint of the records that define who controls a domain:

```text
canon = domain + "\n" + "NS=…|…" + "\n" + "MX=…" + "\n" + "TXT=…" + "\n" + "CAA=…" + "\n" + "DS=…" + "\n" + "CNAME=…"
dna   = SHA-256(canon)                     # Web Crypto, computed locally
bases = for each byte b of dna: "ACGT"[b & 3]
```

The 32 bases are drawn as a double helix. The hash and the record sets are stored in the browser's `localStorage` (`xray:<domain>`); on the next scan, any change is reported as a **mutation** with an exact diff of the records that changed.

---

## 🌍 Propagation Status (on-demand)

The selected record type is queried from **26 vantage points**: 21 cities through Google Public DNS with EDNS Client Subnet ([RFC 7871](https://www.rfc-editor.org/rfc/rfc7871)) plus 5 public resolvers (Cloudflare, Google, Quad9, AdGuard and AliDNS).

- The **majority answer** is the answer returned by most reachable vantage points.
- **Operational**: every reachable point agrees with the majority and the website answers over HTTPS.
- **Partially propagated (degraded)**: some points see a different answer or none, or the HTTPS probe fails.
- **Outage**: the majority answer is NXDOMAIN or a resolver error, or a record the zone cannot live without is missing.
- **Unknown**: no vantage point could be reached.

---

## 📡 24/7 Monitor: Status and Uptime

`monitor/check.mjs` runs every 15 minutes (`cron 7,22,37,52`) for the hosts in `monitor/config.json`.

| Check | Operational | Degraded | Outage |
|---|---|---|---|
| DNS (NS, A, CNAME) | All 26 points agree and match the expected value | Some points disagree, or a CNAME points somewhere unexpected | The majority answer is an error or no record |
| HTTPS | HTTP < 400 | HTTP 4xx | No answer or HTTP 5xx (outage only for the apex) |
| TLS certificate | Trusted, > `certWarnDays` (14) days left | Expires within 14 days | Not trusted (outage only for the apex) |

- **Overall status** is the worst of the apex checks (NS, A and the apex website). A problem on a subdomain can make the fleet **degraded**, never **outage**.
- **Uptime** counts the share of runs **without a full outage**: last 24 h and 7 days from `history.json`, 30 and 90 days from the daily buckets in `daily.json`.
- **Incidents**: after `alerts.confirmRuns` (2) failed runs in a row, the monitor opens a GitHub issue (an e-mail alert for watchers) and closes it automatically when everything is operational again.

---

#### Copyright © 2025-2026 Gerivan Costa dos Santos
