---
slug: 2026-12-05-the-1-gift-that-s-so-easy-to-give-our-monochrome-candles
type: email
date: 2026-12-05
persona: ceci-chrome-cb2-fap6e
score: "7/10"
sender: Crate & Barrel
subject: "The #1 gift that’s so easy to give: our Monochrome candles →"
tags: [email, score-7, sender/crate-barrel]
---
# The #1 gift that’s so easy to give: our Monochrome candles →
**Score:** 7/10 · **Type:** Email audit · **2026-12-05**
## Full review
## Technical Audit

## 1. Technical Summary
The email is built on a Marketing Cloud-style template, with 92 tracked links and about 49 images that have no alt text. Authentication and unsubscribe headers could not be verified because the relay didn't capture them. The truncated HTML has a few template and meta hygiene issues. The automated QA run had a 57% pass rate, with 0 errors and 3 warnings.

## 2. Link & Tracking Issues
- **Unverified links:** All 92 tracking links were skipped by the HTTP probe because they are click-redirect domains. Destination resolution, redirect chains and 404s are untested, not confirmed good.
- **Third-party pixels:** Five `https://sr.rlcdn.com/448796.gif?s=56aaa278…&n=1` to `n=5` beacons are present. The `n=1` to `n=5` parameter suggests five calls to the same tracker. Each adds an external request and a possible privacy and consent surface.
- **Open-tracking pixels:** There are two:
  - `https://mi.crateandbarrel.com/p/up/50c75a732e99b42a/o.gif?mi_u=…`
  - `https://dv.crateandbarrel.com/o/2a4000a5-…?mi_cid=…&mi_mid=…`
- **Per-recipient token:** The `mi_u=56aaa278…` token is embedded in the dynamic image URLs (`mi.crateandbarrel.com/p/rp/*.png`). It's also in the `o.gif` pixel and the rlcdn `s=` parameter. It's a persistent per-recipient identifier in image URLs. If the email is forwarded, it leaks the recipient's identity.

## 3. Rendering & Accessibility
- **Missing alt text (the main finding):** 49 `<img>` elements were flagged. They fall into three groups:
  - **Content images:** About 34 images, such as `image.mail.crateandbarrel.com/lib/fe9013727564027a7c/m/1/*.jpg|gif|png`, the 7 `mi.crateandbarrel.com/p/rp/*.png` recommendation images, and the video poster `scene7.com/.../2026_1204_CB_Metra_Holiday_Train_video`. Without alt text, image-blocked clients show nothing, and screen readers read file names or nothing. This includes the video poster and animated GIFs such as `5f708170-…gif` and `db17198e-…gif`.
  - **Tracking pixels:** The 5 `rlcdn` beacons, `o.gif` and the `dv` pixel should carry `alt=""`. They should also have `width="1" height="1"`, so they are skipped by assistive tech.
  - **Hidden-from-AT check:** I can't confirm from the truncated source whether the pixels use `aria-hidden` or `role="presentation"`.
- **Pinch-zoom disabled:** `<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1">` blocks pinch-zoom. This is an accessibility problem for low-vision users.
- **Text scaling disabled:** `-webkit-text-size-adjust:none` appears in the `*{}` and `body` rules. This stops user text scaling in WebKit clients.
- **Global reset side effects:**
  - `*{… line-height:100%}` and `p{margin:0 auto; text-align:center}` are blanket rules.
  - `line-height:100%` can clip multi-line body copy.
  - `p{text-align:center}` can override intended left alignment unless every `<p>` is overridden inline.
- **Meta and markup hygiene:**
  - `<meta http-equiv="Content-Type" … charset=utf-8>` and `<meta charset="utf-8">` are both present.
  - `format-detection` is declared three times, once combined and twice split.
  - `<title>Crate & Barrel</title>` has an unescaped `&`, which is invalid under the XHTML 1.0 doctype.
  - A leftover template comment sits in the head: `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->`.
- **CSS cascade:** `@media (min-width:768px){img{max-width:600px}}` is followed by `@media (min-width:640px){img{max-width:640px}}`. Both have equal specificity, so the later 640px rule wins at 768px and above, and the 600px rule never applies.
- **Positives:** `lang="en"`, the VML/Office namespaces and the Outlook `PixelsPerInch` block are present.

## 4. Personalization & Merge Tokens
- No unresolved merge tokens such as `%%…%%`, `{{…}}` or `[FIRST_NAME]` are visible in the provided source or the QA output. The source is truncated, so the body copy wasn't fully inspected.
- The `mi_u` identifier above is dynamic personalization infrastructure. It resolved to a value rather than a literal placeholder.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **List-Unsubscribe:** Not found. QA notes it may not be captured by the AgentMail relay, so this is unverified, not a confirmed absence.
- **List-Unsubscribe-Post (RFC 8058):** Not found, same caveat. One-click unsubscribe support is unconfirmed. Gmail and Yahoo bulk-sender rules require it for high-volume senders.
- **Authentication-Results:** Not found. SPF, DKIM and DMARC alignment can't be assessed. The From domain is `mail.crateandbarrel.com`, and the image and tracking hosts are `*.crateandbarrel.com` subdomains, which is consistent with a branded sending setup.
- **Footer:** The truncated HTML doesn't show the visible unsubscribe link or the physical postal address, so CAN-SPAM body requirements can't be confirmed here.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
- UTM parameters and landing URLs can't be evaluated. All 92 links are click-redirect URLs that were skipped, and the destinations weren't resolved.
- The subject, "Monochrome candles", can't be matched to a landing page without resolving the CTA redirect.
- The `mi_cid` and `mi_mid` parameters on the `dv` pixel suggest campaign and message IDs are tracked server-side. Whether they carry through to the site is unknown.

## 7. Recommendations
1. **Add alt text to the content images.** Cover the product, hero and video-poster images, including the 7 `mi…/rp/*.png` dynamic images and the animated GIFs. Set `alt=""` on the 7 tracking beacons so they stay out of the accessibility tree.
2. **Remove `maximum-scale=1` from the viewport meta** and drop `-webkit-text-size-adjust:none`. Use `100%` consistently.
3. **Re-run QA against the raw `.eml`**, or against Gmail or other seed inboxes. This should confirm `List-Unsubscribe`, `List-Unsubscribe-Post` and `Authentication-Results`, plus the footer unsubscribe link and postal address.
4. **Resolve the 92 tracked links** with a redirect-following probe, such as a GET with `Referer` and a UA header. This verifies destination status codes, UTM carry-through and landing page alignment.
5. **Clean the template:**
   - Escape the `&` in `<title>`.
   - Delete the `IMPUT HERE` comment.
   - Dedupe the `charset` and `format-detection` metas.
   - Reorder the `min-width` image rules so the 768px rule comes last, or merge them.
   - Scope the global `*{line-height:100%}` and `p{text-align:center}` rules.
6. **Reduce tracker exposure.** Check whether five `rlcdn` calls are needed, and whether the `mi_u` token is needed in image URLs. Mention it in the privacy policy if it stays.
## Recent history

- [[2026-08-19-color-palettes-that-just-feel-goop]] — 5/10 (2026-08-19)
- [[2026-08-19-the-design-desk-zanna-roberts-rassi-s-twin-room-makeovers]] — 6/10 (2026-08-19)
- [[2026-08-19-new-fall-2026-inspired-by-the-english-countryside]] — 7/10 (2026-08-19)

