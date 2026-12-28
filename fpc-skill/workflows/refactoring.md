# Refactoring Workflow

## 1. Purpose

Procedure for refactoring existing Free Pascal code safely.

Refactoring is **not** rewriting. It is a disciplined technique for improving internal structure without changing external behavior.

A refactoring must: improve code clarity/cohesion/maintainability, preserve all existing behavior and compatibility, be verifiable through tests or controlled execution, be incremental and reversible.

**Never combine refactoring with functional changes unless explicitly requested.**

## 2. Principles

### 2.1. Behavior preservation

**External behavior must not change.** This includes: public interface contracts, return values, exception behavior, resource management, object lifetime, thread safety guarantees, serialized data format, configuration format, logging output (where established contract).

**If behavior changes, it is not refactoring — it is a modification.**

### 2.2. Incremental changes

Refactor in small, verifiable steps. Each step must: compile successfully, preserve existing behavior, be testable independently. **Don't perform series of unverified changes and hope final result is correct.**

### 2.3. Test before refactor

Before refactoring: verify existing tests cover code being refactored, if tests insufficient add characterization tests describing current behavior, verify existing tests pass before starting. **Don't refactor code that cannot be verified.**

### 2.4. Separate concerns

Don't mix refactoring with: bug fixes (unless explicitly requested), new features, performance optimization, style changes that don't improve maintainability. Each concern addressed in its own pass.

## 3. Refactoring Workflow

### Step 1. Understand the code

Before refactoring: read and understand existing code, identify public interface and contract, identify callers and dependencies, identify existing tests, identify responsibilities of code, identify problems justifying refactoring. **Don't refactor code you don't fully understand.**

### Step 2. Define the refactoring goal

Identify what to improve: naming clarity, method length/complexity, class responsibility separation, duplication reduction, dependency reduction, cohesion improvement, testability improvement. **Define specific, limited goal. Don't refactor "to make it cleaner" — not a verifiable goal.**

### Step 3. Verify baseline

Before changes: compile project, run existing tests, document current behavior, record list of tests and results. This is the baseline refactoring must preserve.

### Step 4. Plan the refactoring steps

Break into small, verifiable steps. Each step: single atomic change, compiles successfully, preserves existing behavior, testable.

Example sequence: (1) improve local variable naming → (2) extract cohesive method → (3) rename method for clarity → (4) extract interface → (5) separate responsibility into new class. **Don't plan multiple unrelated changes in single session.**

### Step 5. Execute each step

For each step: make change → compile project → run existing tests → verify behavior preserved → if tests fail, revert step and reconsider. **Don't proceed to next step until current step verified.**

### Step 6. Verify final result

After all steps: compile project, run all existing tests, verify public interface unchanged, verify external behavior preserved, verify no new warnings introduced, verify code at least as maintainable as before.

### Step 7. Document the change

Document: what was refactored, why performed, what behavior preserved, what tests verify, any limitations or remaining concerns.

## 4. Common Refactoring Techniques

### 4.1. Rename

Improve naming clarity: rename variables/methods/classes/units. Rules: use refactoring tools or systematic search, verify all references updated, verify new name doesn't conflict, verify new name improves clarity for others.

### 4.2. Extract Method

When method too long or does too much: identify cohesive sub-sequence of statements → extract into separate method → give clear name describing purpose → pass necessary params → return necessary results.

Rules: extracted method single clear responsibility, doesn't increase coupling, doesn't expose internal state unnecessarily.

### 4.3. Extract Class

When class has too many responsibilities: identify cohesive subset of fields/methods → extract into new class → update original to use new class → verify all behavior preserved.

Rules: new class single coherent responsibility, doesn't increase coupling unnecessarily, original class delegates to new class not exposes it.

### 4.4. Extract Interface

When class implements behaviors not all callers need: identify subset of methods specific caller group uses → extract interface containing those methods → update class to implement interface explicitly → update callers to use interface where appropriate.

Rules: interface single coherent responsibility, stable and well-defined, existing callers work without modification.

### 4.5. Replace Conditional with Polymorphism

When class behavior varies based on type/state field: identify conditional logic → create specialized subclasses/strategies → replace conditional with polymorphic dispatch → verify all behavior preserved.

Rules: polymorphism justified only when variation genuine and stable, don't introduce for single conditional branch, don't increase complexity without clear benefit.

### 4.6. Remove Duplication

When same or very similar code appears in multiple places: identify duplicated code → extract common method/class → verify duplication safely removed → verify behavior preserved.

Rules: don't extract if contexts sufficiently different, duplication acceptable when extraction cost exceeds benefit, don't create overly generic abstractions for minor duplication.

### 4.7. Simplify Conditional Logic

When conditional logic complex or hard to understand: extract named Boolean variables, reorder conditions for clarity, use early returns to reduce nesting, replace complex conditionals with lookup tables where appropriate.

Rules: simplification must improve clarity not just change code, don't simplify already clear conditionals, preserve original logic exactly.

## 5. Refactoring Checklist

**Before refactoring:** existing tests cover code, all tests pass, goal specific and verifiable, steps planned.

**During refactoring:** each step compiles, each step preserves behavior, tests pass after each step, no unrelated changes.

**After refactoring:** all tests pass, public interface unchanged, external behavior preserved, no new warnings, code more maintainable, change documented.

## 6. When Not to Refactor

Don't refactor when: code correct/simple/well-structured, goal unclear or vague, no tests and adding not feasible, deadline doesn't allow verification, scope unbounded, change would require rewriting large sections.

**Refactoring valuable when reduces future risk or cost. Not valuable when changes code without clear benefit.**

## 7. Refactoring vs. Rewriting

| Aspect | Refactoring | Rewriting |
|---|---|---|
| Scope | Small, incremental | Large, comprehensive |
| Risk | Low | High |
| Verification | Tests after each step | Full test suite after |
| Behavior | Preserved exactly | May change |
| Time | Minutes to hours | Days to weeks |
| Reversibility | Easy | Difficult |

**Don't call a rewrite "refactoring." Don't attempt refactoring when full rewrite actually required.**

## 8. Final Engineering Standard

Refactoring complete when: (1) specific goal achieved, (2) all existing tests pass, (3) external behavior preserved, (4) code more maintainable than before, (5) change documented, (6) no new warnings or risks introduced.

Objective: reduce future cost and risk through incremental, verifiable improvement — **not to make code look different.**