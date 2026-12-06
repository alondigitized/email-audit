---
kind: synthesis
persona: ines-counter-department-store-fap6e
brand: s.kohls.com
reactions: 319
through: 2026-12-06T10:15:09.000Z
created_at: 2026-07-30T18:20:06.657Z
updated_at: 2026-12-06T20:20:37.494Z
---

# It seems like you've been tracking Kohl's email sends closely over the past two weeks. Let's summarize the key points an

### Summary of Recent Emails
- **Frequency:** Eight emails in fourteen days.
- **Content:** Memorial Day Sale, $10 off $25 purchase, Kohl's Cash.
- **Subject:** "Memorial Day Sale ✅ $10 off your $25 purchase ✅ Kohl's Cash ✅"
- **Performance:** The email is well-structured but has some technical and accessibility issues.

### Key Technical Issues
1. **Tracking Links and Pixels:**
   - Multiple tracking pixels and links are used, which is standard but could be optimized.
   - Malformed tag issue (`</custom>`).

2. **Accessibility and Rendering:**
   - Missing `alt` text on images.
   - `user-scalable=0` in viewport meta, which is an accessibility violation.
   - Empty `<title>` tag, affecting screen reader announcements.
   - Duplicate Google Fonts load.

3. **Compliance:**
   - Missing `List-Unsubscribe` and `List-Unsubscribe-Post` headers.
   - No physical mailing address detected in truncated source.
   - Proper `robots` and `referrer` meta tags are present.

4. **Email-to-Site Continuity:**
   - Outbound links pass through `click.s.kohls.com`, but UTM parameter presence is unverifiable.
   - Empty `mi_kc_redm_end_dte` param in some pixel URLs.

### Recommendations
1. **High Priority:**
   - Confirm `List-Unsubscribe` and `List-Unsubscribe-Post` headers in raw SMTP envelope.
   - Verify full source contains a physical mailing address.

2. **Medium Priority:**
   - Remove stray `</custom>` tag.
   - Remove duplicate Google Fonts load.
   - Add descriptive `alt` text to dynamic content images.
   - Confirm `mi_kc_redm_end_dte` is intentionally empty.

3. **Low Priority:**
   - Change `user-scalable=0` to `user-scalable=yes`.
   - Add a descriptive `<title>` tag.
   - Inspect SPF/DKIM status via raw headers.

### General Observations
- The email is well-structured and uses standard MSO conditionals and responsive media queries.
- The subject line is clear and specific, but could benefit from more curiosity and personalization.
- The frequency of emails is high, which could lead to fatigue. Consider spacing out sends or offering more value-added content.

### Next Steps
- **Technical Fixes:** Address the high and medium priority issues first.
- **Compliance:** Ensure all compliance headers are present and correct.
- **User Experience:** Improve accessibility and rendering by addressing the low priority issues.
- **Content Strategy:** Evaluate the frequency and content of emails to maintain engagement without causing fatigue.

By addressing these issues, Kohl's can improve the technical performance, compliance, and user experience of their email campaigns, leading to better engagement and conversion rates.
