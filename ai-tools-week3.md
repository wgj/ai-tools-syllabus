# Week 3 — System Design (Small → Medium)

## Objectives
- Decompose a problem into components with clear responsibilities.
- Define data flow and failure modes.
- Practice “thin” modules with explicit dependencies.

## Reading (60–90 min total)
1) **Component Decomposition (20–30 min)**
2) **Data Flow & Ownership (15–20 min)**
3) **Failure Modes & Retries (15–20 min)**
4) **Dependency Direction (10–15 min)**

---

## Exercises (2–3 hours total)

### Exercise 1 — Architecture Diagram (45–60 min)
- Pick a medium task (email importer, webhook processor, etc.).
- Draw a diagram with **components + arrows**.
- Label ownership for **data + errors**.

**Deliverable:** diagram (even a text outline is fine).

### Exercise 2 — Failure Mode Table (30–45 min)
- List **5–8 failure modes**.
- For each: detection, recovery, user impact.

**Deliverable:** failure mode table.

### Exercise 3 — Stub + Contract Tests (30–45 min)
- Implement **one component stub**.
- Write **contract tests** for inputs/outputs only.

**Deliverable:** stub + tests.

---

## Week 3 Completion Criteria
- Clear component diagram and ownership.
- Failure modes documented with recovery paths.
- At least one contract test.
