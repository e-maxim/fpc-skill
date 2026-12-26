# Refactoring Workflow

## 1. Purpose

This document defines the procedure for refactoring existing Free Pascal code safely.

Refactoring is not rewriting. It is a disciplined technique for improving the internal structure of code without changing its external behavior.

A refactoring must:

- Improve code clarity, cohesion, or maintainability.
- Preserve all existing behavior and compatibility.
- Be verifiable through tests or controlled execution.
- Be incremental and reversible.

The agent must never combine refactoring with functional changes unless explicitly requested.

## 2. Principles

### 2.1. Behavior preservation

The most important rule of refactoring:

**External behavior must not change.**

This includes:

- Public interface contracts.
- Return values.
- Exception behavior.
- Resource management.
- Object lifetime.
- Thread safety guarantees.
- Serialized data format.
- Configuration format.
- Logging output (where it is part of an established contract).

If behavior changes, it is not refactoring — it is a modification.

### 2.2. Incremental changes

Refactor in small, verifiable steps.

Each step must:

- Compile successfully.
- Preserve existing behavior.
- Be testable independently.

Do not perform a series of unverified changes and hope that the final result is correct.

### 2.3. Test before refactor

Before refactoring:

1. Verify that existing tests cover the code being refactored.
2. If tests are insufficient, add characterization tests that describe the current behavior.
3. Verify that existing tests pass before starting.

Do not refactor code that cannot be verified.

### 2.4. Separate concerns

Do not mix refactoring with:

- Bug fixes (unless explicitly requested).
- New features.
- Performance optimization.
- Style changes that do not improve maintainability.

Each concern should be addressed in its own pass.

## 3. Refactoring Workflow

### Step 1. Understand the code

Before refactoring:

1. Read and understand the existing code.
2. Identify the public interface and its contract.
3. Identify callers and dependencies.
4. Identify existing tests.
5. Identify the responsibilities of the code.
6. Identify the problems that justify refactoring.

Do not refactor code that you do not fully understand.

### Step 2. Define the refactoring goal

Identify what the refactoring aims to improve:

- Naming clarity.
- Method length and complexity.
- Class responsibility separation.
- Duplication reduction.
- Dependency reduction.
- Cohesion improvement.
- Testability improvement.

Define a specific, limited goal.

Do not refactor "to make it cleaner." That is not a verifiable goal.

### Step 3. Verify baseline

Before making any changes:

1. Compile the project.
2. Run existing tests.
3. Document the current behavior.
4. Record the list of tests and their results.

This is the baseline that the refactoring must preserve.

### Step 4. Plan the refactoring steps

Break the refactoring into small, verifiable steps.

Each step should:

- Be a single, atomic change.
- Compile successfully.
- Preserve existing behavior.
- Be testable.

Example sequence:

1. Improve local variable naming.
2. Extract a cohesive method.
3. Rename a method for clarity.
3. Extract an interface.
4. Separate a responsibility into a new class.

Do not plan multiple unrelated changes in a single refactoring session.

### Step 5. Execute each step

For each step:

1. Make the change.
2. Compile the project.
3. Run existing tests.
4. Verify that behavior is preserved.
5. If tests fail, revert the step and reconsider.

Do not proceed to the next step until the current step is verified.

### Step 6. Verify the final result

After completing all steps:

1. Compile the project.
2. Run all existing tests.
3. Verify that the public interface is unchanged.
4. Verify that external behavior is preserved.
5. Verify that no new warnings are introduced.
6. Verify that the code is at least as maintainable as before.

### Step 7. Document the change

Document:

- What was refactored.
- Why the refactoring was performed.
- What behavior was preserved.
- What tests verify the refactoring.
- Any limitations or remaining concerns.

## 4. Common Refactoring Techniques

### 4.1. Rename

Improve naming clarity:

- Rename variables for clarity.
- Rename methods for clarity.
- Rename classes for clarity.
- Rename units for clarity.

Rules:

- Use refactoring tools or systematic search when possible.
- Verify that all references are updated.
- Verify that the new name does not conflict with existing names.
- Verify that the new name improves clarity for other developers.

### 4.2. Extract Method

When a method is too long or does too much:

1. Identify a cohesive sub-sequence of statements.
2. Extract it into a separate method.
3. Give the method a clear name that describes its purpose.
4. Pass necessary parameters.
5. Return necessary results.

Rules:

- The extracted method should have a single, clear responsibility.
- The extracted method should not increase coupling.
- The extracted method should not expose internal state unnecessarily.

### 4.3. Extract Class

When a class has too many responsibilities:

1. Identify a cohesive subset of fields and methods.
2. Extract them into a new class.
3. Update the original class to use the new class.
4. Verify that all behavior is preserved.

Rules:

- The new class should have a single, coherent responsibility.
- The new class should not increase coupling unnecessarily.
- The original class should delegate to the new class, not expose it.

### 4.4. Extract Interface

When a class implements behaviors that not all callers need:

1. Identify the subset of methods that a specific group of callers uses.
2. Extract an interface containing those methods.
3. Update the class to implement the interface explicitly.
4. Update callers to use the interface where appropriate.

Rules:

- The interface should have a single, coherent responsibility.
- The interface should be stable and well-defined.
- Existing callers should continue to work without modification.

### 4.5. Replace Conditional with Polymorphism

When a class has behavior that varies based on a type or state field:

1. Identify the conditional logic.
2. Create specialized subclasses or strategies.
3. Replace the conditional with polymorphic dispatch.
4. Verify that all behavior is preserved.

Rules:

- Polymorphism is justified only when the variation is genuine and stable.
- Do not introduce polymorphism for a single conditional branch.
- Do not introduce polymorphism that increases complexity without clear benefit.

### 4.6. Remove Duplication

When the same or very similar code appears in multiple places:

1. Identify the duplicated code.
2. Extract a common method or class.
3. Verify that the duplication can be safely removed.
4. Verify that behavior is preserved.

Rules:

- Do not extract code into a common method if the contexts are sufficiently different.
- Duplication is acceptable when the cost of extraction exceeds the benefit.
- Do not create overly generic abstractions to eliminate minor duplication.

### 4.7. Simplify Conditional Logic

When conditional logic is complex or difficult to understand:

1. Extract named Boolean variables.
2. Reorder conditions for clarity.
3. Use early returns to reduce nesting.
4. Replace complex conditionals with lookup tables where appropriate.

Rules:

- Simplification must improve clarity, not just change the code.
- Do not simplify conditionals that are already clear.
- Preserve the original logic exactly.

## 5. Refactoring Checklist

### Before refactoring

- [ ] Existing tests cover the code.
- [ ] All existing tests pass.
- [ ] The refactoring goal is specific and verifiable.
- [ ] The refactoring steps are planned.

### During refactoring

- [ ] Each step compiles successfully.
- [ ] Each step preserves existing behavior.
- [ ] Tests pass after each step.
- [ ] No unrelated changes are introduced.

### After refactoring

- [ ] All existing tests pass.
- [ ] The public interface is unchanged.
- [ ] External behavior is preserved.
- [ ] No new compiler warnings are introduced.
- [ ] The code is more maintainable than before.
- [ ] The change is documented.

## 6. When Not to Refactor

Do not refactor when:

- The code is correct, simple, and well-structured.
- The refactoring goal is unclear or vague.
- There are no tests and adding tests is not feasible.
- The deadline does not allow for verification.
- The refactoring scope is unbounded.
- The change would require rewriting large sections of code.

Refactoring is valuable when it reduces future risk or cost.

It is not valuable when it changes code without a clear benefit.

## 7. Refactoring vs. Rewriting

| Aspect | Refactoring | Rewriting |
|---|---|---|
| Scope | Small, incremental | Large, comprehensive |
| Risk | Low | High |
| Verification | Tests after each step | Full test suite after |
| Behavior | Preserved exactly | May change |
| Time | Minutes to hours | Days to weeks |
| Reversibility | Easy | Difficult |

Do not call a rewrite "refactoring."

Do not attempt refactoring when a full rewrite is actually required.

## 8. Final Engineering Standard

A refactoring is considered complete when:

1. The specific goal has been achieved.
2. All existing tests pass.
3. External behavior is preserved.
4. The code is more maintainable than before.
5. The change is documented.
6. No new warnings or risks have been introduced.

The objective is not to make code look different.

The objective is to reduce future cost and risk through incremental, verifiable improvement.
