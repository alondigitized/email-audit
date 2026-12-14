---
kind: synthesis
persona: vera-glow-beauty-fap6e
brand: beauty.sephora.com
reactions: 334
through: 2026-12-08T14:53:33.000Z
created_at: 2026-08-01T18:21:50.950Z
updated_at: 2026-12-09T20:21:41.958Z
---

# It looks like the technical audit for the Sephora "Ends Today" email has been cut off. Here's a summary of the findings 

### 2. Link & Tracking Issues
- **Cannot fully assess**:
  - The HTML is truncated before any `<a href>` tags appear.
  - Click-tracking domain presence, redirect chain depth, and UTM parameter consistency cannot be confirmed or denied.
  - Flag for full-source re-run.

### 3. Rendering & Accessibility
- **`maximum-scale=1` on viewport meta — confirmed issue**:
  - Blocks pinch-to-zoom on iOS/Android.
  - WCAG 1.4.4 failure.
  - **Recommendation**: Remove `maximum-scale=1`.

- **`text-size-adjust: none` applied to nearly all elements — confirmed issue**:
  - Suppresses OS-level font scaling for users with low-vision settings.
  - Overrides user accessibility preferences across the entire email body.
  - **Recommendation**: Remove or adjust the `text-size-adjust: none` rule to ensure accessibility.

- **`robots` meta value has a space — minor**:
  - Should be `noindex` (no space).
  - **Recommendation**: Correct the meta value to `noindex`.

- **Duplicate `.appear` class definition — minor**:
  - The `.appear` ruleset is declared twice identically within the `@media only screen and (max-width: 480px)` block.
  - **Recommendation**: Remove one instance of the duplicate class definition.

- **Alt text on images — cannot assess**:
  - No `<img>` tags are visible in the truncated source.

### 4. Personalization & Merge Tokens
- **Cannot assess**:
  - No body content visible in the truncated source.
  - No merge tokens are visible in the `<head>` section.
  - Full-source review needed to check for unfired/exposed tokens in body copy.

### 5. Compliance
- **Sender domain:** `shop@beauty.sephora.com` — subdomain sender is expected for ESP delivery.
  - DKIM/SPF/DMARC authentication cannot be verified from HTML alone (requires raw email headers).

- **Unsubscribe link, physical address (CAN-SPAM §5), and List-Unsubscribe header — cannot confirm**:
  - These are body/footer elements not yet visible in the truncated source.

### 6. Email-to-Site Continuity
- **Cannot assess**:
  - No `<a href>` tags are present in the truncated source.

### Summary of Recommendations
1. **Remove `maximum-scale=1` from viewport meta** to allow pinch-to-zoom on mobile devices.
2. **Remove or adjust the `text-size-adjust: none` rule** to ensure accessibility.
3. **Correct the `robots` meta value to `noindex`**.
4. **Remove one instance of the duplicate `.appear` class definition**.
5. **Review full source for click-tracking, unsubscribe links, and personalization tokens**.
6. **Verify sender domain authentication (DKIM/SPF/DMARC)** using raw email headers.

By addressing these technical issues, the email can improve its accessibility, user experience, and compliance with best practices.
