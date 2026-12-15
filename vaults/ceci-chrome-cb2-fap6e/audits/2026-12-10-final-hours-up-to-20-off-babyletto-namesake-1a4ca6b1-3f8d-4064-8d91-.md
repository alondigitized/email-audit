---
slug: 2026-12-10-final-hours-up-to-20-off-babyletto-namesake-1a4ca6b1-3f8d-4064-8d91-
type: email
date: 2026-12-10
persona: ceci-chrome-cb2-fap6e
score: "6/10"
sender: Crate & Barrel Kids SALE
subject: "FINAL HOURS: Up to 20% off Babyletto & Namesake!"
tags: [email, score-6, sender/crate-barrel-kids-sale]
---
# FINAL HOURS: Up to 20% off Babyletto & Namesake!
**Score:** 6/10 · **Type:** Email audit · **2026-12-10**
## Full review
## Technical Audit

# Technical Audit: Crate & Barrel Kids, "FINAL HOURS: Up to 20% off Babyletto & Namesake!"

## 1. Technical Summary
The email uses a standard table-based XHTML 1.0 Transitional template with MSO conditional comments and a 460px mobile breakpoint. The source is truncated, so the footer and link `href`s could not be inspected. The QA flags no hard failures (0 issues, 3 warnings). The main confirmed problems are missing alt text on many images and some template hygiene. Header-based compliance and authentication checks are unverifiable because the relay did not capture the headers.

## 2. Link & Tracking Issues
- **Unverified links:** 81 tracking links were skipped by the HTTP probe because they are click-redirect domains. Destination validity and redirect chains are unconfirmed, not shown to be broken.
- **Duplicate pixel:** `https://mi.crateandbarrel.com/p/rp/f3c0d22992a01946.png?mi_u=...` appears 6 times with an identical `src`. Repeating one open/render pixel adds requests and may inflate or double-count events.
- **Third-party pixels:** `https://sr.rlcdn.com/448796.gif?s=...&n=1` through `n=5` are 5 LiveRamp (rlcdn) pixels. Third-party pixels like these are commonly blocked by privacy proxies such as Apple MPP and Gmail.
- **Identifier in URLs:** The `mi_u=56aaa2787a...` and `s=56aaa2787a...` parameters carry a recipient-level hash in image URLs. This is not a defect, but it is a privacy consideration when it is passed to a third party.
- **Pixel hosts:** Pixels also load from `mi.crateandbarrel.com/p/up/50c75a732e99b42a/o.gif` and `dv.crateandbarrel.com/o/d551132f-...`. These are first-party hosts and look consistent.

## 3. Rendering & Accessibility
- **Missing alt text (confirmed by QA):** About 38 `<img>` elements have no alt text. This includes content images on `image.mail.crateandbarrel.com/lib/fe9013727564027a7c/m/1/` (e.g. `f3c3a9fc-...jpg`, `dcc9dbc0-...jpg`, `44186c7b-...jpg`, `6cea2971-...gif`) and `bbf6f9d4-...png` under `/m/47/`. With images off, these blocks render blank, and screen readers announce nothing or a filename.
- **Pixels and spacers:** The tracking pixels and the spacer `s7d5.scene7.com/is/image/Crate/25%5FMI%5FBottom%5FSpacer%5F40px%5FWhite` also lack alt. These should carry an explicit `alt=""`, and the QA cannot tell whether the attribute is absent or empty.
- **Zoom disabled:** `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">` blocks pinch-zoom. `*{-webkit-text-size-adjust:none}` also blocks text resizing. Both are WCAG 1.4.4 concerns.
- **Invalid markup:** `<title>Crate & Barrel</title>` has an unescaped ampersand under an XHTML 1.0 doctype. It should be `&amp;`.
- **Duplicate meta tags:** There are repeated `format-detection` metas, and `charset` is declared twice (`http-equiv` and `<meta charset>`). This is harmless but redundant.
- **Template leftover:** The comment `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->` is unfilled placeholder text (and misspelled).
- **Conflicting `img` rules:** `img {max-width:600px}` at min-width 768 is overridden by the later `img {max-width:640px}` at min-width 640. At 768px and wider the 640px rule wins, so the 600px rule never takes effect.

## 4. Personalization & Merge Tokens
No issues found. No unrendered merge tokens (`%%...%%`, `{{...}}`, `[FIRST_NAME]`) appear in the visible source. Per-recipient identifiers appear only as hashed `mi_u` and `s` parameters, which are rendered correctly. Because the source is truncated, tokens later in the body or footer are unchecked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **List-Unsubscribe:** The header was not found. The QA attributes this to the AgentMail relay, so it is unconfirmed rather than a sender defect.
- **List-Unsubscribe-Post (RFC 8058):** The header was not found, so one-click unsubscribe support is unverified. Gmail and Yahoo bulk-sender rules require it. It is likely also stripped by the relay.
- **Authentication-Results:** The header was not found, so SPF, DKIM and DMARC are unknown. The From domain `mail.crateandbarrel.com` matches the image host `image.mail.crateandbarrel.com`, which suggests aligned branding, but this does not prove authentication.
- **Footer:** The unsubscribe link and physical postal address are not visible in the truncated source, so they cannot be confirmed.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
Not verifiable. All 81 tracking links were skipped, and the `href` destinations and UTM parameters are not in the truncated source. The QA did not probe the landing pages. Nothing here indicates a mismatch.

## 7. Recommendations
1. Add descriptive `alt` text to all content images, such as the `/m/1/*.jpg` and `/m/47/*.png` assets. Set `alt=""` explicitly on pixels and spacers (`o.gif`, `448796.gif`, `f3c0d22992a01946.png`, the scene7 spacer).
2. Remove `maximum-scale=1` from the viewport meta and drop `text-size-adjust:none` on `*`.
3. Escape the title ampersand (`&amp;`) and remove the duplicate meta tags and the placeholder comment.
4. Reduce the duplicate `mi.crateandbarrel.com` pixel from 6 occurrences to 1. Consider consolidating the five `rlcdn` pixels.
5. Re-run the audit against the raw `.eml` with full headers. That would confirm `List-Unsubscribe`, `List-Unsubscribe-Post`, and SPF/DKIM/DMARC.
6. Resolve the redirect-wrapped links in a follow-up crawl to verify final URLs, UTM parameters and landing page status.
## Recent history

- [[2026-08-19-color-palettes-that-just-feel-goop]] — 5/10 (2026-08-19)
- [[2026-08-19-the-design-desk-zanna-roberts-rassi-s-twin-room-makeovers]] — 6/10 (2026-08-19)
- [[2026-08-19-new-fall-2026-inspired-by-the-english-countryside]] — 7/10 (2026-08-19)

