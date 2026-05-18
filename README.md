# Manual Testing Case Study — Swag Labs

A structured manual testing project covering 3 core features of [Swag Labs](https://www.saucedemo.com/) (saucedemo.com), a practice e-commerce application for QA skill demonstration.

**Test Type:** Manual Testing (Black-box)
**Environment:** Production / Live — Chrome / Windows
**Total Test Cases:** 13
**Pass Rate:** 12 / 13 (92.3%)
**Defects Found:** 1

---

## Project Structure

| Feature | Test Cases | Pass | Fail | Bug |
|---|---|---|---|---|
| [Feature 1: Authentication & Login](./feature-1-authentication/) | 5 | 4 | 1 | BUG_001 |
| [Feature 2: Inventory](./feature-2-inventory/) | 5 | 5 | 0 | — |
| [Feature 3: Checkout Flow](./feature-3-checkout/) | 3 | 3 | 0 | — |

---

## Defect Summary

| Bug ID | Feature | Severity | Priority | Status |
|---|---|---|---|---|
| BUG_001 | Authentication & Login | Major | High | Conditional Sign-off |

**BUG_001:** `performance_glitch_user` login exceeds the 3-second SLA — actual response time measured at >5 seconds. Core user flows (standard_user) are unaffected. Full details in [Feature 1](./feature-1-authentication/README.md).

---

## Test Artifacts

Each feature folder contains:
- `README.md` — Requirement analysis, acceptance criteria, bug report, retest & sign-off
- `test-design.csv` — Test cases with techniques (Equivalence Partitioning, BVA, State Transition, etc.)
- `test-execution.csv` — Execution results with actual results and evidence references
- `assets/` — Screenshots as evidence

---

## Skills Demonstrated

- Requirement analysis and acceptance criteria decomposition
- Test case design using: Equivalence Partitioning, Boundary Value Analysis, State Transition Testing, Use Case Testing, Integration Testing
- Test execution and defect reporting
- Retest & regression test planning
- Test sign-off with conditional recommendation
