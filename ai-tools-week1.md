# Week 1 — AI Tools for Programming (Reading + Exercises)

## Objectives
- Learn a spec-first prompt structure.
- Practice tiny-slice iteration.
- Build evidence-driven debugging habits.
- Ship something small with tests.

## Reading (60–90 min total)
1) **Spec-First Prompting (10–15 min)**
   - Use the prompt skeleton below and understand each field.
2) **Tiny-Slice Development (10–15 min)**
   - Why one function/test at a time beats big prompts.
3) **Evidence-Driven Debugging (15–20 min)**
   - Hypotheses + smallest validation change.
4) **Guardrails + Quality Control (10–15 min)**
   - No-refactor rule, explicit file list, tests to run.
5) **OpenClaw Workflow (15–20 min)**
   - Layered tests and dev profile isolation.

### Prompt Skeleton (printable)
```
Task: <goal>
Context: <files/modules>
Constraints: <style/perf/deps>
Edge cases: <bullets>
Success: <tests/behaviors>
Ask: “Outline plan, then implement.”
```

---

## Exercises (2–3 hours total)

### Exercise 1 — Spec-First Prompt (30 min)
- Pick a tiny task (e.g., “add a slugify helper” or “write a CSV parser with 3 edge cases”).
- Write the prompt using the skeleton.
- Have the model outline a plan. **Do not implement yet.**
- Evaluate the plan: list missing edge cases, missing tests, or unclear constraints.

**Deliverable:** final prompt + improved plan notes.

### Exercise 2 — Tiny-Slice Implementation (45–60 min)
- Use the same task.
- Ask the model to implement **one test** first.
- Run the test (or simulate expected output if you can’t run).
- Then implement **only the minimal code** to pass that test.
- Repeat for one additional edge case.

**Deliverable:** 2 tests + minimal implementation.

### Exercise 3 — Evidence-Driven Debugging (30–45 min)
- Introduce a deliberate bug (e.g., off-by-one or null input).
- Capture the exact failing log.
- Ask for **2–3 hypotheses** + **smallest validation change**.
- Apply the smallest change and re-test.

**Deliverable:** bug report + hypotheses + fix.

### Exercise 4 — Guardrails Check (15–20 min)
- Ask the model to make an improvement.
- Require: **file list**, **assumptions**, **risk summary**, **tests to run**.
- Reject any refactor unless you asked for it.

**Deliverable:** checklist response from the model.

---

## Optional: OpenClaw-Specific Practice (30–45 min)
- Add a tiny unit test in the OpenClaw repo.
- Run unit test only.
- Note which layer you tested and why.

---

## Week 1 Completion Criteria
- You produced a spec-first prompt and refined it.
- You implemented via tiny slices with tests.
- You debugged using hypotheses + minimal validation.
- You enforced guardrails on a model suggestion.
