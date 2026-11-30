---
slug: 2026-11-30-today-only-new-cyber-monday-deals
type: email
date: 2026-11-30
persona: linnea-crate-cb-fap6e
score: "7/10"
sender: Crate & Barrel Kids CYBER MONDAY
subject: "TODAY ONLY: NEW Cyber Monday deals!"
tags: [email, score-7, sender/crate-barrel-kids-cyber-monday]
---
# TODAY ONLY: NEW Cyber Monday deals!
**Score:** 7/10 · **Type:** Email audit · **2026-11-30**
## Full review
## Technical Audit

## 1. Technical Summary
The email is table-based, has `lang="en"` and an XHTML doctype, and renders with the usual MSO/Outlook fallbacks. The main confirmed problems are 32 images with missing alt text, a viewport tag that blocks zoom, and the fact that the compliance headers and all 71 click destinations couldn't be verified. The QA run scored 57% with 0 errors and 3 warnings.

## 2. Link & Tracking Issues
- **71 tracking links were not probed.** QA skipped them as click-redirect domains. Destination status, redirect chains and UTM presence are unverified.
- **Third-party pixels.** Five `https://sr.rlcdn.com/448796.gif?s=dbe8da71…f5a8&n=1` to `n=5` requests are LiveRamp-domain pixels. They fire five times with an incrementing `n`.
- **Open/analytics pixels.** `https://mi.crateandbarrel.com/p/up/50c75a732e99b42a/o.gif?mi_u=dbe8da71…` and `https://dv.crateandbarrel.com/o/9cf5f370-…?mi_cid=…&mi_mid=…`. The `mi_u` value matches the `s=` value in the rlcdn pixels, so a stable 64-hex subscriber identifier appears to be exposed in image URLs. It is probably a hashed address, but that can't be confirmed from the source.
- The HTML was truncated, so I can't confirm whether other links are malformed.

## 3. Rendering & Accessibility
- **Missing alt text on 32 images.** The QA output may itself be truncated. The list breaks down as:
  - About 24 content images on `image.mail.crateandbarrel.com/lib/fe9013727564027a7c/m/1/…`, mostly `.gif` and `.jpg`. Examples are `44e174ce-…gif`, `48ba963e-…jpg` and `e2cadad6-…jpg`.
  - Two Scene7 assets. One is `2026%5F1104%5FCBK%5FQualityGifting%5FSecondaryStor…` and the other is the spacer `25%5FMI%5FBottom%5FSpacer%5F40px%5FWhite`.
  - Seven tracking pixels (5 rlcdn, `o.gif`, the `dv.` pixel).
  - The QA check can't tell a missing `alt` attribute from an intentional `alt=""`. That matters for the pixels and spacer, which should be empty. It matters for the content images, which need descriptive text.
- **Zoom is blocked.** `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">` disables pinch-zoom, a WCAG 1.4.4 concern. The CSS also sets `-webkit-text-size-adjust:none` on `*` and `html`, which stops iOS text scaling.
- **Invalid markup under the XHTML doctype.**
  - `<title>Crate & Barrel</title>` has an unescaped ampersand.
  - `<meta charset="utf-8">` and `<meta name="color-scheme">` are not self-closed.
  - The `format-detection` meta tag is declared three times with overlapping values.
- **Leftover template comment.** `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->` ships in production.
- **Possible image-off problem.** If the GIFs carry offer text, the alt-text gaps above would hide it from screen readers and image-blocked clients. The truncation stops me confirming this.

## 4. Personalization & Merge Tokens
No issues found. No unresolved tokens such as `{{…}}`, `%%…%%` or `[FNAME]` appear in the visible source. The footer was truncated, so it is unchecked.

## 5. Compliance
- **List-Unsubscribe is missing and List-Unsubscribe-Post (RFC 8058) is missing.** QA notes these may be stripped by the AgentMail relay, so this is unconfirmed. If the sender really omits them, Gmail and Yahoo bulk-sender requirements for one-click unsubscribe are not met.
- **Authentication-Results is absent.** SPF, DKIM and DMARC alignment are unknown. The From domain `mail.crateandbarrel.com` matches the image host, which is consistent but not proof.
- **Footer unverified.** The visible HTML doesn't include the unsubscribe link or the physical postal address. CAN-SPAM compliance can't be confirmed or denied from this capture.
- **Privacy.** The hashed identifier in third-party pixel URLs (`sr.rlcdn.com`) may need to be covered in the sender's privacy disclosures. This is an observation, not a confirmed violation.

## 6. Email-to-Site Continuity
Not verifiable. All 71 links went through tracking redirects, so final landing URLs, UTM parameters and landing-page alignment couldn't be assessed. The first-party hosts used (`image.`, `mi.`, `dv.` under `crateandbarrel.com`, plus `s7d5.scene7.com`) are consistent with the brand.

## 7. Recommendations
1. Add descriptive `alt` text to the roughly 24 content images, and use `alt=""` explicitly on the spacer and all tracking pixels.
2. Remove `maximum-scale=1` from the viewport tag. Drop `-webkit-text-size-adjust:none` from `*` and `html`, or change it to `100%`.
3. Escape the title as `Crate &amp; Barrel` and self-close the meta tags. Collapse the three `format-detection` tags into one. Remove the `IMPUT HERE` comment.
4. Re-run QA against the raw `.eml` to check `List-Unsubscribe`, `List-Unsubscribe-Post` and `Authentication-Results` directly, since the relay may be dropping them.
5. Resolve the 71 redirect links with a follow-redirects probe to check final URLs, status codes and UTMs.
6. Review the five repeated `rlcdn.com` pixels. Consolidate them if possible and confirm the hashed identifier is covered in the privacy policy.
7. Capture the full, untruncated HTML so the footer's unsubscribe link and address can be checked.
## Recent history

- [[2026-08-19-can-t-figure-it-out-let-our-designers-help-for-free]] — 5/10 (2026-08-19)
- [[2026-08-19-the-ultimate-bedroom-makeover-inspo]] — 7/10 (2026-08-19)
- [[2026-08-18-bestselling-sofas-made-even-more-beautiful]] — 6/10 (2026-08-18)

