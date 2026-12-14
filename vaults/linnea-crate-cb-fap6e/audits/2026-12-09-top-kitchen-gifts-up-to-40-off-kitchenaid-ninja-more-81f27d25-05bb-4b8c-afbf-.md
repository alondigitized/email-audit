---
slug: 2026-12-09-top-kitchen-gifts-up-to-40-off-kitchenaid-ninja-more-81f27d25-05bb-4b8c-afbf-
type: email
date: 2026-12-09
persona: linnea-crate-cb-fap6e
score: "6/10"
sender: Crate & Barrel SALE
subject: Top kitchen gifts. Up to 40% off. Kitchenaid, Ninja & more →
tags: [email, score-6, sender/crate-barrel-sale]
---
# Top kitchen gifts. Up to 40% off. Kitchenaid, Ninja & more →
**Score:** 6/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

## 1. Technical Summary
No confirmed blocking defects, but most images lack alt text, and the CSS has mobile sizing and zoom problems. Link destinations, UTM parameters, the unsubscribe footer and authentication couldn't be verified, so this is not a clean pass on those.

## 2. Link & Tracking Issues
- **Links not verified:** 86 tracking links were skipped by the HTTP probe, so their status and final destinations are unknown.
- **Recipient identifier sent to a third party:** five pixels, `https://sr.rlcdn.com/448796.gif?s=dbe8da71…&n=1` through `n=5`, pass a per-recipient value to an outside domain. It appears to match the `mi_u` value on `mi.crateandbarrel.com` images. Confirm that this sharing is intended and covered by the privacy disclosures.

## 3. Rendering & Accessibility
- **Missing alt text:** QA flags 44 images.
  - 30 are on `image.mail.crateandbarrel.com/lib/…`, including two GIFs (`33c6dfc6-….gif`, `61581a40-….gif`).
  - 7 are per-recipient images under `mi.crateandbarrel.com/p/rp/…`.
  - 7 appear to be tracking pixels (`sr.rlcdn.com`, `/o.gif`, `dv.crateandbarrel.com/o/…`). These should have `alt=""`.
- **Zoom restricted:** the viewport tag sets `maximum-scale=1`, which can block pinch-zoom in clients that honor it.
- **Possible mobile overflow:** at `max-width:460px`, `.mobile` is forced to `width:460px` and `.showmobile` to `width:414px`. Elements using these classes would be wider than a 375–390px screen.
- **Tight global line height:** `*{line-height:100%; -webkit-text-size-adjust:none}` can cramp wrapped text and limit text scaling.
- **Overridden image rule:** the `min-width:640px` query (`img {max-width:640px}`) follows the `min-width:768px` query (`max-width:600px`). The 600px cap therefore never applies.
- **Leftover template code:** `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->`, typo included, shipped in the production HTML.
- **Redundant declarations:** charset is declared twice and `format-detection` four times.

## 4. Personalization & Merge Tokens
No unrendered merge tokens found in the visible source. The source is truncated, so the rest of the email wasn't checked.

## 5. Compliance
- **`List-Unsubscribe`:** not found in the captured headers. The AgentMail relay may not preserve it.
- **`List-Unsubscribe-Post` (RFC 8058):** not found, so one-click unsubscribe is unconfirmed.
- **`Authentication-Results`:** not found, so SPF and DKIM status are unknown. DMARC wasn't verified either.
- **CAN-SPAM footer:** the unsubscribe link and postal address can't be assessed from the truncated HTML.

## 6. Email-to-Site Continuity
Not assessed. The tracking redirects weren't followed, so there is no evidence on UTM parameters or landing page alignment.

## 7. Recommendations
1. Add descriptive `alt` text to content and linked images, and `alt=""` to pixels and spacers.
2. Check the original message at the receiving mailbox for `List-Unsubscribe`, `List-Unsubscribe-Post` and `Authentication-Results`.
3. Replace the fixed 460px and 414px mobile widths with `width:100%` and a suitable `max-width`, then test at 375px.
4. Remove `maximum-scale=1` and scope `line-height` to specific elements instead of `*`.
5. Review the `sr.rlcdn.com` identifier sharing with whoever owns privacy.
6. Follow the tracked links in a safe test environment to check destinations and UTM parameters.
7. Clean up the template placeholder, duplicate meta tags and overridden media query.
## Recent history

- [[2026-08-19-can-t-figure-it-out-let-our-designers-help-for-free]] — 5/10 (2026-08-19)
- [[2026-08-19-the-ultimate-bedroom-makeover-inspo]] — 7/10 (2026-08-19)
- [[2026-08-18-bestselling-sofas-made-even-more-beautiful]] — 6/10 (2026-08-18)

