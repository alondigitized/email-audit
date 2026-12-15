---
slug: 2026-12-09-don-t-miss-20-off-your-purchase-30-off-all-sephora-collection-and-free-same-day--hp2v61000001a25bd6d91cc6--ines-counter-department-store-fap6e
type: email
date: 2026-12-09
persona: ines-counter-department-store-fap6e
score: "8/10"
sender: Sephora Sale
subject: Don’t miss 20% off your purchase, 30% off all Sephora Collection, and FREE Same-Day Delivery🎁
tags: [email, score-8, sender/sephora-sale]
---
# Don’t miss 20% off your purchase, 30% off all Sephora Collection, and FREE Same-Day Delivery🎁
**Score:** 8/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

## 1. Technical Summary
QA reports two failures, an empty greeting name and a missing or empty plain-text part. The visible source also has CSS and structured-data defects; the HTML is truncated, so the body and footer couldn't be inspected.

## 2. Link & Tracking Issues
- **No broken links reported**, but coverage is partial: QA probed 12 material links and skipped 46.
- **Tracking:** links route through `https://app.sephora.com/T/...` with a `__dU__` parameter. A hidden open pixel loads from `https://app.sephora.com/O/...`. Neither is a fault.

## 3. Rendering & Accessibility
- **Malformed CSS:** `<!--[if mso]> img.mso-size {...}<![endif]-->` sits inside `<style>`, within `@media (max-width:480px)`.
  - Outlook conditional comments don't work there.
  - The trailing `<![endif]-->` is likely to invalidate the next rule, `.mobileHeaderTierRouge`, so the Rouge badge would miss its mobile sizing.
- **Zoom restriction:** the viewport sets `maximum-scale=1`, which can block pinch-to-zoom.
- **Fixed width:** the Gmail wrapper table has `min-width:700px; width:700px`. The visible `<style>` block has no `.tbl` override, so check for horizontal scrolling or shrunken text on phones.
- **Layout tables:** the visible tables lack `role="presentation"`, so screen readers may treat them as data tables.
- **Pixel alt text:** QA's missing-alt warning is for the hidden open pixel. It's minor; add `alt=""`.
- **Invalid robots value:** `<meta name="robots" content="no index">` should be `noindex`. This matters only if the HTML is served as a web page.
- **Empty structured data:** the JSON-LD has `"discountCode": ""` and a `PromotionCard` with no properties, so it adds no usable offer details for inbox annotations.

## 4. Personalization & Merge Tokens
- **Empty greeting (FAIL):** QA found a greeting with a blank name field (e.g. "Hi ,"). The greeting markup is outside the visible source, so the token and its fallback logic couldn't be checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **Plain-text part (FAIL):** QA measured 0 characters. This is a deliverability and accessibility problem if the raw MIME confirms it.
- **`List-Unsubscribe` / `List-Unsubscribe-Post`:** not found. The AgentMail relay may not capture them, so this doesn't show that Sephora omitted them.
- **SPF/DKIM/DMARC:** unknown, because no `Authentication-Results` header was captured.
- **Footer unsubscribe link and postal address:** not verifiable from the truncated HTML.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
- UTM parameters aren't visible in the wrapped URL shown, and the QA data gives no final destinations. UTM presence and landing page alignment are therefore **unverified**.

## 7. Recommendations
1. **Fix the greeting:** add a fallback (e.g. "Hi there,") or drop the greeting line when the name is empty. Test with a profile that has no first name.
2. **Check the raw MIME:** confirm there is a populated `text/plain` part, both unsubscribe headers and passing SPF, DKIM and DMARC results.
3. **Clean up the CSS:** remove the conditional comment from `<style>`. Put Outlook sizing in an `[if mso]` block in the HTML, outside the media query.
4. **Improve mobile and accessibility markup:** remove `maximum-scale=1`, add `role="presentation"` and `alt=""`, and test the 700px wrapper on real devices.
5. **Complete or remove the JSON-LD:** fill in the offer and promotion card fields, and leave out empty values.
6. **Verify destinations:** follow the redirects for the main CTAs and the unsubscribe link to check status, UTM parameters and that each offer matches its landing page.
## Recent history

- [[2026-12-09-get-up-to-200-off-earn-4x-incircle-points-64be6e07-d6a9-493f-bf6e---ines-counter-department-store-fap6e]] — 8/10 (2026-12-09)
- [[2026-12-09-save-25-find-gifts-they-want-at-prices-you-ll-love--ines-counter-department-store-fap6e]] — 6/10 (2026-12-09)
- [[2026-12-08-unwrap-an-extra-25-off--ines-counter-department-store-fap6e]] — 7/10 (2026-12-08)

