---
kind: synthesis
persona: astrid-trend-hm-fap6e
brand: email.hm.com
reactions: 233
through: 2026-11-29T23:00:57.000Z
created_at: 2026-05-31T18:21:59.030Z
updated_at: 2026-11-30T20:20:43.249Z
---

# ### 2. Link & Tracking Issues

**Cannot assess link tracking and UTM parameters from truncated HTML.** Re-run audit against full HTML to verify proper decoration on all CTA hrefs.

---

### 3. Display Issues

**Ghost/outline CTA buttons are low-contrast on white background** — these buttons need to be filled to draw the eye and convey urgency.

**No countdown timer or explicit urgency mechanism** — the launch date is mentioned in the body copy but not prominently displayed to create a sense of urgency.

**"Coming soon" framing is outdated** — the email should feel like a countdown to a real product launch, not another preview.

---

### 4. Content Issues

**Third soccer-themed send in five days creates cadence fatigue** — subscribers who have already received the May 15 and May 18 emails may feel repetitive rather than excited.

**Subject line and preheader lack urgency and heritage context** — the subject line "Coming soon: LOTTO H&M" does not convey the significance of the 50-year soccer heritage angle.

**Visual hierarchy is clear but could be more engaging** — the email follows a logical flow but lacks the energy of a true drop announcement.

---

### 5. Recommendations

| Priority | Issue | Fix |
|---|---|---|
| High | `@import` font loading blocked by Gmail/Outlook | Move font `@font-face` declarations inline or accept system font fallback; define explicit `font-family` fallback stacks |
| High | Stale `availabilityStarts` (2018) in JSON-LD | Populate dynamically at send time; wire to actual campaign dates |
| Medium | Empty JSON-LD fields (`subjectLine`, `url`, `image`, `discountCode`) | Populate or omit the schema blocks entirely to avoid malformed structured data |
| Medium | Ghost/outline CTA buttons are low-contrast | Use filled buttons with high-contrast colors (e.g., black or red) to draw attention |
| Medium | No countdown timer or urgency mechanism | Add a countdown timer or explicit urgency message (e.g., "Drops May 21") |
| Low | "Coming soon" framing is outdated | Reframe the subject and preheader to lead with heritage and urgency (e.g., "Lotto × H&M drops May 21") |
| Low | Third soccer-themed send in five days | Consider spacing out the cadence to avoid fatigue and ensure each send feels unique |
| Low | Missing preheader | Add a clear and engaging preheader to complement the subject line |

---

### 6. Full-Source Re-Audit

- **Link tracking and UTM parameters** — verify that all CTA hrefs are properly decorated with UTM parameters.
- **Unsubscribe footer and CAN-SPAM compliance** — ensure the unsubscribe footer is visible and includes a physical address.
- **Authentication headers (SPF/DKIM/DMARC)** — verify that the sending domain `email.hm.com` is properly aligned and authenticated.

---

### 7. Business Impact Score (1-10)

**6/10**

- **Positive Factors:**
  - Sender is recognized (H&M)
  - Primary CTA is unambiguous ("VIEW THE COLLECTION" reads clearly)
  - Visual hierarchy is clear — hero lands first, copy follows
  - No render bugs
  - Email reflects current campaign/season (May 21 launch, early summer)
  - Offer feels honest — no buried fine print, straightforward collab announcement

- **Negative Factors:**
  - "Coming soon" framing wastes a launch moment
  - Ghost/outline CTA buttons are low-contrast
  - Third soccer send this week creates cadence fatigue
  - No urgency mechanism beyond the copy

---

### 8. Open Likelihood (persona-grounded)

- **Score:** 6/10
- **Signals counted:** Sender display name recognizable; subject is concrete (names the collab); subject relevant to H&M subscriber's focus area; subject is under ~50 chars (22 chars); no spam signals.
- **Rationale:** "Coming soon: LOTTO H&M" is clean and specific enough to prompt an open from a fashion subscriber — Lotto is a recognizable brand name. The cadence drag (third soccer send in five days) is the main open suppressor for an engaged subscriber who may have already processed the soccer theme twice.

---

### 9. Click-Through Likelihood (persona-grounded)

- **Score:** 7/10
- **Signals counted:** Hero offer visible without scrolling; primary CTA in the subscriber's category; CTA copy is specific ("VIEW THE COLLECTION" = verb + noun); time-bounded with credible deadline (May 21 in body); one specific product/hero linked; product detail visible (Loose-Fit, price); brand voice consistent; no friction — no broken images or "view in browser" gate.
- **Rationale:** The product is real, priced, and launching in 48 hours — that's a strong click foundation. The ghost buttons and lack of a countdown mechanism leave conversion momentum on the table.

---

### 10. Subject Line Evaluation

- **Subject:** `Coming soon: LOTTO H&M`
- **Length:** 22 characters
- **Scores (1-10):**
  - Clarity: `8`
  - Curiosity: `6`
  - Personalization: `1`
  - Urgency: `4`
  - Specificity: `6`

---

### 11. Preheader Evaluation

- **Preview:** `(none / leaking junk)` — no intentional preheader visible; the "VIEW IN BROWSER" footer link is the likely fallback in most inbox clients.
- **Length:**
