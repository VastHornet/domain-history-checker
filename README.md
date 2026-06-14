[Domain History Checker](https://apify.com/trovevault/domain-history-checker?fpr=data)

Research the full history of any domain — how old it is, what content it used to host, whether it was ever used for malware, spam, or phishing, and whether it carries any DNS blacklist flags. No API keys required.

Essential for **domain buyers**, **SEO professionals**, and **security researchers** who need full due diligence before acquiring, trusting, or building on an expired or unfamiliar domain.

---

## What does Domain History Checker look up?

### Registration data (RDAP)

RDAP (Registration Data Access Protocol) is the standardised replacement for WHOIS, returning structured JSON registration data directly from the domain registry.

- **Domain age** — days since the domain was first registered
- **Registration date** — when the domain was created (cannot be falsified by sellers)
- **Expiration date** — when the current registration expires
- **Registrar** — who currently manages the domain
- **Status flags** — administrative locks such as `clientDeleteProhibited`, `clientTransferProhibited`

### Wayback Machine (Internet Archive)

The Internet Archive has been crawling and archiving the web since 1996. The actor queries the CDX API to find the first and most recent snapshot of any domain.

- **First snapshot date** — earliest recorded appearance on the web
- **Most recent snapshot** — last time the domain was actively crawled and archived
- **Years active** — span between first and last snapshot
- **Has any history** — some domains have never been archived (very new or very low-traffic)

### URLHaus (abuse.ch) — full malware hosting history

URLHaus is a free threat intelligence feed maintained by the abuse.ch community, tracking URLs used to distribute malware. The actor queries **all historical records**, not just currently active ones.

- Was this domain ever used to host malware?
- How many malware URLs were associated with it in total?
- Are any still active right now?
- Threat type (Emotet, RedLineStealer, AgentTesla, etc.) and date per record

### ThreatFox (abuse.ch) — full IOC history

ThreatFox tracks Indicators of Compromise (IOCs) — domains and IPs used in active malware operations. The actor queries **all IOC records ever**, covering the domain's complete threat history.

- Is this domain a known C2 (command-and-control) server?
- Was it used for payload delivery, phishing, or botnet infrastructure?
- Confidence level (0–100) and malware family per record
- First and last seen dates for each IOC

### DNS Blacklists — 5 lists via DNS queries

Real-time DNS queries against 5 domain-based blacklists. Unlike the URLHaus/ThreatFox checks (which reflect historical data), these reflect the domain's **current listing status**.

| List | Focus |
| --- | --- |
| SURBL Multi | Aggregated spam URL intelligence |
| URIBL Multi | Broad-coverage spam domain list |
| NordSpam DBL | Spam-sourced domain list |
| MSRBL Phishing | Phishing-specific domain list |
| MSRBL Spam | Spam-specific domain list |

---

## What can I do with domain history data?

### Expired domain due diligence

The most common use case. Before purchasing an expired domain — for SEO link equity, email infrastructure, or brand use — run a full history check. Look for:

- **No URLHaus records** — the domain was never used to host malware
- **No ThreatFox IOCs** — the domain was never flagged as C2 or phishing infrastructure
- **Wayback history that matches the stated niche** — a domain claiming SEO value should have relevant archived content, not parked pages or foreign-language spam
- **Domain age that matches the claimed age** — RDAP registration dates cannot be falsified

### SEO risk assessment

A domain's link profile is only part of the picture. Domains with spam blacklist history or malware associations may carry negative trust signals that are difficult to recover from, regardless of backlink quality. Run this check before any domain acquisition intended for SEO purposes.

### Brand protection monitoring

Monitor domains similar to yours — typosquatting variants, competitor domains, brand keyword combinations — to detect if any are being weaponised for phishing or malware distribution targeting your customers or employees.

### Domain age verification

RDAP registration dates come directly from domain registries and cannot be altered. Use this to verify the claimed age of a domain before relying on it for trust signals, partnerships, or SEO value assessments.

### Security research and threat actor mapping

Map the historical infrastructure of threat actors by checking known malicious domains against URLHaus and ThreatFox. Identify malware families, C2 patterns, and domain rotation strategies from the historical IOC data.

---

## Why use Domain History Checker instead of alternatives?

| Feature | DomainTools / SecurityTrails (paid) | Domain History Checker |
| --- | --- | --- |
| Cost | $99–$999/month subscription | Free, pay-per-use (< $0.01 per domain) |
| Historical malware records | Partial coverage | Full URLHaus + ThreatFox history |
| Wayback Machine integration | Not included | First + last snapshot, years active |
| RDAP data | ✓ | ✓ (from authoritative registry) |
| API key required | Yes | No |
| Bulk processing | Limited on free tier | Any number of domains per run |

---

## How to use Domain History Checker

1. Add one or more domains to the **Domains to Check** input
2. Click **Start** — results appear within seconds
3. Export as JSON, CSV, or Excel

No API keys. No proxy. Pure DNS queries and open threat intelligence APIs.

---

## How much will it cost?

Domain History Checker uses only open APIs and DNS queries — no browser rendering, no proxies.

**Typical costs:**

- 1–10 domains: < $0.01
- 100 domains: < $0.05
- 1,000 domains in a single run: < $0.20

**Cost tips:**

- All five data sources run in parallel per domain — no extra cost for checking more sources
- A 5-second timeout per external call prevents any unresponsive source from extending the run

See the [Apify pricing page](https://apify.com/pricing) for full pricing details.

---

## How does Domain History Checker work?

The actor runs all five data sources in parallel for each domain:

1. **RDAP query** → `rdap.org/domain/{domain}` — structured registration data from the registry
2. **Wayback CDX API** → `web.archive.org/cdx/search/cdx?url={domain}` — first snapshot date
3. **Wayback Availability API** → `archive.org/wayback/available?url={domain}` — most recent snapshot
4. **URLHaus API** → `POST urlhaus-api.abuse.ch/v1/host/` — all historical malware records
5. **ThreatFox API** → `POST threatfox-api.abuse.ch/api/v1/` — all historical IOC records
6. **DNS queries** → 5 domain blacklists in parallel via Node's built-in DNS resolver

All sources complete within a few seconds per domain. A 5-second timeout per external call prevents any single unresponsive source from blocking the run.

---

## Output fields

| Field | Description |
| --- | --- |
| `domain` | The domain checked |
| `isClean` | `true` if no malware, IOC, or blacklist history found |
| `riskLevel` | `low`, `medium`, or `high` based on number of flag sources |
| `registrar` | Domain registrar |
| `registrationDate` | Date the domain was first registered |
| `expirationDate` | Current expiration date |
| `domainAgeDays` | Days since registration |
| `hasWaybackHistory` | `true` if Wayback Machine has any snapshots |
| `waybackFirstSeen` | Date of the earliest Wayback snapshot |
| `waybackLastSeen` | Date of the most recent Wayback snapshot |
| `waybackYearsActive` | Years between first and last snapshot |
| `urlhausFound` | `true` if URLHaus has any record for this domain |
| `urlhausUrlsCount` | Total malware URLs ever recorded |
| `urlhausActiveCount` | Malware URLs currently live |
| `urlhausUrls` | URL details (up to 10) |
| `threatFoxFound` | `true` if domain is a known IOC in ThreatFox |
| `threatFoxIocCount` | Number of IOC records |
| `threatFoxIocs` | IOC details (up to 5) |
| `domainBlacklists` | Per-list DNS blacklist result |
| `domainBlacklistCount` | Number of DNS blacklists that flagged this domain |

---

## Understanding the risk levels

| Level | Meaning |
| --- | --- |
| `low` | No flags found on any source |
| `medium` | One flag source triggered (e.g. on a blacklist but no malware or IOC history) |
| `high` | Two or more flag sources triggered (e.g. malware history + currently blacklisted) |

> A `high` risk level does not mean the domain is unsafe today — it means the domain has a flagged history that warrants deeper investigation. Many previously abused domains are cleaned up and resold. Use this data as a starting point for due diligence, not as a final verdict.

---

## Domain History Checker vs Domain Security Scanner

|  | Domain History Checker | [Domain Security Scanner](https://apify.com/trovevault/domain-security-scanner) |
| --- | --- | --- |
| **Focus** | Past — was this domain ever bad? | Present — is this domain bad right now? |
| **Best for** | Buying expired domains, SEO due diligence | Security monitoring, incident response, vendor vetting |
| **URLHaus** | All historical entries (online + offline) | Active URLs only |
| **ThreatFox** | All IOC records ever | Last 30 days only |
| **RDAP / Wayback** | ✓ | ✗ |
| **PhishTank / Sucuri** | ✗ | ✓ |
| **VirusTotal / Safe Browsing** | ✗ | ✓ (optional) |

For a **complete picture**, run both — Domain History Checker for the domain's full past, and Domain Security Scanner for its current threat status.

---

## Frequently asked questions

**What is the difference between Domain History Checker and Domain Security Scanner?**
Domain History Checker focuses on the **past** — was this domain ever bad? [Domain Security Scanner](https://apify.com/trovevault/domain-security-scanner) focuses on the **present** — is this domain bad right now? For expired domain buying, use Domain History Checker. For live threat monitoring, use Domain Security Scanner.

**What is RDAP and how is it different from WHOIS?**
RDAP (Registration Data Access Protocol) is the standardised successor to WHOIS, introduced by ICANN. It returns structured JSON data with better encoding support and more consistent field names. This actor queries `rdap.org`, a free public RDAP gateway that covers all major TLDs.

**Why would a domain have URLHaus records but still be listed for sale as clean?**
URLHaus records are not visible to most domain buyers and are not part of standard reputation checks at domain registrars. A domain can have active URLHaus malware history and still be listed as available for purchase with no warnings. That's exactly what this actor surfaces.

**Can I use this to check domains I don't own?**
Yes. All checks use public APIs and DNS queries. No domain ownership or access is required.

**What does it mean if the Wayback Machine shows no history?**
Either the domain was registered very recently, had very low traffic in its previous life, or the Internet Archive's crawlers never indexed it. No history is not necessarily suspicious — but it means you cannot verify what content it previously hosted.

**Does a ThreatFox listing mean the domain is currently dangerous?**
Not necessarily. ThreatFox shows all historical IOC records. Check the `last_seen` date — an IOC from 3 years ago is very different from one from last month. Use [Domain Security Scanner](https://apify.com/trovevault/domain-security-scanner) to check for active threats only.

**Can I use Domain History Checker via the Apify API?**
Yes. Use the [Run Actor](https://docs.apify.com/api/v2#/reference/actors/run-collection/run-actor) endpoint with your actor ID and input JSON. Results are available in the dataset as soon as the run completes.

**Can I use Domain History Checker through an MCP Server?**
Yes. Via the [Apify MCP server](https://mcp.apify.com), you can call this actor from any MCP-compatible AI assistant (Claude, ChatGPT, etc.) to research domains in real time from a conversation.

**Is checking domain history legal?**
Yes. This actor queries only public registries, open threat intelligence APIs (URLHaus, ThreatFox), and the Internet Archive — all of which provide public, freely accessible data. No access to private or restricted information is involved.

---

## Related actors

- **[Domain Security Scanner](https://apify.com/trovevault/domain-security-scanner)** — active threat intelligence: URLHaus malware (live), ThreatFox recent IOCs (last 30 days), PhishTank phishing, Sucuri multi-vendor scan, and 8 DNS blacklists
- **[Email Domain Blacklist Checker](https://apify.com/trovevault/email-domain-blacklist-checker)** — 13 email blacklist checks (SURBL, SpamCop, Barracuda, URIBL) plus SPF, DMARC, MX, and PTR validation
- **[Domain Ownership Checker](https://apify.com/trovevault/domain-ownership-checker)** — bulk RDAP lookup: registration date, expiry, registrar, availability, pending delete detection

---

## Changelog

### 2026-03-05 — v0.1.4

- Removed Spamhaus DBL — returns positive results for all domains from unauthorized datacenter IPs (anti-harvesting), causing false positives on every run
- Now checks 5 domain-based DNS blacklists — all verified to work correctly without paid authorization

### 2026-03-05 — v0.1.0

- Initial release
- RDAP registration data (age, registrar, expiration)
- Wayback Machine first/last snapshot and active years
- URLHaus malware hosting history (all entries including historical)
- ThreatFox IOC history (all entries including historical)
- 5 domain-based DNS blacklist checks
- Risk level aggregation: low / medium / high

---

## Your feedback

Found a bug or have a feature request? [Open an issue](https://github.com/apify/apify-community/issues) or contact us through the Apify platform. Your feedback helps improve this actor for everyone.