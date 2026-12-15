---
slug: 2026-12-09-100-personalized-gift-ideas-cedefc4a-ea54-45a2-bbde---felix-plinth-home-furniture-fap6e
type: email
date: 2026-12-09
persona: felix-plinth-home-furniture-fap6e
score: "7/10"
sender: Crate & Barrel Kids SALE
subject: 100+ personalized gift ideas →
tags: [email, score-7, sender/crate-barrel-kids-sale]
---
# 100+ personalized gift ideas →
**Score:** 7/10 · **Type:** Email audit · **2026-12-09**
## Full review
## Technical Audit

# Technical Audit: Crate & Barrel Kids, "100+ personalized gift ideas →"

## 1. Technical Summary
The visible source blocks pinch-zoom and text scaling, and QA flags many images as missing alt text. Links, UTMs, the footer and authentication could not be verified because the HTML is truncated, tracking links were not probed and key headers were not captured.

## 2. Link & Tracking Issues
- **Links unverified:** QA skipped the HTTP probe on 83 tracking/click-redirect links. No broken links are confirmed, but their destinations are untested.
- **Third-party identifier sharing:** five pixels load from `sr.rlcdn.com/448796.gif` (`n=1` to `n=5`), a LiveRamp domain. Their `s=56aaa278…` value appears to match the `mi_u` recipient identifier used on `mi.crateandbarrel.com`.
- **Other tracking requests:** `mi.crateandbarrel.com/p/up/50c75a732e99b42a/o.gif` and `dv.crateandbarrel.com/o/3cf2b4d0-…` carry recipient or campaign parameters. Their presence alone is not a fault.

## 3. Rendering & Accessibility
- **Zoom restricted:** the viewport tag sets `maximum-scale=1`, which can prevent pinch-zoom (WCAG 1.4.4) in clients that honor it.
- **Text scaling disabled:** `*{-webkit-text-size-adjust:none; -ms-text-size-adjust:none; …}` applies to every element and conflicts with the `100%` values set on `body`.
- **Tight line height:** the same universal selector forces `line-height: 100%`, which can crowd wrapped text unless overridden inline.
- **Missing alt text:** QA's list includes many content images, such as `bbf6f9d4-….png`, `f3c3a9fc-….jpg` and the Scene7 `2026_1212_CBK_PersonalizedGiftShop_REMIX` asset. With images blocked or a screen reader, their content may be lost.
    - The list also includes pixels and a spacer (`25_MI_Bottom_Spacer_40px_White`). These need `alt=""`, not descriptive text.
- **Possible mobile overflow:** `.showmobile` is fixed at `414px` and `.mobile` at `460px`, both `!important`. Any element using them would overflow a 375px or 390px screen. Their use in the body is not visible in the excerpt.
- **Conflicting image rules:** `img {max-width:600px}` at `min-width:768px` is always overridden by the later `max-width:640px` rule at `min-width:640px`.
- **Template cleanup:**
    - The placeholder `<!--[IMPUT HERE CLIENT FONT IMPORT SCRIPT if needed]-->` (with typo) shipped in production.
    - Comments such as `<!----- MI styling end----->` are malformed.
    - Charset and `format-detection` meta tags are duplicated.

## 4. Personalization & Merge Tokens
No unrendered merge tokens appear in the visible source, and the `mi_u`, `mi_cid` and `mi_mid` parameters are populated. The truncated body was not checked.

## 5. Compliance (CAN-SPAM, unsubscribe, authentication headers)
- **`List-Unsubscribe` and `List-Unsubscribe-Post`:** not found. The AgentMail relay may not capture them, so this does not show the sender omitted them. One-click unsubscribe (RFC 8058) remains unconfirmed.
- **`Authentication-Results`:** not found, so SPF and DKIM status is unknown. DMARC cannot be assessed either.
- **Footer unsubscribe link and postal address:** not visible in the truncated HTML, so not verified.

## 6. Email-to-Site Continuity (UTM params, landing page alignment)
Not assessable. The excerpt shows no destination URLs, and the tracking redirects were not followed. No UTM or landing page issue is confirmed.

## 7. Recommendations
1. Remove `maximum-scale=1` from the viewport tag.
2. Drop `text-size-adjust:none` and the global `line-height:100%` from the `*` selector. Set line height on specific text and spacer elements instead.
3. Add descriptive `alt` text to content and linked images, and `alt=""` to pixels and spacers.
4. Make `.showmobile` and `.mobile` fluid (`width:100% !important; max-width:…`), then test at 375px and 390px.
5. Check the raw delivered message for `List-Unsubscribe`, `List-Unsubscribe-Post` and `Authentication-Results`.
6. Resolve the 83 tracking links in a controlled test to confirm status codes, UTMs and landing pages.
7. Confirm that the LiveRamp identifier sharing is covered by the privacy notice and honors opt-outs.
8. Remove the font placeholder, fix the malformed comments and duplicate meta tags, and delete the dead `600px` image rule.
## Recent history

- [[2026-12-09-100-personalized-gift-ideas-c33b2c75-6b50-4576-a39b---felix-plinth-home-furniture-fap6e]] — 7/10 (2026-12-09)
- [[2026-12-09-must-see-kitchen-and-dining-picks--felix-plinth-home-furniture-fap6e]] — 4/10 (2026-12-09)
- [[2026-12-09-find-bedding-in-your-favorite-color-345ac476-2a9e-450d-891a---felix-plinth-home-furniture-fap6e]] — 7/10 (2026-12-09)

