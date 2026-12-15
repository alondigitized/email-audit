---
slug: 2026-12-10-finish-your-holiday-shopping-with-up-to-35-off--felix-plinth-home-furniture-fap6e
type: email
date: 2026-12-10
persona: felix-plinth-home-furniture-fap6e
score: "5/10"
sender: Crate & Barrel SALE
subject: Finish your holiday shopping with up to 35% off!
tags: [email, score-5, sender/crate-barrel-sale]
---
# Finish your holiday shopping with up to 35% off!
**Score:** 5/10 · **Type:** Email audit · **2026-12-10**
## Full review
## Technical Audit

## 1. Technical Summary
The main confirmed issues are widespread missing alt text, a disabled-zoom viewport setting and leftover template code. Unsubscribe headers, authentication results, link destinations and UTM parameters could not be verified from the data provided.

## 2. Link & Tracking Issues
- **Links not tested:** QA skipped HTTP probes on 168 tracking and click-redirect links, so broken destinations can't be ruled out.
- **Identifier shared with a third party:** five `https://sr.rlcdn.com/448796.gif?s=dbe8da718e…&n=1` to `n=5` pixels carry what appears to be the same per-recipient value as the `mi_u=` parameter on `mi.crateandbarrel.com` images. Check that this sharing is covered by the sender's privacy disclosures and consent handling.
- **Plain-text readability:** URLs make up 32,940 of 41,890 characters (about 79%) of the plain-text part, which makes it very hard to read and may hurt deliverability.

## 3. Rendering & Accessibility
- **Missing alt text:** QA flagged about 100 image entries, mostly on `image.mail.crateandbarrel.com`. With images blocked or a screen reader on, any content or links they carry may be lost.
    - Some flagged entries appear to be tracking pixels (`sr.rlcdn.com`, `/o.gif`, `dv.crateandbarrel.com/o/…`). These need `alt=""`, not descriptive text.
- **Zoom restricted:** the viewport tag sets `maximum-scale=1`, which can block pinch-zoom in clients that honor it.
- **Focus indicator removed:** `a { outline:0; }` hides keyboard focus on links.
- **Tight line height:** `*{… line-height: 100%}` applies to every element and can cramp multi-line text where not overridden.
- **Possible mobile overflow:** `.mobile` is fixed at `460px` and `.showmobile` at `414px`. Any element using these classes would overflow a 375–390px screen.
- **Dead CSS:** `img {max-width: 600px}` at `min-width: 768px` is always overridden by the later `min-width: 640px` rule (`640px`).
- **Video fallback unverified:** QA lists a Scene7 video asset (`…Metra_Holiday_Train_video`). Many email clients don't play video, so confirm it has a poster image and link fallback.

## 4. Personalization & Merge Tokens
- **Leftover template placeholder:** `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->` (including the "IMPUT" typo) shipped in production. It is not visible to readers.
- **Merge tokens:** no unresolved tokens appear in the excerpt. The HTML is truncated, so the body was not fully checked.

## 5. Compliance
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** neither was found. The AgentMail relay may not capture them, so this does not show the sender omitted them. If they are absent, that falls short of Gmail and Yahoo bulk-sender requirements for one-click unsubscribe (RFC 8058).
- **Authentication:** there is no `Authentication-Results` header, so SPF, DKIM and DMARC status is unknown.
- **CAN-SPAM body elements:** the unsubscribe link and postal address fall outside the visible excerpt and could not be verified.

## 6. Email-to-Site Continuity
Not assessed. The excerpt and QA data include no resolved click destinations, so UTM parameters and landing page alignment can't be checked.

## 7. Recommendations
1. Add descriptive `alt` text to content and linked images, and `alt=""` to decorative images and pixels.
2. Verify both unsubscribe headers and authentication results in the raw message from a direct mailbox.
3. Resolve a sample of the 168 tracking links to confirm status codes, final URLs and UTM parameters.
4. Remove `maximum-scale=1` and restore a visible link focus style.
5. Shorten or clean up URLs in the plain-text part.
6. Check the HTML size against Gmail's roughly 102KB clipping limit, given the volume of links and images.
7. Remove the placeholder comment, dead CSS and duplicate `charset` and `format-detection` meta tags.
8. Before publishing this audit, strip `mi_u`, `s=` and other per-recipient values from any stored URLs.
## Recent history

- [[2026-12-10-just-in-our-new-collab-with-four-sixes-ranch-9e1f24ce-d6ab-4bab-a969---felix-plinth-home-furniture-fap6e]] — 8/10 (2026-12-10)
- [[2026-12-10-any-color-print-or-pattern-imaginable-7ff02eed-1ce8-4dd2-9742---felix-plinth-home-furniture-fap6e]] — 8/10 (2026-12-10)
- [[2026-12-09-holiday-deals-for-your-christmas-countdown-52b53150-ab6c-467c-af95---felix-plinth-home-furniture-fap6e]] — 7/10 (2026-12-09)

