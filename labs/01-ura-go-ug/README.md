# Lab 01 — Passive Reconnaissance: `ura.go.ug`

**Target:** Uganda Revenue Authority (`ura.go.ug`)  
**Date:** June 2026  
**Type:** Passive OSINT — no active scanning, no authentication, no exploitation  
**Author:** Cyril Baaya ([@cyr6x](https://github.com/cyr6x))

---

## Objective

Perform passive reconnaissance against `ura.go.ug` to enumerate publicly available subdomains, IP addresses, email addresses, and infrastructure details. The goal is to understand the public attack surface as it would appear to an outside observer prior to any authorized engagement.

---

## Legal & Ethical Notice

> This lab uses **passive techniques only**. All data was retrieved from publicly available sources including certificate transparency logs, DNS records, and indexed URLs.  
> No systems were accessed, scanned, or probed. This is strictly for learning and portfolio purposes. The author has no affiliation with the Uganda Revenue Authority.

---

## Tools & Environment

| Item | Detail |
|------|--------|
| OS | Kali Linux |
| Tool | theHarvester 4.10.1 |
| Sources | `hackertarget`, `urlscan`, `certspotter`, `duckduckgo` |
| Scope | `ura.go.ug` and all subdomains |
| Technique | Passive only (no active probing) |

**Command used:**
```bash
theHarvester -d ura.go.ug -l 10 -b hackertarget,urlscan,certspotter,duckduckgo
```

Raw output: [`artifacts/theharvester_ura_go_ug.txt`](artifacts/theharvester_ura_go_ug.txt)

---

## Summary of Findings

| Category | Count | Notes |
|----------|-------|-------|
| ASNs | 2 | AS21491, AS37679 |
| Interesting URLs | 17 | Mix of portals, auth endpoints, and web apps |
| IP Addresses | 7 | All within `196.10.228.x` and `196.0.x.x` ranges |
| Email Addresses | 1 | `services@ura.go.ug` |
| Hosts / Subdomains | 45 | Wide mix of production, test, and internal-facing services |

---

## Infrastructure Analysis

### 1. ASN & IP Range

Two ASNs were identified:
- **AS21491** and **AS37679** — both associated with Ugandan internet infrastructure.

All 7 discovered IPs fall within tightly grouped ranges (`196.10.228.x`, `196.0.41.x`, `196.0.18.x`), indicating URA self-hosts the majority of its services on-premises or within a managed Ugandan data centre rather than relying on cloud providers.

### 2. Production vs. Test/Dev Environments

Several subdomains expose what appear to be **test or staging environments** alongside production:

| Test/Dev Subdomain | Likely Production Counterpart |
|--------------------|--------------------------------|
| `efristest.ura.go.ug` | `efris.ura.go.ug` |
| `banktest.ura.go.ug` | `bankpmts.ura.go.ug` |
| `asytest.ura.go.ug` | `asyworld.ura.go.ug` |
| `stptest.ura.go.ug` | *(staging for STP system)* |
| `testpayments.ura.go.ug` | `bankpmts.ura.go.ug` |
| `touchpointtest.ura.go.ug` | `touchpoint.ura.go.ug` |

> **Note (educational):** In an authorized penetration test, test/staging environments are often prioritised for review as they may have less-stringent security controls than production systems.

### 3. Email & Communication Infrastructure

Email infrastructure is clearly visible in the subdomain data:

- `mail.ura.go.ug` → Exposed **Outlook Web Access (OWA)** login portal
- `email.ura.go.ug` → Likely internal mail relay
- `spamfilter.ura.go.ug`, `spamfilter02.ura.go.ug` → Spam filtering layer
- `sip.ura.go.ug` → VoIP/SIP infrastructure

The OWA endpoint (`mail.ura.go.ug/owa/auth/logon.aspx`) is a commonly targeted surface in phishing and credential-stuffing scenarios — noted here as a **general awareness point**, not as evidence of vulnerability.

### 4. Portal & Authentication Endpoints

Multiple public-facing portals were identified:

| Subdomain | Likely Purpose |
|-----------|----------------|
| `auth.ura.go.ug` | Central authentication / SSO |
| `portal.ura.go.ug` | Taxpayer portal |
| `webportal.ura.go.ug` | Web portal (possibly admin) |
| `selfhelp.ura.go.ug` | Self-service taxpayer portal |
| `mytouchpoint.ura.go.ug` | Customer touchpoint system |
| `isupplier.ura.go.ug` | Supplier/vendor portal |
| `careers.ura.go.ug` | HR / recruitment portal |

### 5. Financial & Payment Systems

Payment-related subdomains were discovered, indicating URA hosts its own payment processing:

- `bankpmts.ura.go.ug` — bank payments
- `banktest.ura.go.ug` — payment testing
- `testpayments.ura.go.ug` — additional payment test environment
- `receiptyange.ura.go.ug` — likely receipt management

### 6. Specialised Systems

| Subdomain | Inferred System |
|-----------|----------------|
| `efris.ura.go.ug` | Electronic Fiscal Receipting and Invoicing Solution (EFRIS) |
| `efrismfr.ura.go.ug` | EFRIS mobile/field receipting |
| `efrissup.ura.go.ug` | EFRIS supplier interface |
| `ehub.ura.go.ug` | Electronic hub / integration layer |
| `hclb.ura.go.ug` | Possibly Harmonised Customs & Licensing Bureau |
| `raddex.ura.go.ug` | Likely customs/goods declaration exchange |
| `thetaxman.ura.go.ug` | Public-facing tax information |
| `tunnel.ura.go.ug` | VPN/tunnel endpoint |
| `uramedia.ura.go.ug` | Media/communications |

---

## Reconnaissance Methodology

```
1. Define scope         → Primary domain ura.go.ug; passive sources only
2. Run theHarvester     → Multiple passive engines (no active DNS brute-forcing)
3. Aggregate results    → Collect hosts, IPs, URLs, emails, ASNs
4. Categorise findings  → Group by function (mail, payment, auth, test, etc.)
5. Document             → Structured write-up with ethical framing
```

---

## Next Steps (If This Were an Authorised Engagement)

This passive phase would feed into subsequent authorised stages:

1. **DNS enumeration** — Run `dnsx` or `subfinder` to validate and expand subdomain list
2. **HTTP probing** — Use `httpx` to check which hosts are live and identify technologies
3. **Certificate analysis** — Enumerate SAN entries from TLS certificates for additional subdomains
4. **Threat modelling** — Map discovered services to potential attack paths for the engagement scope
5. **Reporting** — Deliver structured findings to client with severity ratings and remediation advice

> None of the above steps were performed in this lab — they are listed to demonstrate understanding of the recon lifecycle.

---

## Key Takeaways

- Passive recon alone reveals substantial infrastructure detail without touching a single system
- Test/staging environments are a consistent theme — often overlooked in hardening programmes
- Public OWA portals and exposed payment infrastructure are high-visibility targets in threat models
- Understanding a target's ASN and IP ranges helps scope future authorised assessments efficiently
