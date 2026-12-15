---
slug: 2026-12-10-new-1-day-deals-await-don-t-miss-epic-savings-from-dsg-the-north-face-more-29c2fec3-e638-389c-833e-
type: email
date: 2026-12-10
persona: reed-locker-dicks-fap6e
score: "7/10"
sender: "DICK'S Deal Days"
subject: "NEW 1-day deals await! Don't miss EPIC savings from DSG, The North Face & more..."
tags: [email, score-7, sender/dick-s-deal-days]
---
# NEW 1-day deals await! Don't miss EPIC savings from DSG, The North Face & more...
**Score:** 7/10 · **Type:** Email audit · **2026-12-10**
## Full review
## Technical Audit

## 1. Technical Summary
The most significant confirmed defect is a near-empty plain-text part (9 characters), followed by images without alt text and a malformed Outlook conditional. The HTML is truncated and only 12 links were probed (53 skipped), so footer compliance, UTMs and most destinations are unverified.

## 2. Link & Tracking Issues
- **Link coverage is partial:** QA reports no specific link failures, but 53 material links were not probed. This doesn't confirm that they work.
- **Open tracking:** A 1×1 pixel to `https://data.em.dcsg.com/ee/v1/open?params=…&tuid=6b19d0b614f05802f1d05d4e&configId=…` is the first element in `<body>`. It has no `alt=""`, so some clients or screen readers may expose it when images are blocked.

## 3. Rendering & Accessibility
- **Plain-text fallback (FAIL):** The text version is only 9 characters. Text-only clients get essentially no content or links, and it can hurt spam scoring.
- **Malformed Outlook conditional:** The wrapper uses `<!--[if (gte mso)|(IE)]>`, with no version after `gte mso`. The head correctly uses `(gte mso 9)|(IE)`. Outlook may not apply the 584px ghost table consistently.
- **Missing alt text:**
  - `squishiebanner`
  - `icon-vc-sms-1`, `icon-vc-sportsmatter`, `icon-vc-bpg-1`, `icon-vc-favorite-1`
  - `icon-location-2025-1`
  - the open pixel

  If the banner carries offer copy, that copy is lost with images off. Any linked icon without adjacent text also leaves its link unnamed.
- **Banner weight:** `squishiebanner` is requested at `wid=1200&hei=1600&qlt=100`. Maximum JPEG quality adds download weight, likely with little visible benefit.
- **Preheader slot appears unfilled:** After `<!--Replace/Paste SSL Here-->`, `#pht-spacer` shows only `&zwnj;&nbsp;` padding, with no preview text before it. Unless the text is supplied elsewhere, inbox previews may pull unintended body content.

## 4. Personalization & Merge Tokens
No unrendered merge tokens are visible in the supplied source. The truncated portion was not checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** Neither was found. The AgentMail relay may not capture them, so this doesn't show that DICK'S omitted them. Check the raw message for RFC 8058 one-click support.
- **SPF, DKIM and DMARC:** Status is unknown because no `Authentication-Results` header was captured.
- **Visible unsubscribe link and postal address:** These can't be verified from the truncated HTML.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
Not assessable. The excerpt cuts off before the first click URL (`a.arc-link[data-nl-type="DEEPLINK"]`), and the QA data includes no UTM or landing page results. No issue is confirmed either way.

## 7. Recommendations
1. **Plain text:** Generate a full text version with the offers, key URLs, unsubscribe link and postal address.
2. **Alt text:** Describe the offer on `squishiebanner`, name the action on linked icons, and use `alt=""` on decorative images and the pixel.
3. **Preheader:** Confirm the SSL field is populated at send time, and add a pre-send check that fails if it's empty.
4. **Outlook:** Change `(gte mso)|(IE)` to `(gte mso 9)|(IE)` and test in desktop Outlook.
5. **Headers:** Inspect the original received message for both unsubscribe headers and the SPF, DKIM and DMARC results.
6. **Links and UTMs:** Run a full pass over the 53 unprobed links, checking status codes, redirects and UTM persistence.
7. **Image weight:** Test `qlt=80–85` on the banner.
## Recent history

- [[2026-08-19-up-to-50-off-this-week-s-deals-is-calling-your-name]] — 5/10 (2026-08-19)
- [[2026-08-18-your-deal-alert-is-here-shop-up-to-50-off-this-week-s-deals]] — 6/10 (2026-08-18)
- [[2026-08-18-select-clothing-shoes-up-to-40-off]] — 7/10 (2026-08-18)

