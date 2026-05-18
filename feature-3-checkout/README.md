# Feature 3: Checkout Flow

## 1. Requirement Analysis

### Test Objective

- Validate that the checkout funnel enforces strict form validation on shipping information, preventing empty or incomplete submissions.
- Ensure the system accurately calculates item subtotal, tax, and final order total according to business rules.
- Confirm that successfully placing an order resets the global cart state (clears to 0).

### Acceptance Criteria

**AC 1 — Negative Path: Form Validation**
- Condition: User lands on checkout info page (`/checkout-step-one.html`)
- Expected: System blocks navigation and displays a specific error per missing field:
  - First Name missing → `Error: First Name is required`
  - Last Name missing → `Error: Last Name is required`
  - Postal Code missing → `Error: Postal Code is required`

![Checkout form](assets/ac1-checkout-form.png)

**AC 2 — Positive Path: Financial Calculation Accuracy**
- Condition: User fills form correctly and arrives at checkout overview (`/checkout-step-two.html`)
- Expected: System accurately computes:
  - **Item Total** = sum of all cart item prices
  - **Tax** = 8% of Item Total (rounded)
  - **Order Total** = Item Total + Tax

![Checkout overview](assets/ac2-checkout-overview.png)

**AC 3 — Positive Path: Order Finalization & State Reset**
- Condition: User clicks "Finish" on the overview page.
- Expected: System redirects to `/checkout-complete.html`, displays `"Thank you for your order!"`, and **clears the cart badge to 0**.

![Checkout complete](assets/ac3-checkout-complete.png)
![Back home state reset](assets/ac3-back-home.png)

---

## 2. Test Cases

- [Test Design](./test-design.csv) — 3 test cases (TC_011–TC_013)
- [Test Execution](./test-execution.csv) — Results with actual outcomes and evidence

| TC ID | Title | Technique | Priority | Result |
|---|---|---|---|---|
| TC_011 | Negative Path — Empty Form Submission | Boundary Value Analysis (Blank Fields) | High | ✅ Pass |
| TC_012 | Negative Path — Missing Postal Code | Equivalence Partitioning (Invalid Combo) | High | ✅ Pass |
| TC_013 | Positive Path — Financial Calculation | Logic Testing — Calculation Matrix | High | ✅ Pass |

**Evidence — TC_011 (Empty form validation):**

![Empty form validation](assets/tc011-empty-form-validation.png)

**Evidence — TC_012 (Postal code validation):**

![Postal code validation](assets/tc012-postal-code-validation.png)

**Evidence — TC_013 (Financial calculation: $29.99 + $9.99 = $39.98, Tax 8% = $3.20, Total = $43.18):**

![Financial calculation](assets/tc013-financial-calculation.png)

---

## 3. Test Sign-off

| Field | Detail |
|---|---|
| **Feature** | Checkout Flow |
| **Total TCs Designed** | 3 |
| **Pass** | 3 / 3 (100%) |
| **Fail** | 0 |
| **Sign-off Status** | ✅ Signed Off |

**Recommendation:** All checkout form validation, financial calculation, and order state reset flows are functioning correctly. No defects found. Feature is ready for production.
