# NexaShield Abuse IP methodology

[Français](METHODOLOGIE.md) · [Back to the README](../README.en.md)

This page describes what the program that publishes this repository actually does: where addresses come from, which evidence is required, what is excluded, how long an address stays listed and how to have it removed. It claims no certification.

## 1. Where observations come from

Every address comes from **inbound** attacks against servers we operate ourselves. No address is copied from another reputation list.

The sensors are:

- **EDR agents** on our servers, forwarding system, authentication (SSH), web server and mail server logs;
- a **network IDS** inspecting inbound traffic;
- a **web application firewall (WAF)** in front of our sites;
- our **firewalls**, which automatically ban an address after a burst of attacks.

These sensors feed a SIEM. Each alert carries a source address, a detection rule, a severity level (0 to 15 scale) and groups describing its nature.

## 2. Attack type

The publisher classifies each alert whose source is a public address by the groups of the rule that produced it, in the priority order of the table (the first matching type wins):

| Type | Code | Recognised rule groups |
|---|---|---|
| Known botnet / C2 infrastructure | `c2` | c2, threatfox |
| Spamhaus DROP listed network | `spamhaus` | spamhaus |
| Port scanning | `scan` | recon, scan, portscan (or "scan" in the description) |
| SSH brute force | `ssh` | sshd, pam |
| SMTP / IMAP brute force | `mail` | postfix, dovecot, sendmail, exim, mail, webmail |
| Web injection payload blocked by WAF | `waf` | modsecurity, waf, our WAF groups |
| Exploitation attempt (CVE, RCE, injection) | `exploit` | ids, suricata, exploit, sql_injection, xss, rce, web_scan |
| Abusive HTTP requests | `web` | web, accesslog, apache, nginx |

An alert with no recognised type is never counted. **Successful** login alerts, automatic response alerts and internal SIEM alerts are ignored.

## 3. Evidence thresholds (addresses published since 2026-12-07)

An address is published if either condition holds:

1. **At least one alert of level 10 or more** from that address, with a recognised type. Example: at level 10, SSH brute force is a correlation of several authentication failures in a short time, not a single failure.
2. **An automatic ban on our firewalls**. Bans are triggered by bursts: repeated SSH failures, repeated SMTP authentication failures, bursts of failing web requests or web attacks (SQL injection, XSS), brute force or scanning seen by the network sensor. For a banned address, all its alerts with a recognised type count, whatever their level; if it has none, the type is derived from the rule that triggered the ban (SSH brute force, SMTP brute force, web burst, network scan); otherwise the address is not published.

The **events** count of an address is the number of alerts with a recognised type it produced (all levels), added to the history published before the restart.

**No abuse report has been sent since 2026-12-07.** The `reported` field of new addresses reads "not reported (detection evidence)", and their record says they are published on detection evidence only.

### Addresses published before 2026-12-07

They come from the previous system, whose thresholds as published at the time were: 1 C2 contact, 2 exploits, 5 malicious web requests or 10 SSH failures, with a report to the network's abuse contact; permanently banned addresses were added too. That system is retired and its thresholds can no longer be checked against code: we quote them as they were published. A reported address carries a date in `reported`; the others read "not reported (permanent ban)".

## 4. What is excluded

These exclusions apply to **every** published list (`lists/`, `lists/recent/`, high confidence list, `bans/`), history included:

- **our own networks** (internal list of addresses and ranges, read at every publication);
- **non public addresses**: private, CGNAT, loopback, link local, reserved, documentation, multicast;
- **addresses removed on request**: never republished.

On top of that, for addresses published since 2026-12-07:

- **CDNs**: autonomous systems AS13335 and AS209242 (Cloudflare), AS20940 and AS16625 (Akamai), AS54113 (Fastly), or an operator whose name contains Cloudflare, Akamai or Fastly;
- **known research scanners**: AS398324 and AS398705, AS10439, AS211298, AS6939, or an operator whose name contains Censys, Shodan, Shadowserver, Rapid7, BinaryEdge, Stretchoid, Onyphe, LeakIX, Internet Measurement, Criminal IP, Palo Alto, Xpanse or ReCyber.

## 5. Confidence and freshness

Each address carries, in `abuse-ip.json` and `abuse-ip.csv`:

- `derniere_activite`: date (UTC) of the last observed alert;
- `confiance` (confidence):
  - **haute** (high) if all three hold: last activity at most 30 days old; evidence spread over at least 3 days (between first and last alert); and either application-level evidence (`exploit`, `ssh`, `web`, `waf` or `mail`) or at least 100 events. A port scan (`scan`), a C2 list match (`c2`) or a Spamhaus network is not enough on its own;
  - **moyenne** (medium) otherwise.

| List | Content | Recommended use |
|---|---|---|
| [`lists/blocklist-haute-confiance.txt`](../lists/blocklist-haute-confiance.txt) | high confidence | automatic blocking |
| [`lists/recent/7j.txt`](../lists/recent/7j.txt) | last activity within 7 days | active attackers |
| [`lists/recent/30j.txt`](../lists/recent/30j.txt), [`90j.txt`](../lists/recent/90j.txt) | last activity within 30 or 90 days | broad blocking |
| [`lists/plain/all.txt`](../lists/plain/all.txt) and derived formats | every address | logging, SIEM, hunting |

The sub lists are always included in the full list, and the high confidence list in the 30 day list. The repository quality check (`tools/ci/validate_lists.py`) verifies this at every publication.

## 6. Lifetime of an address

- **Full list**: a published address stays **with no time limit**, unless removed on request. This is why we recommend the sub lists for blocking.
- **Recency and high confidence lists**: an address leaves them by itself once its last activity falls outside the window (7, 30 or 90 days).
- **`bans/`**: historical list of permanent bans until 2026-11-26, no longer fed since then; only removals are applied.

## 7. Publication and verification

- The publisher runs **every hour**. It publishes only when data changed, and only after the quality check (valid public addresses, no duplicates, consistency across all formats, correct checksums). If the check fails, nothing is published.
- Every day, a **dated release** `liste-YYYY-MM-DD` freezes the list, with the IPs added and removed since the previous release and a `SHA256SUMS` file: [releases](https://github.com/bastivanconsulting/Nexashield-Abuse-IP/releases).
- [`lists/SHA256SUMS`](../lists/SHA256SUMS) gives the checksum of each file in `lists/`: `sha256sum -c --ignore-missing SHA256SUMS`.
- Country and network: DB-IP database (CC BY 4.0) for addresses published before 2026-12-07, then registration country and autonomous system from RIPEstat.

## 8. Requesting a removal

- Open a [removal request](https://github.com/bastivanconsulting/Nexashield-Abuse-IP/issues/new?template=retrait-ip.yml) (public), or email [contact@bastivan.com](mailto:contact@bastivan.com) if you prefer discretion.
- Every request is reviewed by a person. A removed address disappears from all lists at the next run and is never republished.
- A flaw in a script: [security policy](../SECURITY.md), never in public.
