# Business Logic Vulnerabilities

> A deep-dive guide for ethical hacking students. Covers what business logic flaws are, why they're overlooked, how they're responsibly tested, and how to prevent them.

---

## Table of Contents

1. [Overview](#overview)
2. [Why This Category Is Different](#why-this-category-is-different)
3. [Classification](#classification)
4. [Common Categories of Business Logic Flaws](#common-categories-of-business-logic-flaws)
5. [Real-World Impact](#real-world-impact)
6. [How To Test For Business Logic Flaws (Methodology)](#how-to-test-for-business-logic-flaws-methodology)
7. [Code Walkthrough: Flawed vs Correct Order of Operations](#code-walkthrough-flawed-vs-correct-order-of-operations)
8. [Prevention Checklist (For Developers)](#prevention-checklist-for-developers)
9. [Tools Used By Professionals](#tools-used-by-professionals)
10. [Legal & Ethical Notice](#legal--ethical-notice)
11. [References & Further Reading](#references--further-reading)

---

## Overview

A **business logic vulnerability** is a flaw in the *rules and sequence* of how an application is supposed to work — not in its code syntax, not in its encryption, not in its input validation. The code runs exactly as written; it's just that **what it was written to do is wrong, or can be done in an order the developers never anticipated.**

This is the category most beginners dismiss as "not real hacking" because there's no injection, no malware, no buffer overflow — just someone noticing: *"what happens if I do these steps in a different order, or skip one, or repeat one?"*

**Classic example:** A checkout page applies a discount code *before* checking whether the user already redeemed it. Refreshing the discount-application step repeatedly stacks the same code multiple times.

---

## Why This Category Is Different

| Technical Vulnerability (e.g. SQLi) | Business Logic Vulnerability |
|---|---|
| Breaks an assumption about *input* | Breaks an assumption about *workflow/sequence* |
| Usually caught by scanners | Scanners almost never catch these |
| Fixed by sanitizing/validating input | Fixed by re-designing the process/state machine |
| Same bug reproducible across many apps | Unique to each application's specific logic |

This is exactly why it's underrated content — it rewards **reading the product's actual behavior carefully**, not running a tool.

---

## Classification

| Field | Value |
|---|---|
| CWE | CWE-840: Business Logic Errors (umbrella category) |
| OWASP Category | Often cross-cuts A04:2021 – Insecure Design |
| Attack Complexity | Varies — some trivial, some require deep product understanding |
| Privilege Required | Usually just a normal user account |
| Typical Discovery Method | Manual, careful exploration of multi-step flows |

---

## Common Categories of Business Logic Flaws

1. **Order-of-operations bugs** — a step that should happen *after* a check actually happens *before* it (e.g., applying a coupon before validating it's single-use).
2. **Race conditions in workflows** — submitting the same request multiple times in parallel (e.g., two simultaneous "redeem gift card" requests) before the server has finished updating the balance from the first one.
3. **Price/quantity manipulation** — negative quantities, modifying price fields client-side when the server trusts the client's number instead of recalculating it.
4. **State-skipping** — jumping directly to a later step of a multi-step flow (e.g., going straight to the "payment confirmed" page without ever paying, if the app doesn't verify server-side that payment actually happened).
5. **Rate-limit/workflow abuse** — actions meant to happen once (free trial signup, referral bonus, password reset) being repeatable by changing an unrelated parameter (new email alias, different session).
6. **Trust boundary confusion** — trusting a value that was only ever meant to be *informational*, like a client-side computed total, as if it were *authoritative*.

---

## Real-World Impact

Publicly disclosed business logic issues have included:

- E-commerce sites where **coupon codes could be stacked** by resubmitting a form, resulting in free or massively discounted orders
- Gift card / wallet systems vulnerable to **race conditions**, allowing a balance to be redeemed twice by firing two requests at almost the same instant
- Signup flows where a **"free trial" could be repeated indefinitely** using disposable email aliases, draining a company's promotional budget
- Hotel/flight booking systems allowing a **price to be locked in at an old rate** by manipulating which step of checkout sets the final price

None of these require a single exploit payload — just understanding the workflow better than the people who built it.

---

## How To Test For Business Logic Flaws (Methodology)

This is how it's approached responsibly, on **your own test environment or an authorized target**:

1. **Map the entire multi-step flow** first — write down every step, every state transition, every parameter that changes between steps.
2. **Ask "what if I do this out of order?"** — can you request step 4 before step 2? Does the server check, or does it just trust that the client followed the UI in order?
3. **Ask "what if I do this twice, at the same time?"** — fire two identical requests (e.g., with a tool like Burp's "Repeater" + "Turbo Intruder") to test for race conditions on anything involving balances, inventory, or one-time codes.
4. **Ask "what if I change a value the client shouldn't control?"** — intercept the request and modify quantities, prices, or IDs that logically should be server-calculated, and see if the server blindly trusts them.
5. **Ask "what if I use a trick to make a 'one-time' thing look new?"** — email aliasing (`name+1@gmail.com`, `name+2@gmail.com`), new session/cookie, different but related account.
6. **Document the exact sequence** that triggers the flaw — for business logic bugs, the "proof" is almost always a precise step-by-step reproduction, not a payload.

---

## Code Walkthrough: Flawed vs Correct Order of Operations

**❌ Flawed (coupon applied before validation):**

```javascript
app.post('/checkout/apply-coupon', async (req, res) => {
  const { code, orderId } = req.body;
  const order = await Order.findById(orderId);

  order.discount = calculateDiscount(code); // applied immediately
  await order.save();

  const coupon = await Coupon.findOne({ code });
  if (coupon.alreadyUsedBy(req.user.id)) {
    // too late — discount was already saved above
    return res.status(400).json({ error: 'Coupon already used' });
  }

  res.json({ success: true, order });
});
```

**✅ Correct order — validate fully, then apply, inside an atomic transaction:**

```javascript
app.post('/checkout/apply-coupon', async (req, res) => {
  const { code, orderId } = req.body;

  const session = await db.startSession();
  session.startTransaction();

  const coupon = await Coupon.findOne({ code }).session(session);

  if (!coupon || coupon.alreadyUsedBy(req.user.id) || coupon.isExpired()) {
    await session.abortTransaction();
    return res.status(400).json({ error: 'Invalid or already-used coupon' });
  }

  const order = await Order.findById(orderId).session(session);
  order.discount = calculateDiscount(coupon);
  coupon.markUsedBy(req.user.id);

  await order.save({ session });
  await coupon.save({ session });
  await session.commitTransaction();

  res.json({ success: true, order });
});
```

The fix isn't a "security library" — it's **re-ordering validation before action, and wrapping the whole thing in a transaction** so two simultaneous requests can't both pass the check before either one saves.

---

## Prevention Checklist (For Developers)

- [ ] For every multi-step flow, diagram the intended state machine and explicitly reject requests that skip or reorder states
- [ ] Treat all client-sent prices, totals, and quantities as **suggestions** — always recalculate authoritative values server-side
- [ ] Wrap "check-then-act" operations (redeem, apply, deduct) in **database transactions or locks** to prevent race conditions
- [ ] Rate-limit and flag abuse patterns on one-time-use flows (signups, trials, referral codes) beyond just email uniqueness
- [ ] Include business-logic-specific test cases in QA: "what happens if step 3 is called twice", not just unit tests for individual functions
- [ ] Have a second person (or a dedicated review) specifically think through "how would I abuse this flow" before launch

---

## Tools Used By Professionals

- **Burp Suite Repeater / Intruder / Turbo Intruder** — resending and racing requests to test timing-based flaws
- **Postman / Insomnia** — manually driving API flows out of the expected order
- **Manual testing with two browser profiles** — simulating two simultaneous users for referral/race-condition testing
- Mostly: **a notebook and patience** — this category is found by thinking, far more than by tooling

---

## Legal & Ethical Notice

Only test business logic flows on applications you **own**, your own test/staging environment, or where you have **explicit written authorization** (a bug bounty program's published scope, or a client engagement). Actually exploiting a logic flaw for personal gain (e.g., stacking real discount codes on a live store you don't have permission to test) is fraud, not research — even when the underlying bug is real. Report findings through the proper channel and never retain any benefit (discounts, balances, items) obtained while demonstrating the flaw.

---

## References & Further Reading

- OWASP — Testing for Business Logic (OWASP Testing Guide)
- OWASP Top 10 2021 — A04: Insecure Design
- CWE-840: Business Logic Errors (MITRE)
- PortSwigger Web Security Academy — Business Logic Vulnerabilities
