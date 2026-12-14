---
slug: 2026-12-09-deal-of-the-day-30-soft-fleece-13139648-2ac6-4c82-99ce-
type: email
date: 2026-12-09
persona: lacey-belle-vs-fap6e
score: "7/10"
sender: PINK
subject: Deal of the Day 🧸 $30 Soft Fleece
tags: [email, score-7, sender/pink]
---
# Deal of the Day 🧸 $30 Soft Fleece
**Score:** 7/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

## 1. Technical Summary
The main problem is that the recipient's email hash is sent to a third-party ad domain over unencrypted HTTP, and the markup also has head-structure, CSS and accessibility defects. Unsubscribe and authentication status could not be verified from the data captured.

## 2. Link & Tracking Issues
- **Email hash exposed over HTTP:** `http://ads.dotomi.com/cookieredir/2482/pub1.php` through `pub10.php` carry `a4edea106b…aafc6fe=1`, which is `a` followed by the same value as `dtm_email_hash`. A stable email hash is still a persistent identifier.
- **Other HTTP pixels:**
  - `http://mi.victoriassecret.com/p/up/bc3d99b3ec2e075f/o.gif` includes `mi_u=200492586522`.
  - `http://login.dotomi.com/ucm/UCMController?dtm_com=2&dtm_cid=2482…` is also unencrypted.
- **Identifiers in destination URLs:** The JSON-LD `url` values include `dtm_email_hash`, `customerID`, `mi_u` and `d_cellid`. These can end up in site logs, analytics tools and forwarded links.
- **Links not tested:** 52 tracking or redirect links were skipped by the HTTP probe, so their destinations and status codes are unverified.

## 3. Rendering & Accessibility
- **Invalid `<head>`:** A `<table>` wrapping the JSON-LD script appears before the viewport and charset `<meta>` tags. HTML parsers will close the head at the table and move what follows into the body.
- **Zoom disabled:** The viewport sets `maximum-scale=1, user-scalable=0`, which conflicts with WCAG 1.4.4 in clients that honor it.
- **Broken CSS selectors:** `ReadMsgBody{…}` and `min-width{…}` are missing the leading `.`, so they will not match the intended classes.
- **Missing `alt`:**
  - QA flags the third-party pixels and `o.gif`. These should use `alt=""`.
  - It also flags `…/m/179/5bcec3ac-502d-4d8f-b48c-0a3d20e6e3c2.png`. If this image carries content, it needs descriptive text.
- **Outlook text contrast:** The MSO block sets `color:#808080`. On white this is about 3.9:1, below 4.5:1 for normal text, wherever inline styles don't override it.

## 4. Personalization & Merge Tokens
No unresolved merge tokens were found in the visible source. The HTML is truncated, so the rest of the body was not checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** Neither was found. The AgentMail relay may not capture them, so this does not show that the sender omitted them.
- **`Authentication-Results`:** Not found, so SPF, DKIM and DMARC status is unknown.
- **Footer unsubscribe link and postal address:** These fall outside the visible HTML and could not be verified.

## 6. Email-to-Site Continuity
- **Tracking parameters:** The JSON-LD URLs use `cm_mmc=…VSD_VSL_20261209_PK_6622_FILEBAL…` and `mi_ecmp=20261209_PK_6622_FILEBAL`, with no `utm_*` parameters. This is not a defect if site analytics reads `cm_mmc`.
- **Promotion cards:** All three use different images but the same `/us/pink/tops-and-bottoms/apparel-offer` URL.
- **Landing page:** It was not fetched, so its match with the "$30 Soft Fleece" offer is unverified.

## 7. Recommendations
1. Remove the email hash from the `dotomi.com` pixel URLs, or confirm that consent and privacy disclosures cover this sharing. Move every pixel to HTTPS.
2. Reduce the personal identifiers passed in landing page URLs.
3. Move the JSON-LD script directly into `<head>` without the table wrapper, keeping the `<meta>` tags first.
4. Remove `maximum-scale=1, user-scalable=0`.
5. Fix the two CSS selectors, add the missing `alt` attributes and darken the Outlook text color.
6. Check the raw message headers at a direct mailbox to confirm one-click unsubscribe (RFC 8058) and SPF, DKIM and DMARC results.
## Recent history

- [[2026-08-19-last-day-25-off-when-you-spend-75]] — 6/10 (2026-08-19)
- [[2026-08-18-final-hours-40-off-extra-10-off-for-members]] — 7/10 (2026-08-18)
- [[2026-08-18-40-off-extra-10-off-for-members]] — 6/10 (2026-08-18)

