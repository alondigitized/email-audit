---
kind: synthesis
persona: bree-stuffed-buildabear-fap6e
brand: ebuildabear.com
reactions: 165
through: 2026-12-15T13:10:35.000Z
created_at: 2026-06-13T18:20:23.336Z
updated_at: 2026-12-17T20:20:14.319Z
---

# It looks like the technical audit for the Build-A-Bear "Summer Collection" email has identified several critical issues 

### 1. Technical Summary
The audit highlights several malformed HTML/CSS constructs that degrade rendering in Outlook and some mobile clients. The most critical issues are:
- A typo in the `X-UA-Compatible` meta tag.
- Malformed VML XML in the Outlook conditional block.

### 2. Link & Tracking Issues
- **Sending Domain Flag:** The `From` address uses `buildabear@ebuildabear.com`. Ensure that SPF, DKIM, and DMARC are properly configured for `ebuildabear.com`.
- **UTM Parameters:** Verify that all links in the email include UTM parameters and that the redirect chain is intact.

### 3. Rendering & Accessibility
#### Critical Issues
- **Broken X-UA-Compatible Meta Tag:**
  ```html
  <meta http-equiv="X-UA-Compatible" Aontent="IE=edge" />
  ```
  **Fix:** Correct the typo to `content`.
  ```html
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  ```

- **Malformed VML XML:**
  ```html
  <o:PixelsPerInch>96</o:PixelsPerInch></o:PixelsPerInch>
  </o:OfficeDocumentSettings></o:OfficeDocumentSettings>
  ```
  **Fix:** Remove the redundant closing tags.
  ```html
  <o:PixelsPerInch>96</o:PixelsPerInch>
  </o:OfficeDocumentSettings>
  ```

#### Non-Critical Issues
- **Invalid CSS Shorthand:**
  ```css
  #table-container { border: 10px; border-radius: 20px 20px 20px 20px !important; }
  ```
  **Fix:** Specify the border style.
  ```css
  #table-container { border: 10px solid #color; border-radius: 20px !important; }
  ```

- **Non-standard CSS Property Casing:**
  ```css
  p { Margin: 0px !important; Padding: 0px !important; }
  ```
  **Fix:** Use lowercase.
  ```css
  p { margin: 0px !important; padding: 0px !important; }
  ```

- **Redundant Duplicate Rule:**
  ```css
  .gmailfix { display: none; display: none !important; }
  ```
  **Fix:** Remove the redundant rule.
  ```css
  .gmailfix { display: none !important; }
  ```

- **Mobile-only Definition:**
  Ensure that `.shop-now-button` is defined both in mobile and desktop styles if it is used in desktop markup.

- **Trailing Whitespace:**
  ```html
  <title>Build-A-Bear </title>
  ```
  **Fix:** Remove the trailing space.
  ```html
  <title>Build-A-Bear</title>
  ```

### 4. Personalization & Merge Tokens
- Verify that all merge tokens are correctly implemented in the email body.

### 5. Compliance (CAN-SPAM, Unsubscribe, Authentication)
- **Unsubscribe Link and Physical Mailing Address:**
  Ensure that these are present in the footer of the email.

- **Preheader Implementation:**
  Confirm that the preheader text is correctly double-suppressed and does not leak into the body.

- **Authentication:**
  Verify that SPF, DKIM, and DMARC are properly set up for the sending domain.

### Actionable Steps
1. **Correct the `X-UA-Compatible` meta tag** to ensure proper rendering in older browsers.
2. **Fix the VML XML** to ensure Outlook renders the email correctly.
3. **Update CSS shorthand** to ensure proper border rendering.
4. **Standardize CSS property casing** to ensure compatibility across different email clients.
5. **Remove redundant CSS rules** to clean up the template.
6. **Ensure mobile-only definitions** are properly handled in desktop styles.
7. **Remove trailing whitespace** in the `<title>` tag.
8. **Verify merge tokens** in the email body.
9. **Ensure CAN-SPAM compliance** by adding the unsubscribe link and physical mailing address.
10. **Verify authentication setup** for the sending domain.

By addressing these issues, the email will render consistently across different email clients and comply with necessary standards, improving overall deliverability and user experience.
