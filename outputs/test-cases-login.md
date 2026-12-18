# Login Feature Test Cases

## Feature Summary

Test the login form at https://actp1.csc.edu.vn/, which contains Username and Password fields and a Login button. Coverage includes successful and unsuccessful login attempts, boundary inputs, and basic form usability.

## Assumptions to Confirm

- The test environment provides two active accounts: `qa_login_active01` / `TestPass!2026` and `qa_login_active02` / `TestPass!2026`. These are illustrative test fixtures, not verified credentials; replace them with provisioned test accounts before execution.
- A successful login takes the user to an authenticated page or area.
- A failed login does not create an authenticated session and displays an appropriate error or validation message. Exact message text is unspecified.
- No specifications were provided for whitespace handling, maximum field lengths, or Enter-key submission. Related expectations are noted as assumptions.

## Summary

| ID | Title | Priority |
|---|---|---|
| TC_LOGIN_001 | Verify login succeeds with the first active test account | High |
| TC_LOGIN_002 | Verify login succeeds with the second active test account | Medium |
| TC_LOGIN_003 | Verify the form can be submitted with the Enter key | Medium |
| TC_LOGIN_004 | Verify an unknown username cannot log in | High |
| TC_LOGIN_005 | Verify an incorrect password cannot log in | High |
| TC_LOGIN_006 | Verify login is rejected when both fields are empty | High |
| TC_LOGIN_007 | Verify whitespace-only credentials are not accepted | Medium |
| TC_LOGIN_008 | Verify very long credentials are handled without an application error | Medium |
| TC_LOGIN_009 | Verify the password field masks entered characters | Medium |
| TC_LOGIN_010 | Verify the login form controls are visible and usable | High |

## Detailed Test Cases

### Positive

#### TC_LOGIN_001

| Field | Details |
|---|---|
| ID | TC_LOGIN_001 |
| Title | Verify login succeeds with the first active test account |
| Priority | High |
| Preconditions | The login page loads. The fixture account `qa_login_active01` is active and not locked. |
| Test Steps | 1. Open https://actp1.csc.edu.vn/.<br>2. Enter `qa_login_active01` in Username.<br>3. Enter `TestPass!2026` in Password.<br>4. Click Login. |
| Test Data | Username: `qa_login_active01`<br>Password: `TestPass!2026` |
| Expected Result | Login succeeds and the user is taken to an authenticated page or area. |

#### TC_LOGIN_002

| Field | Details |
|---|---|
| ID | TC_LOGIN_002 |
| Title | Verify login succeeds with the second active test account |
| Priority | Medium |
| Preconditions | The login page loads. The fixture account `qa_login_active02` is active and not locked. |
| Test Steps | 1. Open https://actp1.csc.edu.vn/.<br>2. Enter `qa_login_active02` in Username.<br>3. Enter `TestPass!2026` in Password.<br>4. Click Login. |
| Test Data | Username: `qa_login_active02`<br>Password: `TestPass!2026` |
| Expected Result | Login succeeds and the user is taken to an authenticated page or area. |

#### TC_LOGIN_003

| Field | Details |
|---|---|
| ID | TC_LOGIN_003 |
| Title | Verify the form can be submitted with the Enter key |
| Priority | Medium |
| Preconditions | The fixture account `qa_login_active01` is active. Enter-key submission is an assumption to confirm. |
| Test Steps | 1. Open the login page.<br>2. Enter `qa_login_active01` in Username.<br>3. Enter `TestPass!2026` in Password.<br>4. With focus in Password, press Enter. |
| Test Data | Username: `qa_login_active01`<br>Password: `TestPass!2026` |
| Expected Result | If Enter-key submission is supported, the form is submitted once and login succeeds. |

### Negative

#### TC_LOGIN_004

| Field | Details |
|---|---|
| ID | TC_LOGIN_004 |
| Title | Verify an unknown username cannot log in |
| Priority | High |
| Preconditions | The login page loads. `no_such_user_2026` does not exist in the test environment. |
| Test Steps | 1. Open the login page.<br>2. Enter `no_such_user_2026` in Username.<br>3. Enter `TestPass!2026` in Password.<br>4. Click Login. |
| Test Data | Username: `no_such_user_2026`<br>Password: `TestPass!2026` |
| Expected Result | Login is rejected, no authenticated session is created, and an appropriate error message is displayed. |

#### TC_LOGIN_005

| Field | Details |
|---|---|
| ID | TC_LOGIN_005 |
| Title | Verify an incorrect password cannot log in |
| Priority | High |
| Preconditions | The fixture account `qa_login_active01` exists and is active. |
| Test Steps | 1. Open the login page.<br>2. Enter `qa_login_active01` in Username.<br>3. Enter `WrongPass!2026` in Password.<br>4. Click Login. |
| Test Data | Username: `qa_login_active01`<br>Password: `WrongPass!2026` |
| Expected Result | Login is rejected, no authenticated session is created, and an appropriate error message is displayed. |

#### TC_LOGIN_006

| Field | Details |
|---|---|
| ID | TC_LOGIN_006 |
| Title | Verify login is rejected when both fields are empty |
| Priority | High |
| Preconditions | The login page loads. |
| Test Steps | 1. Open the login page.<br>2. Leave Username and Password empty.<br>3. Click Login. |
| Test Data | Username: empty<br>Password: empty |
| Expected Result | Login does not proceed; the form requests the missing values or displays validation feedback, and no authenticated session is created. |

### Boundary

#### TC_LOGIN_007

| Field | Details |
|---|---|
| ID | TC_LOGIN_007 |
| Title | Verify whitespace-only credentials are not accepted |
| Priority | Medium |
| Preconditions | The login page loads. Whitespace handling is not specified. |
| Test Steps | 1. Open the login page.<br>2. Enter three spaces (`   `) in Username.<br>3. Enter three spaces (`   `) in Password.<br>4. Click Login. |
| Test Data | Username: `   `<br>Password: `   ` |
| Expected Result | Whitespace-only values do not authenticate the user; validation or an appropriate error is displayed and no authenticated session is created. |

#### TC_LOGIN_008

| Field | Details |
|---|---|
| ID | TC_LOGIN_008 |
| Title | Verify very long credentials are handled without an application error |
| Priority | Medium |
| Preconditions | The login page loads. No maximum field lengths are specified. |
| Test Steps | 1. Open the login page.<br>2. Enter 256 consecutive `u` characters in Username.<br>3. Enter 1,024 consecutive `P` characters in Password.<br>4. Click Login. |
| Test Data | Username: `u` repeated 256 times<br>Password: `P` repeated 1,024 times |
| Expected Result | The application handles the submission without hanging or displaying an application error. The values do not authenticate unless they match a valid account. If length limits apply, validation identifies the field that needs correction. |

### UI/UX and Validation

#### TC_LOGIN_009

| Field | Details |
|---|---|
| ID | TC_LOGIN_009 |
| Title | Verify the password field masks entered characters |
| Priority | Medium |
| Preconditions | The login page loads. |
| Test Steps | 1. Open the login page.<br>2. Enter `TestPass!2026` in Password.<br>3. Observe the value displayed in the Password field. |
| Test Data | Password: `TestPass!2026` |
| Expected Result | The password is masked and is not displayed as plain text in the field. |

#### TC_LOGIN_010

| Field | Details |
|---|---|
| ID | TC_LOGIN_010 |
| Title | Verify the login form controls are visible and usable |
| Priority | High |
| Preconditions | The login page loads in a supported browser. |
| Test Steps | 1. Open https://actp1.csc.edu.vn/.<br>2. Check for the Username field, Password field, and Login button.<br>3. Use a mouse or keyboard to focus each control. |
| Test Data | No login data required. |
| Expected Result | All three controls are visible and operable; none is obscured in a way that prevents interaction. |
