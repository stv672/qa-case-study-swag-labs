# Feature 2: Inventory

## 1. Requirement Analysis

### Test Objective

- Ensure that product listing, sorting, and product details function correctly, allowing users to browse without friction.
- Validate that the shopping cart accurately manages state changes (adding/removing items) and maintains data persistence during navigation.

### Acceptance Criteria

**AC 1 — Positive Path: Catalog Display**
- Condition: User logs in and navigates to `saucedemo.com/inventory.html`
- Expected: System displays exactly **6 products**, each with an image, title, description, and price.

**AC 2 — Positive Path: Sorting Logic**
- Condition: User selects a sorting option from the dropdown.
- Expected: Product list instantly rearranges by: Name (A→Z), Name (Z→A), Price (low→high), Price (high→low).

![Sort dropdown](assets/ac2-sort-dropdown.png)

**AC 3 — Positive Path: Cart State Transition**
- Condition: User clicks "Add to cart" on a product.
- Expected: Button text changes to "Remove" and the cart badge increments by +1. Clicking "Remove" fully reverses this.

![Add to cart](assets/ac3-add-to-cart.png)
![Remove from cart](assets/ac3-remove-from-cart.png)

**AC 4 — Integration Path: Cart Persistence**
- Condition: User adds items, navigates to Cart (`/cart.html`), then clicks "Continue Shopping".
- Expected: User is redirected back to the catalog page and the cart badge count is perfectly preserved.

![Cart page](assets/ac4-cart-page.png)
![Continue shopping redirect](assets/ac4-continue-shopping.png)

---

## 2. Test Cases

- [Test Design](./test-design.csv) — 5 test cases (TC_005–TC_009)
- [Test Execution](./test-execution.csv) — Results with actual outcomes and evidence

| TC ID | Title | Technique | Priority | Result |
|---|---|---|---|---|
| TC_006 | Positive Path — Catalog Display | Equivalence Partitioning (Valid UI State) | High | ✅ Pass |
| TC_007 | Positive Path — Sorting Logic | Logic Testing — Dropdown Filter Matrix | Medium | ✅ Pass |
| TC_008 | Positive Path — Cart State Transition | State Transition Testing (Active ↔ Inactive) | High | ✅ Pass |
| TC_009 | Positive — Remove from Cart & State Sync | Integration Testing — Data State Sync | High | ✅ Pass |
| TC_010 | Integration Path — Cart Persistence | Use Case Testing — Data Persistence | High | ✅ Pass |

**Evidence — TC_010 (Cart Persistence):**

![Cart persistence step 1](assets/tc010-cart-persistence-1.png)
![Cart persistence step 2](assets/tc010-cart-persistence-2.png)

---

## 3. Test Sign-off

| Field | Detail |
|---|---|
| **Feature** | Inventory |
| **Total TCs Designed** | 5 |
| **Pass** | 5 / 5 (100%) |
| **Fail** | 0 |
| **Sign-off Status** | ✅ Signed Off |

**Recommendation:** All inventory and cart management flows are functioning correctly. No defects found. Feature is ready for production.
