# Week 2 — Architectural Taste & Interfaces

## Objectives
- Practice designing clean interfaces and invariants.
- Learn to constrain scope with explicit non-goals.
- Use AI to explore design options, then choose deliberately.

## Reading (60–90 min total)
1) **Interfaces + Invariants (20–30 min)**
   - What must always be true? What can change?
2) **Boundaries & Non‑Goals (15–20 min)**
   - How to keep a small task small.
3) **API Design Heuristics (15–20 min)**
   - Naming, shape, errors, and ergonomics.
4) **Tradeoff Notes (10–15 min)**
   - How to write a short design decision record.

---

## Exercises (2–3 hours total)

### Exercise 1 — Interface Sketch (40–50 min)
- Pick a small module (config loader, cache wrapper, logger, etc.).
- Write a **1‑page interface sketch**: functions, inputs/outputs, errors.
- List **3 invariants** and **3 non‑goals**.

**Deliverable:** interface sketch + invariants/non‑goals.

### Exercise 2 — Design Options (45–60 min)
- Ask the model for **3 interface options**.
- Require: pros/cons + who each option is good for.
- Choose one, and write a **short decision note** (5–8 bullets).

**Deliverable:** options + decision note.

### Exercise 3 — Minimal Implementation (30–45 min)
- Implement **one method** from the interface.
- Write a test that encodes an invariant.

**Deliverable:** 1 test + minimal code.

---

## Week 2 Completion Criteria
- A clear interface sketch with explicit invariants and non‑goals.
- A written decision note with tradeoffs.
- At least one invariant enforced by a test.
