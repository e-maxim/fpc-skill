## 3. Review Workflow

### Step 1. Understand the change

Identify: purpose of change, problem it solves or feature it adds, affected modules/dependencies, target compiler version/platforms, related tests/verification methods. **Ask for clarification if purpose unclear.**

### Step 2. Establish review scope

- **Minimal** — most critical paths and obvious defects only.
- **Medium** — correctness, ownership, error handling, basic architecture.
- **Full** — correctness, architecture, performance, concurrency, maintainability, style.

Select based on change type and effort level.

### Step 3. Inspect the changes

Read changes in context → inspect callers/callees → inspect dependencies/external interfaces → inspect existing tests if available → inspect relevant RTL/FCL sources when behavior unclear. **Don't review code in isolation — always examine surrounding context.**

### Step 4. Evaluate correctness

Check: type correctness, parameter passing, return value handling, exception handling, resource cleanup, object ownership, synchronization, string/encoding handling, managed type semantics, version-specific behavior.

### Step 5. Evaluate safety and risk

Check: memory safety, use-after-free/double-free risks, race conditions/data races, deadlock potential, stack overflow risk (deep recursion, large stack allocs), buffer overflow risk, exception safety, shutdown/cleanup safety.

### Step 6. Evaluate architecture

Check: responsibility separation, dependency direction, interface stability, ownership clarity, extensibility implications, compatibility with existing architecture, appropriateness of abstraction level.

### Step 7. Evaluate performance

Check: algorithmic complexity, unnecessary allocs/copies, string/buffer management, lock contention, virtual method overhead (only if in hot path), platform-specific costs. **Don't flag perf issues in non-critical code paths.**

### Step 8. Evaluate maintainability

Check: naming clarity, method/class cohesion, code duplication, comment quality (only if misleading/incorrect), complexity/readability. **Don't enforce personal style conflicting with project conventions.**

### Step 9. Compile findings

Summarize by severity. For each finding: identify exact location, explain problem, explain consequence, suggest corrective approach (without writing full fix unless requested).

### Step 10. Present the review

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

If no findings at a severity level, state explicitly.

## 4. Review Focus by Change Type

### 4.1. New feature

Correctness, ownership/lifetime, error handling/failure paths, compatibility with existing interfaces, test coverage, performance in expected usage scenario.

### 4.2. Bug fix

Whether fix addresses root cause, whether fix is minimal, whether related code paths affected, regression risk, whether fix introduces new risks.

### 4.3. Refactoring

Behavioral equivalence, transformation correctness, preservation of ownership/lifecycle rules, preservation of public interface contracts, whether refactoring introduces new dependencies.

### 4.4. Performance optimization

Optimization correctness, preservation of observable behavior, whether optimization introduces hidden complexity, whether platform-specific, whether measured improvement justifies added complexity.

## 5. Automated Checks

Supplement, not replacement for expert review. Check: compilation errors/warnings, known dangerous patterns (e.g., `FillChar` on managed records), missing `try..finally` in resource-acquiring code, obvious ownership violations.

**Many defects require expert understanding of architecture, ownership, and concurrency.**

## 6. Review Report Format

### Summary
```
Review: [Module or change description]
Scope: [Minimal / Medium / Full]
Effort: [Low / Medium / High]
Changes reviewed: [Number of files / methods]
```

### Findings
```
Critical: [N] | High: [N] | Medium: [N] | Low: [N]
```

### Detailed findings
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

**Correctness:** types/declarations correct, params/return values handled correctly, exception paths covered, resource cleanup guaranteed, version-specific behavior correct.

**Safety:** no memory safety violations, no use-after-free/double-free, no data races, no deadlock potential, exception-safe init/cleanup.

**Architecture:** responsibilities separated, dependencies intentional direction, ownership explicit, public interfaces stable/appropriate, abstraction level matches complexity.

**Performance:** algorithmic complexity appropriate, unnecessary allocs avoided, hot paths optimized where justified.

**Maintainability:** naming clear/consistent, code readable/understandable, duplication minimized, complexity justified.

**Compatibility:** compatible with target compiler/platform, backward compatible with existing interfaces, no breaking changes to public contracts.

## 8. Final Engineering Standard

Review complete when: (1) all findings classified by severity, (2) each finding supported by evidence, (3) Critical/High findings clearly identified and actionable, (4) overall assessment justified, (5) unverified aspects explicitly stated, (6) review respects existing project conventions and architectural decisions.

Objective: identify issues that matter most for correctness, safety, and maintainability — **not to find every possible issue.**
