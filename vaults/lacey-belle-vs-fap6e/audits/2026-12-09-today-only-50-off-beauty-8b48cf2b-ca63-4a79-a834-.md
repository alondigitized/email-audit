---
slug: 2026-12-09-today-only-50-off-beauty-8b48cf2b-ca63-4a79-a834-
type: email
date: 2026-12-09
persona: lacey-belle-vs-fap6e
score: "8/10"
sender: "Victoria's Secret"
subject: "Today Only: 50% Off Beauty"
tags: [email, score-8, sender/victoria-s-secret]
---
# Today Only: 50% Off Beauty
**Score:** 8/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

## 1. Technical Summary

The main problem is a set of third-party Dotomi pixels that send a recipient identifier over plain HTTP. There are also accessibility and markup defects, while authentication, one-click unsubscribe and link destinations could not be verified from the data provided.

## 2. Link & Tracking Issues

- **Cleartext tracking requests:** `http://ads.dotomi.com/cookieredir/2482/pub1.php` through `pub10.php` load over HTTP. Each query string contains a 64-character hex value (`?a4edea106…aafc6fe=1`) that matches the `dtm_email_hash` in the JSON-LD URL. Any client or proxy fetching these sends that identifier unencrypted.
- **Additional HTTP pixel:** `http://login.dotomi.com/ucm/UCMController?dtm_com=2&dtm_cid=2482…` is also non-HTTPS.
- **Delivery risk:** Clients may block or proxy these images, which can undermine Dotomi cookie syncing and measurement.
- **Link health not verified:** 51 tracking or redirect links were skipped by the HTTP probe, so their status and final destinations are unknown.

## 3. Rendering & Accessibility

- **Zoom disabled:** The viewport tag sets `maximum-scale=1, user-scalable=0`, which can prevent users from enlarging text where the client honors it (WCAG 1.4.4).
- **Missing `alt` attributes:**
  - The Dotomi pixels (`UCMController`, `pub1.php`–`pub10.php`) need `alt=""` so screen readers skip them.
  - `…/m/179/5bcec3ac-502d-4d8f-b48c-0a3d20e6e3c2.png` needs descriptive text if it carries content, or `alt=""` if decorative.
- **Invalid document structure:**
  - A `<table>` wrapping the JSON-LD `<script>` sits inside `<head>`, ahead of the viewport and charset tags. HTML parsers will close the head early when they reach it.
  - A `<title>` appears inside a body `<td>`, and it is empty.
- **Ineffective CSS:**
  - `min-width{width:auto!important;}` targets a nonexistent `<min-width>` element.
  - `max-height:auto !important` is not a valid value and will be ignored.

## 4. Personalization & Merge Tokens

No unrendered merge tokens appear in the visible source, and the identifiers in the JSON-LD URL are populated. The HTML is truncated, so the rest of the message was not checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)

- **Unsubscribe headers:** `List-Unsubscribe` and `List-Unsubscribe-Post` (RFC 8058) were not found. The AgentMail relay may not capture them, so this does not show they were absent from the original message.
- **Authentication:** No `Authentication-Results` header was captured, so SPF, DKIM and DMARC status is unknown.
- **Footer requirements:** The body unsubscribe link and physical postal address fall outside the truncated source and could not be verified.
- **Third-party data sharing:** The hashed identifier sent to Dotomi is still a persistent recipient identifier. Confirm that the privacy disclosures and opt-out handling cover it.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)

- **Possible landing page mismatch:** The subject is "Today Only: 50% Off Beauty", but the JSON-LD `PromotionCard` URL points to `/us/vs/giftguide/shop-all`, a general gift guide path. The page itself was not loaded, so confirm whether it shows the beauty offer.
- **Tracking parameters:** The URL has no `utm_*` parameters but does carry `cm_mmc`, `d_cellid`, `mi_u` and `mi_ecmp`. This is not a defect if the site's analytics reads that scheme.
- **Identifiers in the URL:** `dtm_email_hash` and `customerID` are passed in the query string, where they can be recorded in logs and analytics tools.

## 7. Recommendations

1. Move all Dotomi pixels to HTTPS, or remove any that do not support it.
2. Review why the recipient hash goes to 11 Dotomi requests, and reduce both the requests and the identifiers where possible.
3. Check the promotion card destination and point it to the beauty sale page if the gift guide does not feature the offer.
4. Remove `maximum-scale=1, user-scalable=0` from the viewport tag.
5. Add `alt=""` to tracking pixels and appropriate `alt` text to the `5bcec3ac…png` image.
6. Move the JSON-LD `<script>` directly into `<head>` without the table wrapper, and remove the empty body `<title>`.
7. Fix or delete the two invalid CSS rules.
8. Verify the unsubscribe and authentication headers against the raw message at the receiving mailbox.
## Recent history

- [[2026-08-19-last-day-25-off-when-you-spend-75]] — 6/10 (2026-08-19)
- [[2026-08-18-final-hours-40-off-extra-10-off-for-members]] — 7/10 (2026-08-18)
- [[2026-08-18-40-off-extra-10-off-for-members]] — 6/10 (2026-08-18)

