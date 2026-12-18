# Bug Report

**Title:** [Login] Blank page appears when clicking Login with an empty password

**Environment:** Windows 11, Chrome 158, https://actp1.csc.edu.vn/

**Preconditions:**
- The login page is accessible.
- A username has been entered in the Username field.
- The Password field is empty.

**Steps to Reproduce:**
1. Open https://actp1.csc.edu.vn/ in Chrome 158 on Windows 11.
2. Enter a username in the Username field.
3. Leave the Password field empty.
4. Click Login.

**Actual Result:** A blank page is displayed.

**Expected Result:** An error message asks the user to enter a password.

**Severity / Priority:** Minor / Medium — the missing-password validation flow fails, but users can retry after entering a password.

**Attachments:** None provided.
