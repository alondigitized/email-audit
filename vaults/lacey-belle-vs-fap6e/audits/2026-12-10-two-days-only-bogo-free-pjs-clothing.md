---
slug: 2026-12-10-two-days-only-bogo-free-pjs-clothing
type: email
date: 2026-12-10
persona: lacey-belle-vs-fap6e
score: "8/10"
sender: "Victoria's Secret"
subject: "Two Days Only: BOGO FREE PJs & Clothing"
tags: [email, score-8, sender/victoria-s-secret]
---
# Two Days Only: BOGO FREE PJs & Clothing
**Score:** 8/10 · **Type:** Email audit · **2026-12-10**
## Full review
## Technical Audit

## 1. Technical Summary
The main technical risk is 11 third-party Dotomi tracking images loaded over plain HTTP, at least 10 of them carrying a hashed email identifier. The source also has malformed document structure and accessibility defects, while unsubscribe headers and authentication status could not be verified from the captured data.

## 2. Link & Tracking Issues
- **Insecure tracking requests:** `http://login.dotomi.com/ucm/UCMController?...` and `http://ads.dotomi.com/cookieredir/2482/pub1.php` through `pub10.php` use HTTP. Clients may block them, and any that load send their query strings unencrypted.
- **Email hash exposed:** The `pub*.php` URLs carry `?a4edea10…=1`, which is `a` followed by the same value as `dtm_email_hash` in the landing URL. A hashed email is still a persistent identifier.
- **Identifiers in structured data:** The JSON-LD `PromotionCard.url` includes `dtm_email_hash`, `mi_u=200492586522` and `customerID=43cece97…`.
- **Link health not verified:** 51 tracking and redirect links were skipped by the HTTP probe, so their destinations and status codes are unknown.

## 3. Rendering & Accessibility
- **Malformed `<head>`:** A `<table>` wraps the JSON-LD script before the `<meta>` and `<style>` tags. HTML parsers will end the head at that table and move what follows into the body, which may affect style handling or Gmail annotation parsing.
- **Misplaced, empty title:** `<title style="display: none; ..."></title>` sits inside a body table cell and has no text.
- **Zoom disabled:** The viewport sets `maximum-scale=1, user-scalable=0`, which restricts zoom in clients that honor it.
- **Missing alt text:**
  - Image `.../m/179/5bcec3ac-502d-4d8f-b48c-0a3d20e6e3c2.png` has no alt text.
  - The Dotomi images also lack it. If they are tracking pixels, they should have `alt=""`.
- **Invalid CSS:**
  - `min-width{width:auto!important;}` targets a nonexistent `<min-width>` element.
  - `max-height:auto !important` is not a valid value and will be ignored.

## 4. Personalization & Merge Tokens
No unresolved merge tokens found in the visible source. The HTML is truncated, so the rest of the email was not checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe`:** Not found. The AgentMail relay may not capture it, so this does not show the sender omitted it.
- **`List-Unsubscribe-Post` (RFC 8058):** Not found, so one-click unsubscribe support is unconfirmed.
- **`Authentication-Results`:** Not found, so SPF, DKIM and DMARC status are unknown.
- **Unsubscribe link and postal address:** These cannot be assessed from the truncated HTML.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
- **Campaign parameters:** The visible landing URL uses `cm_mmc`, `d_cellid` and `mi_ecmp=20261210_VS_6626_FULLFIL`, with no `utm_*` parameters. This is only a problem if the destination analytics relies on UTMs.
- **Landing page to verify:** The subject promotes "BOGO FREE PJs & Clothing", but `PromotionCard.url` points to `/us/vs/giftguide/cozy`. The page was not checked, so confirm that it shows the offer.

## 7. Recommendations
1. Move all Dotomi requests to HTTPS, or remove any endpoint that does not support it.
2. Review whether the email hash and `customerID` need to be shared in pixel URLs and JSON-LD, and minimize them where possible.
3. Move the JSON-LD into a valid `<head>` without table wrappers, and remove the nested `<title>`.
4. Add descriptive alt text to content images and `alt=""` to tracking pixels.
5. Remove `maximum-scale=1, user-scalable=0` and fix the invalid CSS.
6. Check the raw delivered message for `List-Unsubscribe`, `List-Unsubscribe-Post` and `Authentication-Results`.
7. Test the `PromotionCard` landing URL and tracked CTAs to confirm they reach the BOGO offer.

*Subscriber identifiers are shortened in this report where marked with "…".*
## Recent history

- [[2026-08-19-last-day-25-off-when-you-spend-75]] — 6/10 (2026-08-19)
- [[2026-08-18-final-hours-40-off-extra-10-off-for-members]] — 7/10 (2026-08-18)
- [[2026-08-18-40-off-extra-10-off-for-members]] — 6/10 (2026-08-18)

