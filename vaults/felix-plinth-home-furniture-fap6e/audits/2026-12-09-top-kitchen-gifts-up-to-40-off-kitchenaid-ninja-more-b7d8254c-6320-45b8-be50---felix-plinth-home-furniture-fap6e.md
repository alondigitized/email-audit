---
slug: 2026-12-09-top-kitchen-gifts-up-to-40-off-kitchenaid-ninja-more-b7d8254c-6320-45b8-be50---felix-plinth-home-furniture-fap6e
type: email
date: 2026-12-09
persona: felix-plinth-home-furniture-fap6e
score: "8/10"
sender: Crate & Barrel SALE
subject: Top kitchen gifts. Up to 40% off. Kitchenaid, Ninja & more →
tags: [email, score-8, sender/crate-barrel-sale]
---
# Top kitchen gifts. Up to 40% off. Kitchenaid, Ninja & more →
**Score:** 8/10 · **Type:** Email audit · **2026-12-09**
## Executive summary

- **Notes for your data, outside the review:**
- **Preview text:** none was supplied and the screenshot can't show it, so section 9 and the two preview criteria in section 6 may understate the real email.
- **Possible duplicate:** the brand history already lists this same subject on 12/09, scored 8.00/10. Check that it isn't counted twice in your aggregates.

## Full review
**Notes for your data, outside the review:**
- **Preview text:** none was supplied and the screenshot can't show it, so section 9 and the two preview criteria in section 6 may understate the real email.
- **Possible duplicate:** the brand history already lists this same subject on 12/09, scored 8.00/10. Check that it isn't counted twice in your aggregates.

---

## Technical Audit

## 1. Technical Summary
The main confirmed problems are missing image alt text, zoom and text-resizing restrictions, and third-party tracking pixels that carry a recipient-level identifier. Link destinations, unsubscribe headers and authentication results could not be verified from the data provided.

## 2. Link & Tracking Issues
- **Third-party identifier sharing:** five pixels call `https://sr.rlcdn.com/448796.gif?s=56aaa278…&n=1` through `n=5` (a LiveRamp domain). The `s=` value appears to match the `mi_u=` value on `mi.crateandbarrel.com`, so a persistent recipient identifier is passed to a third party. Confirm this is covered by the privacy notice and opt-out handling.
- **Multiple tracking endpoints:** beyond the LiveRamp pixels, the email loads `mi.crateandbarrel.com/p/up/50c75a732e99b42a/o.gif`, `dv.crateandbarrel.com/o/700677df-…` and seven `mi.crateandbarrel.com/p/rp/*.png` images carrying `mi_u=`.
- **Links not tested:** QA skipped all 86 tracking/redirect links, so their status and final destinations are unknown.

## 3. Rendering & Accessibility
- **Missing alt text:** QA flagged at least 44 images.
  - These include 30 under `image.mail.crateandbarrel.com/lib/fe9013727564027a7c/`, such as `bbf6f9d4-….png` and `33c6dfc6-….gif`.
  - With images blocked or a screen reader on, any offer or link label carried only by these images is lost.
  - Tracking pixels among the flagged images should use `alt=""`.
- **Zoom restricted:** the viewport meta sets `maximum-scale=1`, which can prevent pinch-zoom in clients that honor it.
- **Text resizing disabled:** `*{-webkit-text-size-adjust:none}` and `html{-webkit-text-size-adjust:none}` conflict with the `100%` values set on `body`.
- **Global line height:** `*{line-height:100%}` gives tight leading wherever inline styles do not override it.
- **Possible mobile overflow:** inside `@media (max-width:460px)`, `.mobile` is forced to `width:460px` and `.showmobile` to `414px`. Elements using these classes could overflow on 375–390px screens; test those widths.
- **Dead CSS:** the `min-width:640px` rule (`img {max-width:640px}`) follows the `min-width:768px` rule, so the 600px desktop cap never applies.
- **Minor code hygiene:**
  - A template placeholder remains in production: `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->`.
  - `<title>Crate & Barrel</title>` has an unescaped `&`.
  - The Outlook classes for Georgia and Times New Roman fall back to `sans-serif` instead of `serif`.

## 4. Personalization & Merge Tokens
No issues found in the supplied HTML. It is truncated before most of the body, so unresolved tokens there cannot be ruled out.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe`:** not found. QA notes the AgentMail relay may not capture it, so this does not show the sender omitted it.
- **`List-Unsubscribe-Post` (RFC 8058):** not found, so one-click unsubscribe is unconfirmed.
- **`Authentication-Results`:** not found, so SPF and DKIM status are unknown. DMARC alignment was also not verified.
- **Footer requirements:** the unsubscribe link and physical postal address could not be checked in the truncated HTML.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
Not assessed. With the tracking links unresolved, there is no evidence on UTM parameters or whether landing pages match the "up to 40% off" subject line.

## 7. Recommendations
1. Add descriptive `alt` text to content and linked images, and `alt=""` to spacers and pixels.
2. Remove `maximum-scale=1` and the `text-size-adjust:none` rules.
3. Review the five LiveRamp pixel calls: confirm each is needed, and check consent and opt-out suppression.
4. Test at 375px and 390px, and make the fixed `.mobile` and `.showmobile` widths fluid if they overflow.
5. Check the raw message at a seed inbox for `List-Unsubscribe`, `List-Unsubscribe-Post`, SPF, DKIM and DMARC results.
6. Resolve a sample of the 86 tracking links to verify status codes, UTM parameters and landing pages.
7. Remove the template placeholder, escape the title ampersand and fix the CSS font fallbacks and dead image rule.
## Recent history

- [[2026-12-09-top-kitchen-gifts-up-to-40-off-kitchenaid-ninja-more-81f27d25-05bb-4b8c-afbf---felix-plinth-home-furniture-fap6e]] — 8/10 (2026-12-09)
- [[2026-12-09-introducing-our-four-sixes-ranch-collection-d5c2db6d-8205-4bbc-a4b6---felix-plinth-home-furniture-fap6e]] — 8/10 (2026-12-09)
- [[2026-12-09-pergolas-for-less--felix-plinth-home-furniture-fap6e]] — 5/10 (2026-12-09)

