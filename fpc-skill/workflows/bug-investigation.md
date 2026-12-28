# Bug Investigation and Debugging Workflow

## 1. Purpose

Structured diagnostic process for investigating, diagnosing, and resolving defects in Free Pascal applications.

A bug investigation is **not** a code modification task. It must: reproduce failure reliably, identify root cause, distinguish symptoms from actual defect, propose minimal fix, verify independently.

**Resist fixing symptoms, rewriting code, or introducing changes before root cause is established.**

## 2. Principles

### 2.1. Evidence over assumption

Every conclusion must be supported by evidence: compiler output, runtime errors, call stacks, HeapTrc reports, debugger observations, source inspection, measured behavior. **Don't blame a module without examining its implementation or runtime behavior.**

### 2.2. Reproduce before fixing

A defect that cannot be reproduced reliably is not understood. Before proposing a fix: construct reproducible scenario, verify consistent failure, identify minimal reproduction conditions, confirm correct behavior when trigger is absent.

**Intermittent failures = concurrency, lifetime, or resource-management issue until proven otherwise.**

### 2.3. Root cause over symptoms

A symptom is observable failure; root cause is the underlying defect. Fixing symptoms without fixing root cause: leaves system vulnerable, makes future debugging harder, causes recurrence under different conditions.

### 2.4. Minimal safe fix

Must address root cause, be smallest modification that resolves defect, not introduce new dependencies/architectural changes, preserve unrelated behavior.

## 3. Investigation Workflow

### Step 1. Understand the reported failure

Gather: observed behavior, conditions, deterministic vs intermittent, error messages/exceptions/crashes, platform/compiler version/build config, recent changes.

Ask user for: reproduction steps, error output/logs, compiler version/target platform, relevant source files. **Don't ask when info is already available.**

### Step 2. Establish baseline

Build project, verify it compiles, confirm reported failure occurs, document current behavior. If project doesn't compile — note as separate issue.

### Step 3. Construct reproducible scenario

Simplest possible scenario: minimal program, controlled test sequence, specific input/config, particular thread interaction. Essential for confirming root cause, validating fix, preventing regression.

For intermittent failures: identify timing/state dependencies, examine shared mutable state, check object lifetime across threads, inspect resource cleanup order.

### Step 4. Isolate the defect

Narrow scope to specific module/class/method/code path. Use: compiler/runtime diagnostics, debugger breakpoints/watches, log output, HeapTrc, source inspection, call stack analysis.

**Distinguish:** module where failure manifests vs module where defect originates. A crash in module A may be caused by defect in module B corrupting shared state.

### Step 5. Examine the source

When isolated: read relevant source files, identify code path to failure, check object lifetime/ownership, synchronization/shared state, managed types/low-level memory ops, version-specific compiler behavior, platform-specific implementation.

Follow call chain from failure point to root cause.

### Step 6. Formulate hypothesis

Before implementing: state root cause clearly, explain why it produces observed failure, identify manifest conditions, propose minimal corrective change, explain why change addresses root cause.

If multiple hypotheses: design tests/observations that distinguish between them.

### Step 7. Implement the fix

Apply minimal corrective change. Ensure: correct types/declarations, proper init/cleanup, exception safety, correct ownership, appropriate synchronization, consistent naming/formatting, compatibility with target compiler/platform. **Don't mix unrelated improvements.**

### Step 8. Verify the fix

Compile, run reproducible scenario, confirm failure no longer occurs, run existing tests, test related scenarios sharing code path, verify exception/error paths, test on all relevant platforms. **Don't claim verified unless scenario actually executed.**

### Step 9. Check for regression

Run full test suite, test adjacent code paths, verify no unrelated behavior changed, inspect HeapTrc output if memory involved, test concurrent scenarios if threading involved. **Revert and reconsider if regression detected.**

### Step 10. Report findings

Present: reported failure, reproducible scenario, root cause, corrective change, why this approach, what was actually verified, what remains unverified, relevant limitations/caveats.

## 4. Common Defect Categories

### 4.1. Memory errors

Symptoms: access violations, random crashes, corrupted data, HeapTrc leak reports, intermittent failures.

Causes: use-after-free, double-free, uninitialized pointers, incorrect ownership, lost/circular references, managed type manipulation, incorrect low-level memory ops.

**Approach:** build with `-gh -gl -O-` → run with HeapTrc → inspect allocation stacks → trace ownership → check lifetime at every access → verify no low-level ops bypass managed-type semantics.

### 4.2. Concurrency errors

Symptoms: intermittent crashes, data races, deadlocks, starvation, inconsistent state, non-reproducible failures.

Causes: unsynchronized shared mutable state, incorrect lock ordering, destruction of objects accessed by other threads, destruction of in-use sync primitives, non-thread-safe ref counting, callbacks on unexpected threads.

**Approach:** identify all shared mutable state → map every access → identify sync mechanism at each → check lock ordering → verify object lifetime across threads → verify shutdown ordering → check callbacks don't retain destroyed object refs.

### 4.3. Type errors and casting

Symptoms: invalid type casts, access violations on object refs, unexpected method dispatch, RTTI failures.

Causes: casting to incompatible type, using reference after destroy, interface model mismatch, incorrect class hierarchy assumptions.

**Approach:** inspect actual runtime type → trace object lifetime → check hierarchy assumptions → verify cast target supports expected interface.

### 4.4. String and encoding defects

Symptoms: incorrect text output, truncated strings, encoding mismatches, access violations on string pointers.

Causes: retaining pointers to string buffers, implicit encoding conversions, byte length vs character count confusion, code page mismatches.

**Approach:** inspect string type declarations → check implicit conversions → verify encoding at API boundaries → check pointer lifetime relative to string lifetime.

### 4.5. Exception handling defects

Symptoms: unhandled exceptions, resource leaks after exceptions, incorrect error propagation.

Causes: missing try..finally, swallowed exceptions, exceptions during construction/destruction, incorrect exception hierarchy.

**Approach:** trace every exception path → verify every resource has cleanup → check exceptions not suppressed → verify constructor/destructor exception safety.

### 4.6. Initialization and finalization defects

Symptoms: access violations on startup, missing initialization, crashes during shutdown, unpredictable behavior depending on build order.

Causes: incorrect unit init order, references to uninitialized globals, destruction order conflicts, circular init dependencies.

**Approach:** inspect unit init/final sections → trace global variable deps → check app startup/shutdown sequences → verify no unit references another before init.

## 5. Diagnostic Tools

### 5.1. Compiler switches

| Switch | Purpose |
|---|---|
| `-Cr` | Range checking |
| `-Co` | Overflow checking |
| `-Ct` | Stack checking |
| `-Ci` | I/O checking |
| `-gh` | Heap tracing |
| `-gl` | Line info for debugging |
| `-O-` | Disable optimization (diagnostic) |
| `-dDEBUG` | Custom debug define |

Don't enable all in production. Use selectively in diagnostic configs.

### 5.2. HeapTrc

See `references/memory-management.md` section 9. Key: enable with `-gh -gl -O-`, redirect with `HEAPTRC=log=file.log`, aggressive mode `keepreleased`, interpret in context of application lifecycle.

### 5.3. Debugger

GDB or native: examine variables at breakpoints, inspect call stacks, step through execution, watch memory changes, examine thread state.

For intermittent: conditional breakpoints, watch expressions for suspect variables, inspect thread state at failure moment.

### 5.4. Logging

Strategic logging effective for: production diagnostics, intermittent failures hard to reproduce under debugger, multi-threaded scenarios, long-running state accumulation.

Log selectively at key decision points: object construction/destruction, state transitions, resource acquisition/release, thread entry/exit, exception handling boundaries. Excessive logging obscures signals.

## 6. Intermittent and Non-Reproducible Defects

Most challenging category. Occur under specific but unpredictable conditions; may depend on timing/state/external factors; may be affected by optimization level or build config.

**Strategy:** collect max runtime info → check shared mutable state → check object lifetime/ownership → check sync correctness → check resource leaks accumulating over time → check platform-specific timing diffs → check optimization-sensitive code paths.

If cannot reproduce: document observed conditions, add targeted logging/assertions, re-test after each diagnostic change, **don't introduce unrelated code changes.**

## 7. Defect Report Template

```
Defect: [Brief description]

Reported behavior:
[What the user observed]

Reproducible scenario:
[Minimal steps or program that reproduces]

Root cause:
[What actually caused the failure]

Evidence:
[Compiler output, call stacks, HeapTrc reports, source inspection]

Corrective change:
[The minimal fix]

Verification:
[What was tested and confirmed]

Remaining concerns:
[Any aspects not fully verified or requiring further investigation]
```

## 8. When to Escalate

Escalate when: root cause not identified after thorough investigation, defect involves compiler internals/RTL/FCL behavior, defect appears compiler-specific or platform-specific, defect requires modifying compiler/library sources.

In these cases: document investigation, include minimal reproducible example, include all diagnostic output, state most likely hypotheses, identify missing information.

## 9. Final Engineering Standard

Investigation complete when: (1) root cause clearly identified and explained, (2) corrective change minimal and targeted, (3) fix verified against reproducible scenario, (4) regression testing performed where practical, (5) verification status accurately reported, (6) remaining uncertainties documented.

Objective: understand and permanently resolve underlying defect — not merely make failure go away.
