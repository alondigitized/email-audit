---
kind: synthesis
persona: ines-counter-department-store-fap6e
brand: e.neimanmarcus.com
reactions: 410
through: 2026-12-03T22:13:20.000Z
created_at: 2026-05-25T18:21:08.211Z
updated_at: 2026-12-04T20:21:42.387Z
---

# It looks like you've provided a detailed review of an email campaign from Neiman Marcus, along with technical audit note

### Technical Audit Summary

**From:** NeimanMarcus@e.neimanmarcus.com  
**ESP:** Salesforce Marketing Cloud (AMPscript)

**Issues Identified:**
1. **Compliance Warnings:**
   - Missing `List-Unsubscribe` headers
   - Unknown DKIM/SPF status
2. **AMPscript Variable Defects:**
   - Potential identity tracking issues
   - Potential campaign attribution issues

**Link & Tracking Issues:**
- 36 click-redirect links skipped by QA probe (destination URLs and UTM parameters)

### Action Items

1. **Address Compliance Warnings:**
   - Ensure `List-Unsubscribe` headers are included in all emails.
   - Verify and update DKIM/SPF records to ensure proper authentication.

2. **AMPscript Variable Defects:**
   - Review and fix AMPscript variables to ensure proper identity tracking and campaign attribution.

3. **Link & Tracking Issues:**
   - Investigate and validate the destination URLs and UTM parameters for the 36 click-redirect links.
   - Ensure all links are correctly tracked and UTM parameters are consistent and accurate.

### Additional Recommendations

1. **Optimize Email Cadence:**
   - Avoid sending multiple emails within a short timeframe (e.g., six emails in 48 hours) to prevent fatigue and improve open rates.

2. **Improve CTAs and Urgency:**
   - Pair the "Apply Now" CTA with an earn incentive (e.g., "Earn double points on your first purchase by May 25").
   - Use more specific and compelling secondary CTAs (e.g., "See What Circle 5 Unlocks").

3. **Segmentation Improvements:**
   - Segment the email list to send the "Check Your Status" version to existing members and the "Apply Now" version to non-members.

4. **Visual and Content Enhancements:**
   - Ensure the email renders cleanly without overlapping text or broken images.
   - Use clear and specific language in the subject and preheader to improve open likelihood.

By addressing these technical and content-related issues, Neiman Marcus can improve the overall performance and effectiveness of their email campaigns.
