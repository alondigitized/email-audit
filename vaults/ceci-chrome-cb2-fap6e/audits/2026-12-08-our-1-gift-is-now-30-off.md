---
slug: 2026-12-08-our-1-gift-is-now-30-off
type: email
date: 2026-12-08
persona: ceci-chrome-cb2-fap6e
score: "6/10"
sender: Crate & Barrel Kids SALE
subject: "Our #1 gift is now 30% off→"
tags: [email, score-6, sender/crate-barrel-kids-sale]
---
# Our #1 gift is now 30% off→
**Score:** 6/10 · **Type:** Email audit · **2026-12-08**
## Full review
## Technical Audit

## 1. Technical Summary
The email uses a table-based XHTML Transitional layout with MSO conditionals and media queries. The QA run was 57% pass with 0 errors and 3 warnings. The findings are missing alt text on many images and missing unsubscribe and authentication headers. The headers are probably relay artifacts. The HTML was truncated, so footer, link and UTM checks are incomplete.

## 2. Link & Tracking Issues
- **Not verifiable:** 87 tracking links were skipped because they are click-redirect domains. Destination validity and redirect chains are unconfirmed.
- **Third-party pixels:** Five `https://sr.rlcdn.com/448796.gif?...&n=1..5` beacons (LiveRamp) load alongside the first-party pixels `mi.crateandbarrel.com/p/up/.../o.gif` and `dv.crateandbarrel.com/o/...`. This adds external requests, and the identity-sync pixels may be blocked by privacy proxies such as Apple MPP. It is not a defect, but it is a rendering and privacy surface.
- **Repeated pixel:** `mi.crateandbarrel.com/p/rp/f3c0d22992a01946.png?mi_u=...` appears 6 times with the same `mi_u` token. This is redundant.
- No broken links were confirmed.

## 3. Rendering & Accessibility
- **Missing alt text (confirmed, ~30 content images).** The QA check flags images with no alt, so these will read as filenames or nothing to screen readers. If images are blocked, there is no fallback text. Examples:
  - `image.mail.crateandbarrel.com/lib/fe9013727564027a7c/m/1/2def9dcd-...jpg`
  - `.../m/47/bbf6f9d4-...png`
  - Animated GIFs `464c5ce8-...gif`, `f84ad24a-...gif`, `09f7ad9f-...gif`, `a775cdf0-...gif`
  - `s7d5.scene7.com/.../2026%5F1020%5FCBK%5FExclusiveSoftSeating%5Fezgif2...`
  - `s7d5.scene7.com/.../2026%5F1105%5FCBK%5FPersonalizedGiftShop%5FSeconda...`
  - The spacer `25%5FMI%5FBottom%5FSpacer%5F40px%5FWhite`
- **Tracking pixels and spacers** (`rlcdn.com`, `mi.`/`dv.crateandbarrel.com`, the spacer) should carry `alt=""`. That is the correct fix, not descriptive text. The check can't tell absent alt from empty alt.
- **`<meta name="viewport" ... maximum-scale=1>`** blocks pinch-zoom, which is a WCAG 1.4.4 concern.
- **Duplicate/redundant meta tags:** `format-detection` is declared three times, and `charset` is declared twice (http-equiv and `<meta charset>`). This is harmless but unclean.
- **`<title>Crate & Barrel</title>`** has an unescaped `&`. It should be `&amp;`.
- **Animated GIFs** are used with no alt, so the message conveyed by the animation is unavailable to some clients. Outlook shows only the first frame.
- **Global CSS `*{line-height:100%; max-height:1000000px}`** is a broad reset. Combined with `img {max-width: 600px}` at ≥768px and `640px` at ≥640px, overlapping media queries could clip or constrain images unexpectedly. This can't be confirmed from the truncated source.

## 4. Personalization & Merge Tokens
No issues found. No unresolved merge tokens (`{{ }}`, `%%%%`, `[FIRST_NAME]`) appear in the visible source. The `mi_u` and `mi_cid`/`mi_mid` parameters are populated.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe` not found** (QA WARN). This may be stripped by the AgentMail relay. It can't be confirmed as a sender defect.
- **`List-Unsubscribe-Post` (RFC 8058) not found** (QA WARN). Same caveat. Gmail and Yahoo require one-click unsubscribe for bulk senders.
- **`Authentication-Results` not found** (QA WARN). SPF, DKIM and DMARC status is unknown. The From domain `mail.crateandbarrel.com` is a subdomain, which is normal.
- **Footer not inspected.** The unsubscribe link, physical postal address and sender identification are in the truncated portion, so CAN-SPAM body requirements are unverified.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
Not verifiable. All 87 links go through click-tracking redirects and were not probed. No `utm_*` parameters are visible in the available source, and no landing pages were resolved. I can't tell whether the "30% off" promotion matches the landing pages.

## 7. Recommendations
1. Add descriptive `alt` text to all product and promo images (about 30 `image.mail.crateandbarrel.com` and `scene7` assets). Add `alt=""` to spacers and tracking pixels.
2. Remove `maximum-scale=1` from the viewport meta tag.
3. Escape the title as `Crate &amp; Barrel` and remove the duplicate `format-detection` and `charset` metas.
4. Dedupe the repeated `f3c0d22992a01946.png` pixel and review whether five `rlcdn.com` beacons are needed.
5. Capture raw headers directly from the MTA or a seed inbox to confirm `List-Unsubscribe`, `List-Unsubscribe-Post`, and SPF/DKIM/DMARC alignment. The relay hides these, so the QA warnings are inconclusive.
6. Follow a sample of the redirect links to confirm final URLs, status codes, and UTM or campaign parameters. Re-run the audit on the full, untruncated HTML to check the footer and unsubscribe link.
## Recent history

- [[2026-08-19-color-palettes-that-just-feel-goop]] — 5/10 (2026-08-19)
- [[2026-08-19-the-design-desk-zanna-roberts-rassi-s-twin-room-makeovers]] — 6/10 (2026-08-19)
- [[2026-08-19-new-fall-2026-inspired-by-the-english-countryside]] — 7/10 (2026-08-19)

