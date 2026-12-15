---
slug: 2026-12-09-find-bedding-in-your-favorite-color-345ac476-2a9e-450d-891a---felix-plinth-home-furniture-fap6e
type: email
date: 2026-12-09
persona: felix-plinth-home-furniture-fap6e
score: "7/10"
sender: Pottery Barn
subject: Find bedding in your favorite color
tags: [email, score-7, sender/pottery-barn]
---
# Find bedding in your favorite color
**Score:** 7/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

## 1. Technical Summary
The most serious issues are a plain-HTTP open pixel that sends the recipient's email address in its query string, missing alt text on 54 images, and PHP `header()` calls leaked into a `<style>` block. Links, landing pages, authentication and the unsubscribe mechanism could not be verified from the supplied data.

## 2. Link & Tracking Issues
- **Recipient address sent unencrypted:** `http://svopn.potterybarn.com/?sv_cid=0053_00597&sv_emopen=true&sv_sveme={recipient}` puts the plaintext email address in an HTTP URL, where it can be intercepted or logged in transit. (Address redacted here.)
- **Recipient address in an image URL:** `https://www.potterybarn.com/customer-service/coreemail.html?email={recipient}` is encrypted in transit but can still be recorded in server and proxy logs.
- **HTML page used as an image source:** QA lists the same `coreemail.html` URL as an `<img>` `src`. This is presumably a tracking call; its response was not checked.
- **Links not tested:** 65 tracking or redirect links were skipped, so their status is unknown.

## 3. Rendering & Accessibility
- **Leaked server code in CSS:** the second CLIENT `<style>` block ends with `header('Content-Type: image/jpeg'); header("Cache-Control: no-store, ...")` and similar calls. This is invalid CSS, and some clients may handle the block unpredictably.
- **Missing alt text:** QA flags 54 images, including the holiday banners, bedding slices `slices_01`–`slices_19`, six product images and the footer slices. With images blocked, this content is lost, including to screen-reader users.
    - Content and linked images need descriptive alt text.
    - Spacers and pixels need `alt=""`.
- **Insecure image sources:** these may be blocked or trigger warnings:
    - `http://edm.potterybarn.com/pb/thekey/CC_Banner/PB/Foot_NonMem_PB.jpg`
    - `http://edm.potterybarn.com/pb/2022/0311_Key_CC_Email_BrandBanner/slices_02.jpg`
    - the `svopn.potterybarn.com` pixel above
- **Empty document title:** the source contains `<title></title>`.
- **Zoom restriction:** the viewport meta sets `maximum-scale=1`, which can prevent pinch-zoom in clients that honor it.
- **Layout table semantics:** the outer wrapper and 20px spacer tables lack `role="presentation"`.
- **Plain-text part:** 12,821 of 17,854 characters (about 72%) are URLs, which makes it hard to read and may hurt deliverability.

## 4. Personalization & Merge Tokens
No unrendered merge tokens are visible in the supplied HTML, and the recipient address is populated in the tracking URLs. The source is truncated, so the rest of the email was not checked.

## 5. Compliance
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** neither was found. QA notes the AgentMail relay may not capture them, so this is not a confirmed omission.
- **SPF, DKIM and DMARC:** status is unknown because no `Authentication-Results` header was captured.
- **Visible unsubscribe link and postal address:** these cannot be confirmed from the truncated HTML. The footer is built largely from image slices without alt text, so any such information rendered only in those images would disappear when images are blocked.

## 6. Email-to-Site Continuity
UTM parameters and landing-page alignment could not be assessed. Links go through redirect domains such as `click.e.potterybarn.com`, which QA did not follow.

## 7. Recommendations
1. **Protect recipient data:** move the `svopn` pixel to HTTPS and replace the raw email address in both URLs with an opaque ID.
2. **Fix the template CSS:** remove the PHP `header()` lines from the `<style>` block.
3. **Add alt text:** prioritize linked banners, products and footer legal content, and use `alt=""` for decorative images.
4. **Use HTTPS for all images:** update the two `edm.potterybarn.com` footer assets.
5. **Verify headers on the raw message:** check both unsubscribe headers (including RFC 8058 one-click) and SPF, DKIM and DMARC results.
6. **Clean up accessibility basics:** add a `<title>`, remove `maximum-scale=1` and mark layout tables as presentational.
7. **Shorten the plain-text part:** use fewer and shorter URLs with more readable copy.
8. **Test the redirects:** follow the links in a controlled check to confirm status codes, UTM parameters and destinations.
## Recent history

- [[2026-12-09-these-coffee-makers-your-holiday-guests-15746b29-00e2-468e-bb95---felix-plinth-home-furniture-fap6e]] — 6/10 (2026-12-09)
- [[2026-12-09-you-have-a-party-to-plan-4d49d6c5-90b7-4dd3-8411---felix-plinth-home-furniture-fap6e]] — 8/10 (2026-12-09)
- [[2026-12-09-up-to-40-off-shop-the-big-gift-event-e2d9bf99-19ac-4858-91c8---felix-plinth-home-furniture-fap6e]] — 7/10 (2026-12-09)

