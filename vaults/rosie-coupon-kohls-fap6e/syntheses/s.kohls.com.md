---
kind: synthesis
persona: rosie-coupon-kohls-fap6e
brand: s.kohls.com
reactions: 332
through: 2026-12-08T09:43:34.000Z
created_at: 2026-05-19T18:20:00.229Z
updated_at: 2026-12-08T20:18:38.062Z
---

# ### 10. Click-Through Likelihood (persona-grounded)

- **Score:** `6/10`
- **Signals counted:** hero offer visible without scrolling, CTA in the right category (Mother's Day home gifts), offer reduces price (15% off + $10 off), offer is time-bounded (tomorrow), brand voice consistent and trusted
- **Rationale:** The discount is real and the timing creates genuine motivation to act. What prevents a higher score:
  - **CTA Copy is Generic:** The "Shop Now" CTA does not connect specifically to the Mother's Day context.
  - **No Shipping Guarantee:** The email lacks a clear shipping guarantee, which is crucial for last-minute shoppers.
  - **Dual Coupon Structure:** The inclusion of both the 15% off and $10 off coupons can create decision paralysis and confusion.

### 11. Technical Review

- **High** | `From` domain mismatch (Kohl's) | `From` should match `s.kohls.com` domain for DMARC alignment; use `kohls.com` instead
- **High** | SPF record missing | Add SPF record to `kohls.com` to pass SPF checks
- **High** | DKIM signature missing | Add DKIM key for `kohls.com` to pass DKIM checks
- **High** | DMARC policy not set | Set DMARC policy to `p=reject` to enforce alignment
- **High** | `From` domain mismatch (Kohl's) | `From` should match `s.kohls.com` domain for DMARC alignment; use `kohls.com` instead
- **Medium** | 11 images missing `alt` attributes | Set `alt=""` on all tracking pixels; add descriptive alt on content images
- **Medium** | `</custom>` stray tag | Remove from ESP template; invalid HTML
- **Low** | `<title>` empty | Set to "Kohl's — [campaign name]" for client compatibility
- **Low** | Google Fonts triple-loaded | Remove `@import` duplication; keep `<link>` only (or neither, since most email clients block it)
- **Low** | `user-scalable=0` in viewport | Remove or set `user-scalable=yes` for WCAG 1.4.4 compliance

### 12. Final Recommendations

1. **Collapse to One Coupon:** Pick the 15% off coupon and retire the $10 off coupon to reduce decision paralysis.
2. **Add Shipping Guarantee:** Include a "ships by Mother's Day" guarantee to address last-minute shopper concerns.
3. **Replace "Shop Now" with Gift-Intent CTA:** Use more specific CTAs like "Gift Her This" or "See the Full Gift."
4. **Surface Social Proof:** Add a "Most gifted this week" badge or star rating to increase click confidence.
5. **Tighten or Cut Category Grid:** Restructure the category grid to be more gift-focused or remove it entirely.
6. **Set Proper Preheader:** Add a clear preheader to complement the subject line and provide additional context.
7. **Fix Domain Alignment:** Ensure `From` domain matches `s.kohls.com` for DMARC alignment.
8. **Address Technical Issues:** Implement SPF, DKIM, and DMARC policies to pass technical checks.

By addressing these recommendations, Kohl's can improve the email's clarity, urgency, and technical compliance, leading to higher open and click-through rates.
