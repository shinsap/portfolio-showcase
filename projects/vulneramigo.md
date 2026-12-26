# Vulneramigo

## Overview

Vulneramigo is a lightweight web app (PWA) that turns website security settings and vulnerability information for PHP, Node.js, Oracle Java SE, and Next.js into a report that both web agencies and their clients can understand. It is designed as a communication tool: it helps people who are not security specialists see what to improve and what to do next.

Version checks are based on official advisories: from the version and configuration the user enters, Vulneramigo shows whether an included advisory may apply, the fixed version, and the action to take. It is a decision-support tool for a limited set of products, not a comprehensive vulnerability scanner.

Vulneramigo is publicly available and running in production at https://vulneramigo.nortelia.co.jp/ (BETA).

## December 2026 security updates

Two updates were released in December 2026, taking the diagnostic rules from 47 to 62 and then to 80.

### December 24 release (62 → 80 rules)

Released to production on 2026-12-24 ([announcement](https://nortelia.co.jp/news/2026-12-24-vulneramigo-php-node-nextjs-security-update/), Japanese / English).

| Product | Before | After |
|---|---:|---:|
| PHP | 14 | 22 |
| Node.js | 15 | 16 |
| Oracle Java SE | 7 | 7 |
| Next.js | 26 | 35 |
| Total | 62 | 80 |

- **PHP:** 5 Critical and 3 High vulnerabilities published on December 17.
- **Node.js:** 1 Critical vulnerability (CVE-2026-143945), which affects the 26.x line only.
- **Next.js:** 5 High and 3 Moderate vulnerabilities published on December 15, plus CVE-2025-29927. The latter was published in March 2025 and was added because it was listed in the CISA catalog of known exploited vulnerabilities in December 2026.
- **Conditions that remain after updating:** for two PHP vulnerabilities, official information lists conditions that can remain even on a fixed version. The report now asks about them and does not show "no action needed" until they are ruled out.

**Quality checks:** 896 Vitest tests, type check, build, print-check (51 checks), and a comparison confirming that existing rules gave the same results as before. The independent AI review requested changes in the first round and passed in the second. The release was checked on a Cloudflare preview, rolled out to 100% of production, and checked there. PDF saving from a real browser and physical smartphones remain unverified.

### December 11 release (47 → 62 rules)

Released to production on 2026-12-11 ([announcement](https://nortelia.co.jp/news/2026-12-11-vulneramigo-php-node-security-update/), Japanese / English). The release added 15 newly published vulnerabilities and expanded the diagnostic rules from 47 to 62.

| Product | Before | After |
|---|---:|---:|
| PHP | 3 | 14 |
| Node.js | 11 | 15 |
| Oracle Java SE | 7 | 7 |
| Next.js | 26 | 26 |
| Total | 47 | 62 |

- **PHP:** 7 Critical and 4 High vulnerabilities, with fixed versions per release branch.
- **Node.js:** 4 High vulnerabilities.
- **Next.js:** CVE and external-database references updated for 7 existing advisories. This was a metadata update; the rule count and judgment logic did not change.
- **Windows PHP builds (Brotli):** suppressed guidance that could point users to an outdated rebuild. When the bundled library cannot be confirmed from official information, the report asks users to check with their provider instead of reaching a conclusion. This is an interim measure; a permanent fix is pending.
- **PHP 8.6:** not yet formally supported. The tool reports that it cannot reach a conclusion rather than treating 8.6 as safe.
- Japanese / English / Spanish display and the existing URL check were preserved.

**Quality checks:** TypeScript type check, Vitest (34 files / 837 tests), build, print-check (51 checks), 30 generated PDFs compared against expected scenarios, and an independent AI review that ended with 0 Critical / 0 High / 0 Medium findings. The release was verified on a Cloudflare preview, rolled out to 100% of production, and checked in production, with security headers, existing features, and the rollback procedure kept in place. Some items remain unverified, such as PDF saving from a real browser's print dialog and checks on physical smartphones.

**How the release was run:** monitoring of official security information; cross-checking primary sources against external vulnerability databases (OSV, GHSA, CISA KEV); assessing impact and compatibility before implementation; tracking the work in GitHub Issues and PRs; implementation by Claude Code; independent read-only review by Codex, coordinated through herdr; staged delivery to Cloudflare Workers after my approval; recording security knowledge and response history in Obsidian; a release announcement on the company website; and syncing development and operating documents. AI handled implementation and review; scope, release approval, and the decision to ship were mine.

## Preview-deployment failure and recovery checks

PR #2 records a defect found on a deployed preview before production release. Visiting `/version.json` could pollute the cached `/` navigation response with JSON, while a failed installation could disturb the usable cache. Browser reproduction led to tighter navigation-cache writes and preservation of the active same-key cache during failed reinstallation.

Two regression tests failed on the old code. The change passed the then-current 90 tests, and Chrome checks covered offline use, update, rollback, and preservation of the old version after a failed update. This is preview-stage validation, not a claimed production outage. It demonstrates why local test success was supplemented with deployed-browser checks.

## Challenge → Solution

**Problem:** Security settings and vulnerability information for server-side technologies are published in technical language. Web agencies often need to explain to a client why a PHP, Node.js, Java, or Next.js update matters, and website managers at small businesses find it hard to judge whether an advisory affects them or how urgent it is.

**Solution:** Vulneramigo offers two checks that can be used on their own or combined into one report.

- **URL check (BETA, non-intrusive):** The user enters the URL of a site they manage or have permission to check, and Vulneramigo reviews its publicly visible settings: HTTPS and the HTTP-to-HTTPS redirect, HTTP security headers, and email / DNS settings (SPF, DMARC, MX, CAA). Results are grouped into confirmed items, recommended improvements, and items that could not be confirmed, with plain-language explanations and improvement hints.
- **Version check:** The user selects PHP, Node.js, Oracle Java SE, or Next.js and enters the version. Vulneramigo checks it against the advisories it includes (80 rules as of December 24, 2026, 35 of them for Next.js), based on official information, and shows related advisories, whether an update is needed, and where the official source can be found.

The scope is stated explicitly. The URL check is a simple review of publicly visible settings: it does not scan the inside of a site, does not identify PHP, Node.js, Java, or Next.js versions from a URL, and does not guarantee the security of the whole site. The version check covers only the advisories included in the tool and the versions the user enters; it does not cover every vulnerability. When the information is not enough to reach a conclusion, or official sources disagree, the report says so rather than presenting the result as safe.

**Who this solves it for:** Web agencies that maintain client websites, and the people responsible for websites at small and mid-sized businesses.

## Key Features

- Version check for four products — PHP, Node.js, Oracle Java SE, and Next.js — against included advisories based on official information
- URL-based security-settings check (BETA): HTTPS, security headers, DNS, and SPF / DMARC email settings, with confirmed / recommended / unconfirmed results
- A plain-language summary for the client's website manager, with technical details, official-source links, and points to confirm for the web agency, in the same report
- Browser printing and PDF saving, including URL-check results in the report
- Optional PDF appendix, "What your environment reveals when you access a site": shows what a browser and device can disclose when visiting a website. It is collected in the browser only when the user opts in, is not sent to a server or stored, and generates no tracking ID
- An additional notice that points users to Oracle's official Security Alert for CVE-2026-114820. It is separate from the diagnosis result and does not determine whether a specific environment is affected
- Japanese, English, and Spanish interface and reports
- An optional "Support the Developer" link next to the URL-check notice

## Data Handling

- **Version check:** runs mainly in the browser, so the entered versions are processed in the browser.
- **URL check:** the entered URL is sent to the app's diagnostic server (a Cloudflare Worker), which looks at the target site's and DNS's publicly available information. The app does not store URL-check results. Cloudflare may retain access logs and rate-limit information.
- Only sites that the user manages, or has permission to check, should be entered.

## Status

- **Development:** Released / maintained (BETA)
- **Release:** Publicly available at https://vulneramigo.nortelia.co.jp/
- **Latest update (2026-12-24):** Security update for PHP, Node.js, and Next.js, 62 → 80 rules (see above)
- **Previous update (2026-12-11):** Security update for PHP and Node.js, plus Next.js CVE metadata updates (see above)
- **Earlier update (2026-11-08):** Added Next.js to the version check, an additional notice based on Oracle's official Security Alert, and a "Support the Developer" link; refined the explanatory text on the check screen
- **Pending:** formal PHP 8.6 support and a permanent fix for the Windows PHP Brotli judgment
- **Under consideration (timing undecided):** More URL-check items, improved display of environment information, more efficient management of security-information updates

## Role

- Product planning and positioning as a client-communication tool
- Requirements definition, including the scope and wording of what the report does and does not claim
- Report and user-flow design for two audiences (website manager and web agency)
- Multilingual content design (Japanese / English / Spanish)
- Non-intrusive URL check design and implementation, with results grouped as confirmed / recommended / unconfirmed
- Browser-based PWA implementation
- Curation of the included advisory data from official vendor information
- Ongoing security operations: monitoring advisories, deciding what to include, approving releases, and announcing updates

## Stack

- React
- TypeScript
- Vite
- PWA (Service Worker)
- Cloudflare Workers (static assets and the URL-check server)
- Vitest

## What This Demonstrates

- Turning specialist technical information into a deliverable that supports client communication
- Designing for two audiences at once: non-technical decision makers and technical implementers
- Careful, non-absolute product language that makes the tool's scope clear
- Privacy-conscious design that distinguishes browser-only processing from what is sent to the server
- Separating observed, estimated, and unavailable data to make clear what can and cannot be concluded
- Multilingual product design for domestic and international users
- Running a security product after launch: advisory monitoring, source verification, independent review, staged release, and rollback readiness

---

[Portfolio](../README.md) · [日本語](../ja/projects/vulneramigo.md)
