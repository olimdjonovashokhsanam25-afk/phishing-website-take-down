Phishing Site Investigation & Takedown Reporting — Fake Uzbekistan Government Portal
Case under active monitoring. Status section at the bottom will be updated once the domain is confirmed down.

What I did
Found a phishing site being promoted on social media, impersonating the official Government of Uzbekistan portal (gov.uz) with a fake social-support payment scheme. Verified it was malicious using multiple OSINT/threat-intel sources, identified the registrar and likely hosting provider, and filed abuse reports to every relevant party.

How it was found
The site was being promoted via a Telegram/Facebook post styled as legitimate news (using Kun.uz branding), advertising a fake "up to 35,000,000 so'm social support payment" program, with a shortened link (share.google/...) pointing to the actual phishing domain.

Verification
VirusTotal: URL flagged as phishing by 2 security vendors    <img width="1768" height="658" alt="image" src="https://github.com/user-attachments/assets/d6c423e8-2a99-4c20-b4ce-faf2f45a1e5f" />

urlscan.io: scan confirmed the page mimics an official government portal and leads to a form that collects phone numbers and personal details  <img width="1221" height="908" alt="image" src="https://github.com/user-attachments/assets/aa47ab89-db27-40f0-a1d1-135f68da2cb1" />

Technical identification
Checked where the domain was actually hosted and registered, since the site itself gave no indication:

Resolve-DnsName -Name govvip.verify-seed.info -Type A -Server 8.8.8.8 -DnsOnly
Result: resolved to 172.67.196.19 and 104.21.82.55 — both Cloudflare IP ranges, meaning the domain is proxied through Cloudflare. urlscan.io's scan pointed to the underlying deployment being hosted on Vercel (mygov29.vercel.app).

WHOIS lookup on the domain confirmed: <img width="587" height="717" alt="image" src="https://github.com/user-attachments/assets/12fe0f3a-e843-4223-b5d9-5bd78be6d7f8" />
whois shows that the domain is bought recently which is the next big flag of the websit ebeing malicious.

Domain: verify-seed.info
Registered: 2026-05-04
Registrar: Dynadot Inc
Nameservers: maisie.ns.cloudflare.com, vasilii.ns.cloudflare.com
Reports filed
Party	Role	Channel	Status
Dynadot	Domain registrar	Email to abuse@dynadot.com	Submitted
Vercel	Suspected hosting provider	Official form (vercel.com/abuse)	Submitted
Google Safe Browsing	Browser warning listing	Report form (safebrowsing.google.com)	Submitted
UZCERT	Uzbekistan national CERT	Email to incident@uzcert.uz	Submitted
Cloudflare	DNS/proxy provider	Official abuse form (abuse.cloudflare.com), phishing category	Submitted
Each report included the malicious URL, registration details, VirusTotal/urlscan.io evidence, and a description of the scam mechanism. For the Cloudflare report, the website owner was deliberately not notified (left unchecked), to avoid tipping off the operator before action could be taken.

Why multiple parties were reported, not just one
A single-party report can take time, or go nowhere if that provider is slow to act. Reporting in parallel to the registrar, the suspected host, the DNS/proxy provider, a browser-level blocklist, and the relevant national CERT increases the odds of at least one channel acting quickly, and some (Safe Browsing) protect users even before the domain itself is taken down.

Status
Reports submitted. Domain was still resolving at time of writing. Will update with outcome (takedown confirmation, response times per channel) once resolved.

What I still need to learn
DNS architecture fundamentals — initially confused a domain's DNS host with its CDN/proxy provider when both Cloudflare and Hostinger showed up in different lookups. Had to work through NS/SOA/A record queries methodically to untangle it; want this to be instant recognition, not a multi-step debug.
How DNS cache poisoning actually works — had the right instinct (no DNSSEC = risk) but the wrong mental model of the attack mechanism. Need to study resolver-level attacks (cache poisoning, Kaminsky-style attacks) properly rather than reasoning from the term alone.
Reading abuse/report forms before filling them out — submitted into the wrong Cloudflare form (DMCA/copyright) before realizing it, because I didn't check the category selector first. Need to slow down and confirm I'm in the right form/category before entering details, especially on providers with multiple complaint types.
OSINT recon on CDN-protected origins — spent real time trying to find an origin IP behind Cloudflare with Shodan/Censys/SecurityTrails without a clear result. Want to actually learn the proper techniques here (historical DNS records, SSL cert transparency logs, subdomain enumeration) instead of just trying tools ad hoc.
Abuse-reporting standards by provider — each provider (registrar, host, CDN, CERT, browser blocklist) wants different evidence formats and has different categories. Want to build a reusable checklist/template for this instead of researching it fresh each time.
Skills demonstrated
OSINT verification using VirusTotal and urlscan.io before taking any action
WHOIS and DNS investigation to identify registrar, DNS provider, and hosting provider from a live domain
Recognizing the difference between a domain's DNS/proxy provider and its actual content host
Writing abuse reports tailored to each provider's required format and evidence standards
Choosing the right reporting channel per provider (form vs. email) instead of assuming one method works everywhere
Multi-channel reporting strategy to maximize speed and likelihood of takedown
