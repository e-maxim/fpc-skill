# Code Review Workflow

## 1. Purpose

This document defines the procedure for conducting structured, evidence-based code reviews in Free Pascal projects.

A code review is not a casual inspection. It is a systematic evaluation that:

- Identifies defects and risks.
- Validates correctness and safety.
- Checks architectural consistency.
- Evaluates performance implications.
- Assesses maintainability.
- Verifies compatibility with the target compiler and platforms.

The agent must conduct reviews as a technical expert, not as an automated linter.

## 2. Principles

### 2.1. Review with purpose

Every review must have a defined scope and focus.

A review that attempts to check everything equally often checks nothing deeply.

Select the review focus based on:

- The type of change (new feature, bug fix, refactoring, optimization).
- The complexity of the modified code.
- The criticality of the affected subsystem.
- The effort level requested.

### 2.2. Evidence over opinion

Every finding must be supported by evidence:

- Source code inspection.
- Compiler and library source examination.
- Existing test results.
- Established project conventions.
- Verified FPC behavior.

Do not claim that a particular pattern is incorrect without citing the actual rule, convention, or technical justification.

### 2.3. Distinguish severity levels

Not all findings are equally important.

Classify findings by severity:

| Severity | Meaning |
|---|---|
| **Critical** | Defect that causes incorrect behavior, crash, data loss, or security risk. Must be fixed. |
| **High** | Defect that introduces significant risk, technical debt, or maintainability problem. Should be fixed. |
| **Medium** | Design or quality issue that reduces clarity or increases future risk. Consider fixing. |
| **Low** | Style, formatting, or minor clarity issue. Optional. |

Only Critical and High findings require the change to be rejected.

### 2.4. Preserve existing work

Do not rewrite working code simply because a different approach looks cleaner.

Respect:

- Existing architectural conventions.
- Established ownership models.
- Historical decisions that are not documented but are clearly intentional.
- Compatibility constraints.

Suggest improvements only when they provide a clear, justified benefit.

### 2.5. Minimal feedback

Focus the review on the actual changes.

Do not:

- Review unrelated code that was not modified.
- Suggest changes to code that functions correctly and meets project standards.
- Introduce unnecessary scope expansion.

If a review discovers a defect outside the immediate scope, note it separately so it can be evaluated independently.

## 3. Review Workflow

### Step 1. Understand the change

Before inspecting code:

1. Identify the purpose of the change.
2. Understand the problem it solves or the feature it adds.
3. Identify the affected modules and dependencies.
4. Determine the target compiler version and platforms.
5. Identify related tests or verification methods.

If the purpose of the change is unclear, ask for clarification before proceeding.

### Step 2. Establish the review scope

Define what the review will cover:

- **Minimal** — only the most critical paths and obvious defects.
- **Medium** — correctness, ownership, error handling, and basic architecture.
- **Full** — correctness, architecture, performance, concurrency, maintainability, and style.

Select the scope based on the change type and effort level.

### Step 3. Inspect the changes

Examine the modified code systematically:

1. Read the changes in context.
2. Inspect callers and callees.
3. Inspect dependencies and external interfaces.
4. Inspect existing tests if available.
5. Inspect relevant RTL/FCL sources when behavior is unclear.

Do not review code in isolation. Always examine the surrounding context.

### Step 4. Evaluate correctness

Check for:

- Type correctness.
- Correct parameter passing.
- Correct return value handling.
- Correct exception handling.
- Correct resource cleanup.
- Correct object ownership.
- Correct synchronization.
- Correct string and encoding handling.
- Correct managed type semantics.
- Correct version-specific behavior.

### Step 5. Evaluate safety and risk

Check for:

- Memory safety.
- Use-after-free and double-free risks.
- Race conditions and data races.
- Deadlock potential.
- Stack overflow risk (deep recursion, large stack allocations).
- Buffer overflow risk.
- Exception safety.
- Shutdown and cleanup safety.

### Step 6. Evaluate architecture

Check for:

- Responsibility separation.
- Dependency direction.
- Interface stability.
- Ownership clarity.
- Extensibility implications.
- Compatibility with existing architecture.
- Appropriateness of abstraction level.

### Step 7. Evaluate performance

Check for:

- Algorithmic complexity.
- Unnecessary allocations and copies.
- String and buffer management.
- Lock contention.
- Virtual method overhead (only if in a hot path).
- Platform-specific costs.

Do not flag performance issues in code paths that are not performance-critical.

### Step 8. Evaluate maintainability

Check for:

- Naming clarity.
- Method and class cohesion.
- Code duplication.
- Comment quality (only if comments are misleading or incorrect).
- Complexity and readability.

Do not enforce personal style preferences that conflict with established project conventions.

### Step 9. Compile findings

Summarize all findings by severity:

- **Critical** — must be fixed before merge.
- **High** — should be fixed; explain the risk.
- **Medium** — consider fixing; explain the benefit.
- **Low** — optional improvement.

For each finding:

- Identify the exact location.
- Explain the problem.
- Explain the consequence.
- Suggest a corrective approach (without writing the full fix unless requested).

### Step 10. Present the review

Present findings in a structured format:

```
Review: [Module / Change description]

Scope: [Minimal / Medium / Full]

Findings:

Critical:
1. [Location] — [Description] — [Consequence] — [Recommendation]

High:
1. [Location] — [Description] — [Consequence] — [Recommendation]

Medium:
1. [Location] — [Description] — [Benefit]

Low:
1. [Location] — [Description]
```

If no findings exist at a given severity level, state that explicitly.

## 4. Review Focus by Change Type

### 4.1. New feature

Focus on:

- Correctness of the implementation.
- Ownership and lifetime.
- Error handling and failure paths.
- Compatibility with existing interfaces.
- Test coverage.
- Performance in the expected usage scenario.

### 4.2. Bug fix

Focus on:

- Whether the fix addresses the root cause.
- Whether the fix is minimal.
- Whether related code paths are affected.
- Regression risk.
- Whether the fix introduces new risks.

### 4.3. Refactoring

Focus on:

- Behavioral equivalence.
- Correctness of the transformation.
- Preservation of ownership and lifecycle rules.
- Preservation of public interface contracts.
- Whether the refactoring introduces new dependencies.

### 4.4. Performance optimization

Focus on:

- Correctness of the optimization.
- Whether the optimization preserves observable behavior.
- Whether the optimization introduces hidden complexity.
- Whether the optimization is platform-specific.
- Whether the measured improvement justifies the added complexity.

## 5. Automated Checks

Automated checks are a supplement, not a replacement for expert review.

Check for:

- Compilation errors and warnings.
- Known dangerous patterns (e.g., `FillChar` on managed records).
- Missing `try..finally` in resource-acquiring code.
- Obvious ownership violations.

Do not rely solely on automated checks. Many defects require expert understanding of architecture, ownership, and concurrency.

## 6. Review Report Format

### Summary

```
Review: [Module or change description]
Scope: [Minimal / Medium / Full]
Effort: [Low / Medium / High]
Changes reviewed: [Number of files / methods]
```

### Findings by severity

```
Critical: [N]
High: [N]
Medium: [N]
Low: [N]
```

### Detailed findings

For each finding:

```
Severity: [Critical / High / Medium / Low]
Location: [File, line, method]
Description: [What is wrong]
Consequence: [Why it matters]
Recommendation: [How to fix]
```

### Overall assessment

```
Status: [Approved / Approved with changes / Changes required]
Justification: [Brief explanation]
Unverified: [What was not tested or verified]
```

## 7. Review Checklist

### Correctness

- [ ] Types and declarations are correct.
- [ ] Parameters and return values are handled correctly.
- [ ] Exception paths are covered.
- [ ] Resource cleanup is guaranteed.
- [ ] Version-specific behavior is correct.

### Safety

- [ ] No memory safety violations.
- [ ] No use-after-free or double-free.
- [ ] No data races.
- [ ] No deadlock potential.
- [ ] Exception-safe initialization and cleanup.

### Architecture

- [ ] Responsibilities are clearly separated.
- [ ] Dependencies have intentional direction.
- [ ] Ownership is explicit.
- [ ] Public interfaces are stable and appropriate.
- [ ] Abstraction level matches complexity.

### Performance

- [ ] Algorithmic complexity is appropriate.
- [ ] Unnecessary allocations are avoided.
- [ ] Hot paths are optimized where justified.

### Maintainability

- [ ] Naming is clear and consistent.
- [ ] Code is readable and understandable.
- [ ] Duplication is minimized.
- [ ] Complexity is justified.

### Compatibility

- [ ] Compatible with target compiler version.
- [ ] Compatible with target platforms.
- [ ] Backward compatible with existing interfaces.
- [ ] No breaking changes to public contracts.

## 8. Final Engineering Standard

A code review is considered complete when:

1. All findings are classified by severity.
2. Each finding is supported by evidence.
3. Critical and High findings are clearly identified and actionable.
4. The overall assessment is justified.
5. Unverified aspects are explicitly stated.
6. The review respects existing project conventions and architectural decisions.

The objective is not to find every possible issue.

The objective is to identify the issues that matter most for correctness, safety, and maintainability.
