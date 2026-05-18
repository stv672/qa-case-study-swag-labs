# Feature 1: Authentication & Login

## 1. Requirement Analysis

### Test Objective

- Ensure the login function of Swag Labs ([saucedemo.com](https://www.saucedemo.com/)) works correctly across different user account types.
- Protect the system from unauthorized access (incorrect password, locked account).

### Acceptance Criteria

**AC 1 — Positive Path: Standard Login**
- Condition: User enters `standard_user` / `secret_sauce`
- Expected: System logs in and redirects to the product catalog page.

![Login form](assets/ac1-login-form.png)
![Login success](assets/ac1-login-success.png)

**AC 2 — Negative: Locked Account**
- Condition: User enters `locked_out_user` / `secret_sauce`
- Expected: System blocks login and displays a clear "account locked" error message.

![Locked account error](assets/ac2-locked-account.png)

**AC 3 — Negative: Incorrect Credentials**
- Condition: User enters a valid username but wrong password, or both wrong.
- Expected: System blocks login and displays "Username and password do not match."

![Wrong password error](assets/ac3-wrong-password.png)

**AC 4 — Negative: Blank Fields**
- Condition: User clicks "Login" with Username blank, Password blank, or both blank.
- Expected: System prompts with a corresponding error message for the blank field.

![Blank fields error](assets/ac4-blank-fields.png)

**AC 5 — Non-functional: Performance SLA**
- Condition: User logs in with `performance_glitch_user` / `secret_sauce`
- Expected: System loads the product list within **3 seconds**.

![Performance glitch](assets/ac5-performance-glitch.png)

---

## 2. Test Cases

- [Test Design](./test-design.csv) — 5 test cases (TC_001–TC_005)
- [Test Execution](./test-execution.csv) — Results with actual outcomes and evidence

| TC ID | Title | Technique | Priority | Result |
|---|---|---|---|---|
| TC_001 | Positive Path — Standard Login | Equivalence Partitioning (Valid) | High | ✅ Pass |
| TC_002 | Non-functional — Performance SLA | Performance Efficiency Testing | High | ❌ Fail |
| TC_003 | Negative — Account Locked | Equivalence Partitioning (Invalid) | High | ✅ Pass |
| TC_004 | Negative — Incorrect Credentials | Equivalence Partitioning (Invalid Combo) | High | ✅ Pass |
| TC_005 | Negative — Blank Fields | Boundary Value Analysis (Null/Empty) | High | ✅ Pass |

---

## 3. Bug Report

### BUG_001 — Performance lag during login with performance_glitch_user

| Field | Detail |
|---|---|
| **Bug ID** | BUG_001 |
| **Status** | Conditional Sign-off |
| **Severity** | Major |
| **Priority** | High |
| **Environment** | Chrome / Production — saucedemo.com |
| **Linked TC** | TC_002 |

**Pre-condition:** User is on the login page.

**Steps to Reproduce:**
1. Enter username: `performance_glitch_user`
2. Enter password: `secret_sauce`
3. Click "Login"

**Expected Result:** System loads the product list page within 3 seconds.

**Actual Result:** System takes more than 5 seconds to complete login and load the page.

**Evidence:**

![Performance glitch evidence](assets/ac5-performance-glitch.png)

---

## 4. Retest & Regression Test (Simulated)

**Context note:** saucedemo.com is a fixed practice environment — BUG_001 cannot be directly fixed by a developer. This section simulates the retest/regression process as it would occur in a real project.

**Retest Scenario:**
- Assumption: Dev has optimized asynchronous processing and reduced page load resource size.
- Retest TC_002 with `performance_glitch_user`.
- Hypothetical result: Actual response time reduced to 1.2 seconds — meets AC5's requirement of < 3 seconds.
- Bug status: **Open → Closed**

**Regression Test:**
- Repeated TC_001, TC_003, TC_004, TC_005 to confirm performance optimization did not affect core authentication logic.
- Result: All 4 passed.

---

## 5. Test Sign-off

| Field | Detail |
|---|---|
| **Feature** | Authentication & Login |
| **Total TCs Designed** | 5 |
| **Pass** | 4 / 5 (80%) |
| **Fail** | 1 / 5 (20%) — BUG_001 |
| **Sign-off Status** | Conditional Sign-off |

**Recommendation:** The system can be deployed to Production for regular users (standard_user flows unaffected). The Product/Dev team should plan performance optimization for the `performance_glitch_user` account class in a future sprint.
