---
slug: 2026-12-01-hurry-25-bras-slippers-end-tonight
type: email
date: 2026-12-01
persona: lacey-belle-vs-fap6e
score: "7/10"
sender: "Victoria's Secret Cyber Monday"
subject: Hurry—$25 Bras & Slippers End TONIGHT
tags: [email, score-7, sender/victoria-s-secret-cyber-monday]
---
# Hurry—$25 Bras & Slippers End TONIGHT
**Score:** 7/10 · **Type:** Email audit · **2026-12-01**
## Full review
## Technical Audit

# Technical Audit: Victoria's Secret "Hurry—$25 Bras & Slippers End TONIGHT"

The source is truncated, so the footer, unsubscribe link and physical address could not be inspected. Findings below are limited to what the HTML excerpt and the QA data confirm.

## 1. Technical Summary
The email is a Salesforce Marketing Cloud (ExactTarget) send with a malformed `<head>`, 10 insecure third-party Dotomi sync pixels, and several images without alt text. Authentication and unsubscribe headers could not be verified because the relay did not capture them.

## 2. Link & Tracking Issues
- **66 tracking links were not probed.** They are on click-redirect domains such as `click.e1.victoriassecret.com`, so destination health is unverified. This is a QA coverage gap, not a confirmed defect.
- **Ten Dotomi cookie-sync pixels load over plain `http://`.** They are `http://ads.dotomi.com/cookieredir/2482/pub1.php` through `pub10.php`, plus `http://login.dotomi.com/ucm/UCMController?dtm_com=2&dtm_cid=2482...`.
  - Mail clients that block mixed content may drop them.
  - Each pixel URL carries the SHA-256 email hash (`a4edea106b33…`) in the query string, in cleartext.
- The open pixel is `https://click.e1.victoriassecret.com/open.aspx?qs=…&d=70267&bmt=0`. It is well formed, with `width="1" height="1" alt=""`.

## 3. Rendering & Accessibility
- **Missing alt text on 11 images:**
  - The 10 Dotomi pixels, which are tracking images, so low impact.
  - Content image `…/m/179/5bcec3ac-502d-4d8f-b48c-0a3d20e6e3c2.png`, which is a real accessibility gap.
- **Invalid document structure.** A `<table class="stylingblock-content-wrapper">` containing a `<script type="application/ld+json">` sits inside `<head>`, before the `<meta>` tags. Browsers and clients will hoist or reorder it, and the `<meta viewport>` and `<meta charset>` may be misparsed.
- **Empty title in the body.** `<title style="display:none…"></title>` appears inside `<body>` and has no content.
- **Zoom disabled.** `<meta name="viewport" … maximum-scale=1, user-scalable=0>` blocks pinch-zoom, which fails WCAG 1.4.4.
- **Invalid CSS selectors.** `ReadMsgBody{…}` is missing its leading dot, and `min-width{width:auto!important;}` is not a valid selector. Both rules are ignored.
- **Legacy doctype with an old table layout.** The doctype is HTML 4.01 Transitional. The outer layout tables lack `role="presentation"`, though the stylingblock wrappers have it.
- **Possible mobile layout clash.** `table{max-width:600px!important}` is set globally, alongside `.container{width:100%!important}` at ≤480px. Check this in a real render.

## 4. Personalization & Merge Tokens
- No unresolved merge tokens (`%%…%%`, `{{…}}`) are visible in the excerpt.
- Hashed identifiers are in the URLs: `dtm_email_hash`, `customerID` and `mi_u=200492586522`. The values are populated, so personalization resolved. They do expose a stable per-recipient ID to every downstream domain.

## 5. Compliance
- **List-Unsubscribe and List-Unsubscribe-Post (RFC 8058) were not found.** The QA tool notes the AgentMail relay may strip them. This is unconfirmed, not a verified violation.
- **Authentication-Results is absent**, so SPF, DKIM and DMARC status is unknown. The tool attributes this to the relay.
- The visible unsubscribe link and postal address are in the truncated footer and could not be verified.

## 6. Email-to-Site Continuity
- The JSON-LD `PromotionCard` URL is `https://www.victoriassecret.com/us/vs/bras?cm_mmc=di-_-113026545-_-VSD_VSL_20261130_VS_6579_FULLFLE-_&d_cellid=113026545&mi_ecmp=20261130_VS_6579_FULLFLE…`.
  - **Tracking parameters are consistent.** Campaign ID `20261130_VS_6579_FULLFLE` is the same across `cm_mmc`, `mi_ecmp` and `dtmc_email_category`.
  - **No `utm_*` parameters.** It uses the proprietary `cm_mmc` (Coremetrics) and `mi_*` (Marin) schemes, which may be invisible to GA-based attribution.
  - **The landing page is a generic category page.** `/us/vs/bras` was not checked against the "$25 bras & slippers" offer. Slippers are not covered by this URL.
- The PromotionCard schema is only honored by Gmail for registered senders. Elsewhere it is inert.

## 7. Recommendations
1. Move the JSON-LD block and wrapper table out of `<head>` into `<body>`, and put the `<meta>` tags first.
2. Switch the Dotomi pixels to `https://` or drop them. Consolidate the 10 sync calls if possible.
3. Add meaningful alt text to `5bcec3ac-…png`. Add `alt=""` to the tracking pixels.
4. Remove `maximum-scale=1, user-scalable=0` from the viewport meta.
5. Fix the invalid CSS selectors (`.ReadMsgBody`, remove `min-width{}`) and remove the empty `<title>` in the body.
6. Re-run QA against the raw `.eml` to confirm List-Unsubscribe, List-Unsubscribe-Post and DKIM/SPF/DMARC.
7. Probe a sample of the 66 tracked links through redirect resolution to confirm the landing destinations (including slippers) and that the campaign parameters survive.
8. Check the full HTML for the visible unsubscribe link and the physical address.
## Recent history

- [[2026-08-19-last-day-25-off-when-you-spend-75]] — 6/10 (2026-08-19)
- [[2026-08-18-final-hours-40-off-extra-10-off-for-members]] — 7/10 (2026-08-18)
- [[2026-08-18-40-off-extra-10-off-for-members]] — 6/10 (2026-08-18)

