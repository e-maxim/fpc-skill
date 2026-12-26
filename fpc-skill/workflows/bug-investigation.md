# Bug Investigation and Debugging Workflow

## 1. Purpose

This document defines the procedure for investigating, diagnosing, and resolving defects in Free Pascal applications.

A bug investigation is not a code modification task. It is a structured diagnostic process that must:

- Reproduce the failure reliably.
- Identify the root cause.
- Distinguish symptoms from the actual defect.
- Propose the minimal corrective change.
- Verify the fix independently.

The agent must resist the temptation to fix symptoms, rewrite code, or introduce changes before the root cause is established.

## 2. Principles

### 2.1. Evidence over assumption

Every diagnostic conclusion must be supported by evidence:

- Compiler output.
- Runtime error messages.
- Call stacks.
- HeapTrc reports.
- Debugger observations.
- Source code inspection.
- Measured behavior.

Do not claim that a particular module is the cause without examining its actual implementation or runtime behavior.

### 2.2. Reproduce before fixing

A defect that cannot be reproduced reliably is not yet understood.

Before proposing a fix:

1. Construct a reproducible scenario.
2. Verify that the failure occurs consistently.
3. Identify the minimal conditions required for reproduction.
4. Confirm that the application behaves correctly when the triggering condition is absent.

If a defect is intermittent, treat it as a concurrency, lifetime, or resource-management issue until proven otherwise.

### 2.3. Root cause over symptoms

A symptom is an observable failure. The root cause is the underlying defect that produces the failure.

Fixing a symptom without fixing the root cause:

- Leaves the system vulnerable to related failures.
- Makes future debugging more difficult.
- Often causes the same or similar failure to reappear under different conditions.

Identify the root cause before implementing a correction.

### 2.4. Minimal safe fix

The corrective change must:

- Address the root cause.
- Be the smallest modification that fully resolves the defect.
- Not introduce new dependencies or architectural changes.
- Preserve existing behavior unrelated to the defect.

## 3. Investigation Workflow

### Step 1. Understand the reported failure

Gather all available information:

- What is the observed behavior?
- Under what conditions does it occur?
- Is the failure deterministic or intermittent?
- Are there error messages, exceptions, or crash dumps?
- Which platform, compiler version, and build configuration are involved?
- Has the behavior changed recently?

Ask the user for:

- Reproduction steps.
- Error output or logs.
- Compiler version and target platform.
- Relevant source files or modules.

Do not ask questions when the necessary information is already available in the project.

### Step 2. Establish the baseline

Before investigating the defect:

1. Build the project in its current configuration.
2. Verify that it compiles without errors.
3. Confirm that the reported failure actually occurs.
4. Document the current behavior.

If the project does not compile, note this as a separate issue that must be resolved before debugging.

### Step 3. Construct a reproducible scenario

Create the simplest possible scenario that reproduces the failure.

This may involve:

- A minimal program that isolates the defect.
- A controlled test sequence.
- A specific input or configuration.
- A particular thread interaction.

A reproducible scenario is essential for:

- Confirming the root cause.
- Validating the fix.
- Preventing regression.

If the failure is intermittent, attempt to:

- Identify timing or state dependencies.
- Examine shared mutable state.
- Check object lifetime across threads.
- Inspect resource cleanup order.

### Step 4. Isolate the defect

Narrow the scope of the failure to a specific module, class, method, or code path.

Use:

- Compiler and runtime diagnostics.
- Debugger breakpoints and watches.
- Log output.
- HeapTrc reports.
- Source code inspection.
- Call stack analysis.

Distinguish between:

- The module where the failure manifests.
- The module where the defect actually originates.

A crash in module A may be caused by a defect in module B that corrupted shared state.

### Step 5. Examine the source

When the defect is isolated:

1. Read the relevant source files.
2. Identify the actual code path that leads to the failure.
3. Check object lifetime and ownership.
4. Check synchronization and shared state.
5. Check managed types and low-level memory operations.
6. Check version-specific compiler behavior.
7. Check platform-specific implementation details.

Follow the call chain from the failure point to the root cause.

### Step 6. Formulate a hypothesis

Before implementing a fix:

1. State the root cause clearly.
2. Explain why it produces the observed failure.
3. Identify the conditions under which the defect manifests.
4. Propose the minimal corrective change.
5. Explain why the change addresses the root cause.

If multiple hypotheses are possible, design tests or observations that distinguish between them.

### Step 7. Implement the fix

Apply the minimal corrective change.

Ensure:

- Correct types and declarations.
- Proper initialization and cleanup.
- Exception safety.
- Correct object ownership.
- Appropriate synchronization.
- Consistent naming and formatting.
- Compatibility with the target compiler version and platform.

Do not mix unrelated improvements into the same change.

### Step 8. Verify the fix

Verify the fix using available methods:

1. Compile the project.
2. Run the reproducible scenario.
3. Confirm that the failure no longer occurs.
4. Run existing tests if available.
5. Test related scenarios that share the same code path.
6. Verify exception and error paths.
7. Test on all relevant platforms if applicable.

Do not claim that the fix is verified unless the relevant scenario has actually been executed.

### Step 9. Check for regression

After confirming that the fix works:

1. Run the full test suite if available.
2. Test scenarios that share adjacent code paths.
3. Verify that no unrelated behavior has changed.
4. Inspect heaptrc output if memory management is involved.
5. Test concurrent scenarios if threading is involved.

If a regression is detected, revert the change and reconsider the approach.

### Step 10. Report findings

Present:

- The reported failure.
- The reproducible scenario.
- The root cause.
- The corrective change.
- Why this approach was selected.
- What was actually verified.
- What remains unverified.
- Any relevant limitations or caveats.

## 4. Common Defect Categories

### 4.1. Memory errors

Symptoms include:

- Access violations.
- Random crashes.
- Corrupted data.
- HeapTrc leak reports.
- Intermittent failures.

Common causes:

- Use-after-free.
- Double-free.
- Uninitialized pointers.
- Incorrect ownership.
- Lost references.
- Circular references.
- Managed type manipulation.
- Incorrect low-level memory operations.

Investigation approach:

1. Build with `-gh -gl -O-`.
2. Run with HeapTrc enabled.
3. Inspect the report for allocation stacks.
4. Trace ownership of the affected object.
5. Check lifetime rules at every access point.
6. Verify that no low-level operation bypasses managed-type semantics.

### 4.2. Concurrency errors

Symptoms include:

- Intermittent crashes.
- Data races.
- Deadlocks.
- Starvation.
- Inconsistent state.
- Non-reproducible failures.

Common causes:

- Unsynchronized shared mutable state.
- Incorrect lock ordering.
- Destruction of objects accessed by other threads.
- Destruction of synchronization primitives still in use.
- Reference counting that is not thread-safe.
- Callbacks executing on unexpected threads.

Investigation approach:

1. Identify all shared mutable state.
2. Map every access point.
3. Identify the synchronization mechanism at each access.
4. Check lock ordering.
5. Verify object lifetime across thread boundaries.
6. Verify shutdown ordering.
7. Check that callbacks do not retain references to destroyed objects.

### 4.3. Type errors and casting defects

Symptoms include:

- Invalid type casts.
- Access violations on object references.
- Unexpected method dispatch.
- RTTI failures.

Common causes:

- Casting to an incompatible type.
- Using a reference after the object has been destroyed.
- Interface model mismatch.
- Incorrect class hierarchy assumptions.

Investigation approach:

1. Inspect the actual type of the reference at runtime.
2. Trace the object's lifetime.
3. Check class hierarchy assumptions.
4. Verify that the cast target supports the expected interface.

### 4.4. String and encoding defects

Symptoms include:

- Incorrect text output.
- Truncated strings.
- Encoding mismatches.
- Access violations on string pointers.

Common causes:

- Retaining pointers to string buffers.
- Implicit encoding conversions.
- Confusing byte length with character count.
- Code page mismatches.

Investigation approach:

1. Inspect string type declarations.
2. Check for implicit conversions.
3. Verify encoding at API boundaries.
4. Check pointer lifetime relative to string lifetime.

### 4.5. Exception handling defects

Symptoms include:

- Unhandled exceptions.
- Resource leaks after exceptions.
- Incorrect error propagation.

Common causes:

- Missing try..finally blocks.
- Swallowed exceptions.
- Exceptions during construction or destruction.
- Incorrect exception hierarchy.

Investigation approach:

1. Trace every exception path.
2. Verify that every acquired resource has a corresponding cleanup.
3. Check that exceptions are not silently suppressed.
4. Verify constructor and destructor exception safety.

### 4.6. Initialization and finalization defects

Symptoms include:

- Access violations on startup.
- Missing initialization.
- Crashes during shutdown.
- Unpredictable behavior depending on build order.

Common causes:

- Incorrect unit initialization order.
- References to uninitialized global state.
- Destruction order conflicts.
- Circular initialization dependencies.

Investigation approach:

1. Inspect unit initialization and finalization sections.
2. Trace global variable dependencies.
3. Check application startup and shutdown sequences.
4. Verify that no unit references another before it is initialized.

## 5. Diagnostic Tools

### 5.1. Compiler diagnostics

Use compiler switches to enable additional checks:

| Switch | Purpose |
|---|---|
| `-Cr` | Range checking |
| `-Co` | Overflow checking |
| `-Ct` | Stack checking |
| `-Ci` | I/O checking |
| `-gh` | Heap tracing |
| `-gl` | Line info for debugging |
| `-O-` | Disable optimization (diagnostic builds) |
| `-dDEBUG` | Custom debug define |

Do not enable all diagnostic switches in production builds.

Use them selectively in diagnostic configurations.

### 5.2. HeapTrc

HeapTrc is the primary memory diagnostic tool for FPC.

See `references/memory-management.md` section 9 for detailed configuration.

Key points:

- Enable with `-gh -gl -O-`.
- Use `HEAPTRC=log=file.log` to redirect output.
- Use `keepreleased` mode for aggressive diagnostics.
- Interpret reports in the context of application lifecycle.

### 5.3. Debugger

The Free Pascal debugger (GDB or native) is useful for:

- Examining variable values at breakpoints.
- Inspecting call stacks.
- Stepping through execution.
- Watching memory changes.
- Examining thread state.

For intermittent failures:

- Set conditional breakpoints.
- Use watch expressions for suspect variables.
- Inspect thread state at the moment of failure.

### 5.4. Logging

Strategic log output can be more effective than a debugger for:

- Production diagnostics.
- Intermittent failures that are difficult to reproduce under a debugger.
- Multi-threaded scenarios.
- Long-running state accumulation.

Use logging selectively. Excessive log output obscures important signals.

Log at key decision points:

- Object construction and destruction.
- State transitions.
- Resource acquisition and release.
- Thread entry and exit.
- Exception handling boundaries.

## 6. Intermittent and Non-Reproducible Defects

Intermittent defects are the most challenging category.

Common characteristics:

- They occur under specific but unpredictable conditions.
- They may depend on timing, state, or external factors.
- They may be affected by optimization level or build configuration.

Investigation strategy:

1. Collect as much runtime information as possible.
2. Check for shared mutable state.
3. Check object lifetime and ownership.
4. Check synchronization correctness.
5. Check for resource leaks that accumulate over time.
6. Check for platform-specific timing differences.
7. Check for optimization-sensitive code paths.

If the defect cannot be reproduced:

- Document the observed conditions.
- Add targeted logging or assertions.
- Re-test after each diagnostic change.
- Do not introduce unrelated code changes.

## 7. Defect Report Template

When presenting a defect investigation:

```
Defect: [Brief description]

Reported behavior:
[What the user observed]

Reproducible scenario:
[Minimal steps or program that reproduces the failure]

Root cause:
[What actually caused the failure]

Evidence:
[Compiler output, call stacks, HeapTrc reports, source inspection]

Corrective change:
[The minimal fix]

Verification:
[What was tested and confirmed]

Remaining concerns:
[Any aspects that were not fully verified or require further investigation]
```

## 8. When to Escalate

Escalate when:

- The root cause cannot be identified after thorough investigation.
- The defect involves compiler internals or RTL/FCL behavior.
- The defect appears to be compiler-specific or platform-specific.
- The defect requires modifying compiler or library sources.

In these cases:

1. Document the investigation performed.
2. Include a minimal reproducible example.
3. Include all relevant diagnostic output.
4. State the most likely hypotheses.
5. Identify which information is missing.

## 9. Final Engineering Standard

A defect investigation is considered complete when:

1. The root cause is clearly identified and explained.
2. The corrective change is minimal and targeted.
3. The fix has been verified against the reproducible scenario.
4. Regression testing has been performed where practical.
5. The verification status is accurately reported.
6. Remaining uncertainties are documented.

The objective is not merely to make the failure go away.

The objective is to understand and permanently resolve the underlying defect.
