---
kind: synthesis
persona: ines-counter-department-store-fap6e
brand: beauty.sephora.com
reactions: 171
through: 2026-12-08T14:53:34.000Z
created_at: 2026-08-11T18:20:59.204Z
updated_at: 2026-12-10T20:19:43.878Z
---

# ### 5. Compliance (CAN-SPAM, Unsubscribe, Authentication)

**Cannot verify from HTML** — the excerpt ends inside the `<style>` block before any body content. The following cannot be confirmed without the full source:

- **Physical mailing address (CAN-SPAM §7(a)(3))**: The sender must provide a physical address in the email or on a landing page that the unsubscribe link directs to.
- **One-click unsubscribe link / `List-Unsubscribe` header**: A clear and easy-to-use unsubscribe link must be provided in the email.
- **Functional unsubscribe mechanism with ≤10-day processing window**: The unsubscribe process must be fully functional and must process the unsubscribe request within 10 business days.

**Sending domain observation** — `From: shop@beauty.sephora.com` uses a subdomain of `beauty.sephora.com`. Ensure that this domain is properly authenticated via SPF, DKIM, and DMARC records to prevent spoofing and improve deliverability.

### 6. Additional Observations

- **Subject Line and Preview Text**: The subject line and preview text are critical for engagement. The subject line `LAST DAY for 10% off 🚨 Get the best—for less.` is attention-grabbing but may come across as spammy due to the excessive use of urgency and the siren emoji. The preview text is missing, which means the inbox provider may use the countdown timer or other structural text as the preview, leading to a poor user experience.

- **Personalization**: The email starts with "Rosa, here's a reason to keep shopping." This personalization is incorrect and can be a significant turn-off for recipients. Ensure that personalization tokens are correctly resolved and that the email is sent to the correct segment.

- **Offer Relevance**: The offer is for a new customer and is not relevant to established members. This can lead to a negative user experience and a decrease in engagement. Ensure that the offer is relevant to the recipient's status and purchase history.

- **Footer Information**: The footer mentions Kohl's and includes a Kohl's barcode, which is not relevant to the primary offer and can be distracting. Ensure that the footer is consistent and relevant to the primary offer.

### 7. Recommendations

1. **Fix Segmentation Issues**: Ensure that the email is sent to the correct segment and that personalization tokens are correctly resolved.
2. **Replace the Offer**: For established members, offer something more relevant, such as bonus points or early access to sales.
3. **Remove Irrelevant Content**: Remove the "Wondering Why You Got This?" block for non-new subscribers and ensure that the footer is consistent with the primary offer.
4. **Improve Urgency Language**: Use urgency language sparingly and ensure that it is genuine to maintain trust with the recipient.
5. **Technical Fixes**: Remove the `maximum-scale=1` meta tag and ensure that text-size-adjust suppression is scoped only to elements with fixed font sizes.

By addressing these issues, you can improve the overall user experience and engagement with the email.
