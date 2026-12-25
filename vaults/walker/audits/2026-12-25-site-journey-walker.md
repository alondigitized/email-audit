---
slug: 2026-12-25-site-journey-walker
type: site
date: 2026-12-25
persona: walker
score: "4/10"
previous_score: "4/10"
sender: www.skechers.com
subject: "Daily Journey: Walker Miles on www.skechers.com"
tags: [site-journey, score-4, sender/www-skechers-com]
---
# Daily Journey: Walker Miles on www.skechers.com
**Score:** 4/10 (prev 4/10) · **Type:** Site journey · **2026-12-25**
## Full review
## 1. Executive Summary

I browsed Skechers.com on my phone, and it still didn't let me buy anything. Search and the Men's menu were good. They put slip-ins, arch fit and wide fit up front, which is what I look for. Add to Cart never put a shoe in my bag, because the screen was stuck on the size grid and the cart badge stayed at **0**. The cart page then came up as a **completely blank white screen**. I never saw a login form, and nothing on the site knew who I was. At the blank cart I'd have gone to Hoka or Brooks.

## 2. Business Impact Score (1-10)

**4/10**, the same as yesterday's 4/10.

- **Improved:**
  - The top banner no longer carries the "BOPIS" jargon I complained about yesterday.
  - Search is still relevant: 1,671 results, and the top two are slip-in comfort shoes.
- **Unchanged:**
  - The cart is still blank.
  - Add to Cart still doesn't add anything.
  - The Log In step still shows the homepage.
- **Different today:**
  - The product is a different shoe, a $120 unisex basketball sneaker with only 2 reviews. Yesterday's had 101 reviews and cost $155. A shoe with 2 reviews doesn't build trust with a 62-year-old.
- **Regression:** None that I can prove. A blank cart is a deal-breaker, so the browsing improvements don't lift the score.
- **A note on the cart:** The network log shows the `/cart/` request got an HTTP **429** (too many requests) today. So the blank page may come from the site throttling the test run, not from a broken cart. I only saw a white screen, and a real shopper would see the same thing.

## 3. What's Working

- **The homepage nav row speaks my language.** The scrolling tabs read **Slip-ins, Wide Fit, Arch Fit, Max Cus…**. That's my shopping list.
- **The Men menu is easy to use.** It has big, bold, well-spaced rows with arrows: Shoes, Shop by Activity, Comfort Technologies, Collections and so on. I could read and tap it without zooming.
- **The Men's Shoes page has the right shortcuts.** "Hands Free Slip-Ins" and "Walking Shoes" sit at the top as photo tiles.
- **Search works for me.** "comfort shoes" gave 1,671 results. The first two were "Slip-ins: BOBS Arch Comfort Sunfest" at $70 and "Slip-ins: Contour Foam" at $88. Both carry an "Also in Wide" tag, and the prices are shown clearly.
- **The size grid is easy on the thumbs.** The buttons are large, in two columns, with plenty of space. Sold-out sizes are crossed out and have a bell icon for restock alerts.
- **The product page shows payment options.** It lists the price, "From $11/month" with Klarna, and Afterpay. That helps with the price-vs-quality math.

## 4. What's Weak

- **The cart is blank.** The whole screen is white, with no header, no "your cart is empty" message and no way back.
- **Add to Cart didn't add anything.** The step landed on the size grid, and the badge still read **0**. Nothing told me I needed to pick a size first.
- **I never saw a login screen.** Steps 1, 2 and 3 are the same homepage, and the person icon shows no name, greeting or points. I can't say whether a logged-in visit feels personal.
- **Nothing felt personal.** The hero photo is a holiday shot of young people in sweaters, with a big red "SKECHERS" under it. Nothing there speaks to a man who wants hands-free comfort.
- **The product page buries the shoe.** I get the title, stars, price, financing and "Excluded from promotions" before I see a picture. That last line is a letdown during a sale.
- **The shoe isn't for me.** An "OG Anunoby" basketball sneaker is not a casual walking shoe. I saw no arch support, cushioning or Slip-ins information in the part of the page I could see.
- **The Men's Shoes page leads with the wrong shoes.** Out of 839 results, the first one is a bright blue basketball sneaker. A slip-on or walking shoe should come first.
- **Things are cut off at the screen edge.** The "Max Cus…" tab, the Filter / Sort / Size / Width buttons, and the third category tile ("Boots") all run off the right side.
- **The banner text is small and crowded.** "Limited time! Up to 40% off Boots" with tiny "Shop | Details" links is hard to tap.
- **No comparison with Hoka, Brooks or New Balance.** I saw no price-vs-quality content either.

## 5. Recommendations

1. **Fix the cart page.** Always show a header, the items, or a clear "Your bag is empty — keep shopping" message. If the server is rate-limiting, show a retry message instead of a white screen.
2. **Make Add to Cart work when no size is picked.** Scroll to the sizes, highlight them, and say "Pick your size to add to bag." Better still, remember my size.
3. **Update the cart badge right away** (0 → 1) so I know the shoe is in the bag.
4. **Lead the product page with the shoe.** Put the photo first, then a short comfort block with Arch Fit, Slip-ins, Wide available and cushioning level. Move "Excluded from promotions" lower.
5. **Sort the Men's Shoes page by comfort first.** Show slip-ins, walking and wide-fit styles before basketball and fashion sneakers.
6. **Let me see who I am.** After login, show my name, my past sizes and "Because you bought Slip-ins…" picks.
7. **Make the touch targets bigger.** Use larger banner links, and let the filter buttons wrap or be fully visible.
8. **Add an honest comparison.** A "Skechers vs. Hoka vs. Brooks" cushioning and price table would help a man who cross-shops.

## 6. Bottom Line

I can find a comfortable shoe on this site, but I can't buy one. The menu and search do a good job of showing me slip-ins and arch support. Then the cart is a white screen, which ends the visit. A comfort-first shopper like me has plenty of other stores to try. The score stays at **4/10** until the bag works.

## 7. Evidence

**Step 1 – Homepage**
- **Saw:** Logo, search, person, bag (0) and menu icons. A banner reads "LIMITED TIME! Up to 40% off Boots." Below it is a row of tabs (Slip-ins, Wide Fit, Arch Fit, Max Cus…). The hero is a holiday photo of three people in sweaters, with a large red SKECHERS wordmark underneath.
- **Phone-friendliness:** Text is readable and the icons are a decent size. The tab row is cut off at the right edge.
- **Friction/delight:** Delight at the comfort tabs. Friction from the small banner links.
- **Personalized:** No.

**Step 2 – Dismiss Popups**
- **Saw:** The same homepage. The banner now says "30-50% off Apparel & Outerwear – Applied at Cart."
- **Phone-friendliness:** There was no popup to close, which is good.
- **Friction/delight:** "Applied at Cart" is a bit unclear.
- **Personalized:** No.

**Step 3 – Log In**
- **Saw:** The homepage again, with no login form. The bag still reads 0.
- **Phone-friendliness:** I can't judge it, because I never saw a sign-in screen.
- **Friction/delight:** Confusion. I don't know whether I was logged in.
- **Personalized:** No sign of it. There was no name, greeting or points.

**Step 4 – Men category**
- **Saw:** A slide-out MEN menu with Shoes, Shop by Activity, Comfort Technologies, Collections, Collaborations, and Clothing & Accessories. Two shoe photos peek in below.
- **Phone-friendliness:** Very good. The rows are big, the text is bold, and there are Back and Close buttons.
- **Friction/delight:** Delight. "Comfort Technologies" is a menu row I'd tap.
- **Personalized:** No, but it's well organized for my needs.

**Step 5 – Men > Shoes**
- **Saw:** "Men's Shoes" with tiles for Hands Free Slip-Ins, Walking Shoes and Boots. Below them are Filter, Sort by, Size and Width buttons, then "839 results." The first products are a bright blue basketball shoe and a green-grey trainer.
- **Phone-friendliness:** The tiles and buttons are easy to tap, but the Width button and the Boots tile are cut off.
- **Friction/delight:** Delight at the slip-ins and walking shortcuts. Friction because the first shoe is a basketball style.
- **Personalized:** No.

**Step 6 – Product detail**
- **Saw:** "OG Anunoby: SKX Nexus NYC Blue," unisex, 5 stars from 2 reviews, $120. Klarna and Afterpay payment options are shown, then "Excluded from promotions," and only then the top of a blue basketball shoe photo.
- **Phone-friendliness:** The text is readable. Too much sits above the photo.
- **Friction/delight:** Friction. The shoe isn't a comfort or walking style, and I couldn't see any arch or cushioning info.
- **Personalized:** No.

**Step 7 – Add to Cart**
- **Saw:** The size grid, with M 7 / W 8.5 and up. M 12.5 is crossed out, with a bell icon. Nothing is selected, and the bag badge reads 0. I did not see the Add to Cart button or a confirmation in this view.
- **Phone-friendliness:** Excellent. The size buttons are large, with good spacing.
- **Friction/delight:** Friction. Nothing was added, and I got no confirmation.
- **Personalized:** No. It doesn't remember my size.

**Step 8 – View Cart**
- **Saw:** A completely blank white screen. No header, no message and no buttons.
- **Phone-friendliness:** There was nothing to use.
- **Friction/delight:** This is the biggest failure of the trip. The server also returned a 429 for this page in the log.
- **Personalized:** No.

**Step 9 – Search "comfort shoes"**
- **Saw:** "comfort shoes," "1,671 results," and Filter, Best Matches, Size and a cut-off Width button. The top results are a black BOBS slip-in loafer ($70) and a cream Contour Foam sneaker ($88). Both are labeled Women's and "Also in Wide." Color swatches sit under each shoe.
- **Phone-friendliness:** Good. The cards are big and the prices are clear.
- **Friction/delight:** Delight at the relevant results. Friction because both top picks are Women's and I'm shopping for men's.
- **Personalized:** No. It didn't favor men's or my past browsing.

**Compared with yesterday's 4/10:** The overall score is the same. The Add to Cart and cart-page problems are unchanged. The one visible improvement is the cleaner banner text. The product is different, so I can't tell whether anything on the product page got better or worse.

---

## Technical Audit

## Technical Summary

- The journey captured weak data. The URL for Homepage, Log In and Men category is identical (`https://www.skechers.com/`), and the HTML samples for those three steps are byte-identical in the visible portion. Those steps most likely did not navigate, or the capture ran before navigation completed.
- LCP and CLS are `?` for all 8 steps, so no Core Web Vitals were captured.
- TTFB falls from 363–398 ms to 31–39 ms from step 4 onward. That pattern suggests cached or same-document entries, or stale `PerformanceNavigationTiming` reads, rather than real server improvements.
- `/cart/` returned HTTP 429. The View Cart axe results (no `<title>`, no `lang`, no `<main>`, no `<h1>`) are what an error or rate-limit page looks like. They probably describe the 429 response, not the real cart.
- Axe found 16 violations, 2 of them critical. All are on Homepage, View Cart and Search.
- The page loads about 25 third-party tags, and 9+ "unload" permissions-policy errors appear in the console.

## Accessibility

**Homepage**
- **critical `button-name`**: one or more buttons have no accessible text, probably icon-only controls such as the menu, search, or carousel arrows.
- **critical `aria-required-parent`**: an element has an ARIA role that needs a specific parent role, and that parent is missing. For example, `role="tab"` or `role="option"` sits outside its `tablist` or `listbox`.
- **serious `link-name`**: links have no discernible text, likely icon or image links without `alt` or `aria-label`.
- **moderate landmark problems**: `landmark-no-duplicate-main`, `landmark-main-is-top-level`, `landmark-complementary-is-top-level` and `landmark-unique`. Together these suggest a nested or duplicated `<main>` and `<aside>`, possibly from injected widgets or A/B-test (Monetate) content.
- **moderate `page-has-heading-one`**: no `<h1>`.
- **minor `aria-allowed-role`**: a `role` attribute is not allowed on its element.

**View Cart** (probably the 429 page)
- **serious `document-title`**: no `<title>`.
- **serious `html-has-lang`**: no `lang` attribute. The homepage does set `lang="en"`.
- **moderate `landmark-one-main`**: no `<main>`.
- **moderate `page-has-heading-one`**: no `<h1>`.

**Search "comfort shoes"**
- **moderate `landmark-complementary-is-top-level`**
- **moderate `landmark-unique`**
- **minor `aria-allowed-role`**

The `aria-allowed-role` and landmark issues recur on Homepage and Search, so they likely come from shared templates or components.

Log In, Men category, Men > Shoes, Product detail and Add to Cart reported no axe violations. Given the URL and HTML duplication above, that result may not reflect those pages.

## SEO

- There is no `<h1>` on Homepage or View Cart (axe `page-has-heading-one`).
- The View Cart response has no `<title>`. That is harmless if it is the 429 page. If it appears on a real cart, it is a defect.
- `<html lang="en">` is present on the homepage.
- Per-step URLs did not change. Titles, canonicals and meta descriptions can't be checked per page, and the truncated source doesn't show them in `<head>`.
- Category, PDP and search pages were not verified as distinct documents.

## Performance

- **LCP/CLS:** not captured for any step (`?`). These need re-measurement with `PerformanceObserver({type:'largest-contentful-paint', buffered:true})` and `layout-shift` registered before navigation.
- **TTFB:**
  - Homepage is 398 ms, Log In 363 ms and Men category 363 ms.
  - Those are acceptable but above the roughly 200 ms target for edge-cached HTML.
  - The 31–143 ms values on later steps are unreliable for the reasons in the summary.
- **Third-party load:** the head contains about 25 injected script tags, all `async`:
  - Ads and pixels: TikTok, Taboola, Snapchat, Reddit, Facebook, Pinterest, Yahoo, Bing, Nextdoor, Impact, RTB House
  - Experimentation and analytics: Monetate, Quantum Metric, Bloomreach, Pulse Insights, Tune, gtag (3 destinations)
  - Tag manager: GTM
- **Font loading:** Mulish loads through `webfontloader.js` from cdnjs, which adds a third-party hop to the critical rendering path. `wf-*-active` classes point to JS-driven font swapping, with FOUT/CLS risk. `font-display: swap` with preloaded self-hosted fonts would avoid it.
- **GTM preview environment:** the GTM tag URL includes `gtm_preview=env-1&gtm_auth=…&gtm_cookies_win=x`. That loads a non-default GTM environment, not the live container. Verify this is intended in production.
- **SRI:** only Pulse Insights has an `integrity` attribute. The rest of the third-party scripts have none.
- **Preconnect hints:** only `dns-prefetch` for Monetate is present. No `preconnect` is visible for fonts or GTM.
- **429 on `/cart/`:** this is a rate-limit or bot-mitigation response, which is a functional failure for the step.

## Mobile Optimization

- The page sets `--vh: 6.64px` through inline JS, a `100vh` workaround. Modern CSS `dvh/svh` units remove the need for it and avoid layout work on resize.
- `<meta name="viewport">` is not visible in the truncated source, so it can't be confirmed.
- Tap-target sizes can't be verified, because axe's `target-size` rule reported nothing and the touch targets were not measured.
- The `button-name` and `link-name` failures also affect mobile screen-reader users (VoiceOver, TalkBack), since icon-only navigation is typical on mobile headers.
- The heavy third-party script load on a mobile CPU and network profile makes poor INP and LCP likely, though this is unmeasured.

## Console & Network Errors

- **Permissions policy violation: "unload is not allowed in this document."**
  - 9 occurrences are listed, though the header says 12 errors and the list is truncated.
  - A script, most likely a third-party tag, registers an `unload` handler that is blocked by the Permissions-Policy.
  - `unload` handlers are deprecated, and they also block back/forward cache eligibility.
  - Find the source with DevTools > Application > Back/forward cache, or by searching for `addEventListener('unload'`.
- **429 on `https://www.skechers.com/cart/`**
  - Console: "Failed to load resource: the server responded with a status of 429".
  - Likely WAF or bot protection reacting to automated headless traffic or repeated cart hits.
  - It invalidates the View Cart step.

## Recommendations

1. **Fix the harness first.** Assert `page.url()` and `document.title` after each step. Re-run Log In and Men category with real navigation. Register LCP/CLS observers with `buffered:true` before navigation, or use the `web-vitals` library.
2. **Handle the 429.** Add backoff or pacing, use a realistic UA/session, or allowlist the monitor. Retry the cart step and flag the audit as degraded when a non-2xx status is returned.
3. **Fix critical a11y on Homepage:**
   - Add accessible names (`aria-label` or visible text) to icon buttons and links.
   - Correct the ARIA role and parent structure (`aria-required-parent`).
4. **Fix landmarks:**
   - Use one top-level `<main>`.
   - Move `<aside>` to top level.
   - Add unique `aria-label`s to repeated `<nav>` and `<aside>` landmarks.
   - Add one `<h1>` per page.
5. **Remove disallowed `role` attributes**, such as redundant roles on semantic elements.
6. **Find the unload-handler source** and replace it with `pagehide` or `visibilitychange`. Check the Permissions-Policy header if `unload` should be allowed.
7. **Audit third-party tags:**
   - Defer non-essential pixels until after consent or first interaction.
   - Add SRI where the vendor supports it.
   - Confirm that `gtm_preview=env-1` is not shipping to production.
8. **Self-host fonts** with `font-display: swap` and a preload, instead of cdnjs webfontloader.
9. **Replace the `--vh` JS workaround** with `dvh/svh`.
10. **Confirm per-page SEO tags** (`<title>`, canonical, meta description, structured data) against full HTML, not the truncated sample.
