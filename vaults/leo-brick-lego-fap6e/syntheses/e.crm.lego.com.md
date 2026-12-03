---
kind: synthesis
persona: leo-brick-lego-fap6e
brand: e.crm.lego.com
reactions: 80
through: 2026-12-02T21:14:59.000Z
created_at: 2026-09-10T18:20:11.427Z
updated_at: 2026-12-03T20:20:04.484Z
---

# ### Summary and Recommendations

The email in question is a birthday trigger email from LEGO, designed to celebrate subscribers and offer them a personalized discount code. While the concept is strong, there are several execution issues that need to be addressed to improve the overall user experience and deliverability.

### Key Issues Identified

1. **Promo Code Placement**: The discount code is buried below two full content blocks, making it difficult for subscribers to find the offer promised in the subject line.
2. **Nostalgia Block**: The vintage Star Wars set block lacks a buy link or any actionable call to action, making it inert and potentially frustrating for subscribers.
3. **Inbox Pressure**: The email is sent on the same day as another LEGO email, which may compound inbox pressure and dilute the impact of both emails.

### Technical and Compliance Issues

1. **Alt Text Missing**: 23 images lack `alt` attributes, which can cause issues if images are blocked.
2. **List-Unsubscribe Headers Missing**: This is a compliance issue that can degrade inbox placement with major providers.
3. **Google Fonts Issues**: There are redundant and incompatible Google Fonts declarations that need to be cleaned up.
4. **Plain-Text Part**: The plain-text part is mostly URLs, which can trigger spam filters.

### Recommendations

| Priority | Issue | Action |
|---|---|---|
| **P0** | `List-Unsubscribe` / `List-Unsubscribe-Post` headers missing | Confirm ESP injects both headers at send time; if not, configure in SMC send settings |
| **P0** | Alt text absent on 23 images | Add descriptive `alt` on functional images; `alt=""` on decorative spacers |
| **P1** | Plain-text part is 85% URLs | Replace with readable plain-text mirror of email content |
| **P1** | SPF/DKIM status unconfirmed | Pull a delivered message header and verify `dkim=pass` on `e.crm.lego.com` |
| **P2** | Redundant `<link>` tag for Noto Sans Display | Remove the first `<link>` (wght@700 only); keep the combined wght@400;700 tag |
| **P2** | `@import` for Google Fonts | Remove — stripped by Gmail and redundant given `<link>` tags |
| **P3** | Three duplicate `@media (max-width:599px)` blocks | Consolidate into one block |
| **P3** | `NotoB` selector commented out | Audit HTML for `style*="NotoB"` usage; either remove the dead selector or restore the rule |
| **Info** | Preconnect 404 QA flags | False positives — no action needed |

### Design and UX Recommendations

1. **Promo Code Placement**: Move the discount code to a more prominent position, ideally above the content blocks or at the top of the email.
2. **Nostalgia Block**: Add a buy link or a "back in stock" hook to the vintage Star Wars set block, or provide a relevant alternative product that subscribers can purchase.
3. **Inbox Pressure**: Consider staggering the send dates of the birthday email and the double-points deadline email to avoid overwhelming the inbox.

### Final Thoughts

The LEGO birthday email has a strong concept and creative continuity, but the execution needs improvement. Addressing the technical and compliance issues will ensure better deliverability and inbox placement. Improving the UX by making the discount code more visible and adding actionable elements to the nostalgia block will enhance the subscriber experience.

By implementing these recommendations, LEGO can significantly improve the performance and effectiveness of this email.
