---
slug: 2026-12-10-up-to-35-off-shop-the-great-holiday-gift-sale
type: email
date: 2026-12-10
persona: ceci-chrome-cb2-fap6e
score: "5/10"
sender: Crate & Barrel SALE
subject: Up to 35% off! Shop The Great Holiday & Gift Sale 🎁
tags: [email, score-5, sender/crate-barrel-sale]
---
# Up to 35% off! Shop The Great Holiday & Gift Sale 🎁
**Score:** 5/10 · **Type:** Email audit · **2026-12-10**
## Full review
## Technical Audit

## Technical Summary
The main confirmed problems are widespread missing `alt` text, a URL-heavy plain-text part, and CSS that limits text scaling and risks overflow on narrow screens. Link destinations, UTMs, footer compliance and email authentication could not be verified from the truncated source and relay data.

## Link & Tracking Issues
- **Links not validated:** 168 click-redirect links were skipped by the HTTP probe, so their status and destinations are unknown.
- **Plain-text part is mostly URLs:** 32,940 of 41,890 characters (about 79%) are URLs. This hurts plain-text readability and may affect deliverability.
- **Third-party recipient tracking:** five pixels call `https://sr.rlcdn.com/448796.gif?s=56aaa278…cfd8&n=1` through `n=5`. The `s` value is a 64-character identifier matching the visible part of the `mi_u` value on `mi.crateandbarrel.com` pixels, so it is shared with a third-party domain. Check that this is covered by consent and privacy disclosures.

## Rendering & Accessibility
- **Missing `alt` text:** QA lists 100 images, including many content JPGs and GIFs under `image.mail.crateandbarrel.com/lib/fe9013727564027a7c/m/1/`. With images blocked or a screen reader on, their content may be lost. Tracking pixels in the list should have `alt=""`.
- **Zoom restricted:** the viewport sets `maximum-scale=1`.
- **Text scaling disabled:** `*{-webkit-text-size-adjust:none; -ms-text-size-adjust:none; …}` conflicts with the later `body` rules that set `100%`.
- **Tight global line height:** `line-height: 100%` is applied to `*`, which can crowd wrapped text wherever it isn't overridden.
- **Fixed mobile widths:** under `max-width:460px`, `.mobile` is forced to `460px` and `.showmobile` to `414px`. Elements using these classes can overflow on 375–430px screens (`.showmobile` on those under 414px).
- **Conflicting image caps:** `min-width:768px` sets `img {max-width:600px}`, but the later `min-width:640px` rule sets `640px` and also matches. The 600px cap never applies.
- **Template leftovers:** the source contains `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->` (including the typo) and duplicate `format-detection` and charset meta tags. These are cleanup items.

## Personalization & Merge Tokens
No issues found. No unresolved merge tokens appear in the available source or QA data.

## Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** neither was found. The AgentMail relay may not capture them, so this does not prove they were not sent. Confirm in the raw message, as one-click unsubscribe matters for Gmail and Yahoo bulk-sender requirements.
- **Authentication:** no `Authentication-Results` header was captured, so SPF, DKIM and DMARC results are unknown.
- **Footer:** the visible unsubscribe link and postal address could not be checked because the source is truncated.

## Email-to-Site Continuity (UTM params, landing page alignment)
Not assessed. The redirect links were not followed, so there is no evidence on UTM parameters or landing page alignment.

## Recommendations
1. Add descriptive `alt` text to content and linked images, and `alt=""` to pixels and spacers.
2. Verify both unsubscribe headers and SPF/DKIM/DMARC in the original delivered message.
3. Remove `maximum-scale=1` and `text-size-adjust:none`, and scope `line-height:100%` to the elements that need it.
4. Replace the fixed `460px` and `414px` mobile widths with `width:100%` plus a `max-width`, then test at 375px and 390px.
5. Shorten or reduce the URLs in the plain-text part and write it as readable copy.
6. Follow the redirects in a safe test profile to check status codes, UTMs and landing pages.
7. Check the full HTML size against Gmail's roughly 102 KB clipping limit. It wasn't measured here, but the link and image volume makes it worth testing.
8. Confirm that the Scene7 asset named `…Metra_Holiday_Train_video` renders as an image, or has a static fallback, in Gmail and Outlook.
## Recent history

- [[2026-08-19-color-palettes-that-just-feel-goop]] — 5/10 (2026-08-19)
- [[2026-08-19-the-design-desk-zanna-roberts-rassi-s-twin-room-makeovers]] — 6/10 (2026-08-19)
- [[2026-08-19-new-fall-2026-inspired-by-the-english-countryside]] — 7/10 (2026-08-19)

