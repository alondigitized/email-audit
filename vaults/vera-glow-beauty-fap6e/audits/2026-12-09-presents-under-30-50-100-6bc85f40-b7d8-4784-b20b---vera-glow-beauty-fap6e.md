---
slug: 2026-12-09-presents-under-30-50-100-6bc85f40-b7d8-4784-b20b---vera-glow-beauty-fap6e
type: email
date: 2026-12-09
persona: vera-glow-beauty-fap6e
score: "8/10"
sender: Drunk Elephant
subject: Presents under $30, $50, $100
tags: [email, score-8, sender/drunk-elephant]
---
# Presents under $30, $50, $100
**Score:** 8/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

## 1. Technical Summary
The main issues are a recipient email address passed in plaintext to a third-party tracking pixel, three social icons served over `http://`, and weak client-side CSS and accessibility settings. Links, headers and authentication couldn't be verified, and the HTML is truncated, so findings cover only the visible source and QA data.

## 2. Link & Tracking Issues
- **Recipient email in a pixel URL:** `https://drunkelephantus.everestengagement.com/ea/dKhpn7WOgU/?e=<recipient address>&c=us_de_broad…` sends the unhashed address to a third-party domain, where it can end up in server and proxy logs.
- **Links not verified:** QA skipped HTTP probes for 16 tracking or redirect links, so their destinations and status codes are unknown.

## 3. Rendering & Accessibility
- **Insecure images:** The Facebook, Instagram and TikTok icons load from `http://image.cheers.drunkelephant.com/lib/fe3211717064057c751c78/m/1/…` (`cc02d07d-….png`, `9b452915-….png`, `29f975e1-….png`). Some clients may block them or flag mixed content.
- **Zoom restricted:** The viewport tag sets `maximum-scale=1`, which can stop users from enlarging the email.
- **Global overrides:** `*{line-height:100%}` and `*{-webkit-text-size-adjust:none;-ms-text-size-adjust:none}` tighten all line spacing and disable automatic text resizing. The latter also conflicts with `body {-webkit-text-size-adjust:100%}`.
- **Invalid CSS comments:** `<!-- … -->` is used inside the `max-width: 600px` media query. This isn't CSS comment syntax, and the trailing `-->` is likely to invalidate the next rule, `*[class=vouchertext4]`. The duplicate `.vouchertext4` rule limits the impact.
- **Conflicting sizes:** `.fsname` sets `width:17px` with `max-width:12px` and `max-height:12px` for 17px text, which risks clipping where applied.
- **Missing language:** The `<html>` element has no `lang` attribute.
- **Pixel alt text:** `o.gif` and the Everest pixel have no `alt`. Use `alt=""` so screen readers skip them.
- **Font loading:** The Brown Bold, Light and Thin fonts depend on the third-party host `db.onlinewebfonts.com` and are referenced through `<link>`, `@import` and `@font-face`. This is redundant, and clients without web font support will use fallbacks.

## 4. Personalization & Merge Tokens
No unresolved merge tokens appear in the visible source. The truncated portion wasn't checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** Neither was found. The AgentMail relay may not have captured them, so this doesn't confirm the sender omitted them.
- **SPF, DKIM and DMARC:** Status is unknown because no `Authentication-Results` header was captured.
- **Body unsubscribe link and postal address:** These can't be verified from the truncated HTML.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
UTM parameters and landing pages couldn't be verified because the tracking links weren't followed. It's therefore unknown whether the "under $30, $50, $100" offers lead to matching price-filtered pages. The `mi_ecmp=us_de_broadcast_promotion_giftsbypriceres` value on the open pixel doesn't establish how clicks are tagged.

## 7. Recommendations
1. Replace the plaintext `e=` value with an opaque subscriber ID. A hashed email is a weaker alternative, since it can still be matched to a person.
2. Change the three social icon URLs to `https://`, after confirming the image host serves them that way.
3. Check the raw delivered message for both unsubscribe headers and the SPF, DKIM and DMARC results.
4. Click-test all 16 tracked links, confirming status codes, UTM parameters and price-tier landing pages.
5. Remove `maximum-scale=1` and the global text-size override, and add `lang="en"`.
6. Delete the HTML-style comments from the CSS and fix the `.fsname` size limits.
7. Add `alt=""` to both tracking pixels.
8. Load each web font once, preferably from a brand-controlled host, with explicit fallback fonts.
## Recent history

- [[2026-12-09-gift-3-is-here-ready-to-unwrap-70c3d3aa-0f4b-4d77-8ca2---vera-glow-beauty-fap6e]] — 8/10 (2026-12-09)
- [[2026-12-09-winter-essentials-spf-spf-spf-01m9drh1311956tvrc0cmn9c--vera-glow-beauty-fap6e]] — 7/10 (2026-12-09)
- [[2026-12-08-bestie-see-what-s-new-from-camo-ed-48-09032-63d381b6-i-0--vera-glow-beauty-fap6e]] — 8/10 (2026-12-08)

