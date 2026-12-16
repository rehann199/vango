# Engineering Challenges

Outcomes describe intended behaviour of the design; no metrics are claimed.

---

## 1. Fair negotiation with limits

**Problem**
Open haggling lets either side drift far from a reasonable fare.

**Engineering approach**
Offers are constrained to a band the administrator controls.

**Trade-offs**
Some agreements outside the band are not possible.

**Outcome**
Both sides negotiate within known limits.

---

## 2. One app for four roles

**Problem**
Separate apps would triple the maintenance.

**Engineering approach**
Roles share one codebase with role-specific navigation and server-side rules.

**Trade-offs**
Every change has to be checked across roles.

**Outcome**
Behaviour stays consistent between them.

---

## 3. A sample mode that cannot touch live data

**Problem**
Showing the product should not create real bookings.

**Engineering approach**
A seeded sample mode sits beside the live mode.

**Trade-offs**
Two data paths to maintain.

**Outcome**
The product can be explored safely.
