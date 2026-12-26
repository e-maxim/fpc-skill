# Performance Analysis Workflow

## 1. Purpose

This document defines the procedure for analyzing and optimizing performance in Free Pascal applications.

Performance analysis is not a code modification task. It is a structured diagnostic process that:

- Identifies actual bottlenecks through measurement.
- Distinguishes real performance problems from perceived ones.
- Evaluates optimization options.
- Implements targeted optimizations.
- Verifies that optimizations improve performance without sacrificing correctness.

The agent must never optimize without measurement and never claim that code is slow without evidence.

## 2. Principles

### 2.1. Measure before optimizing

Performance optimization must be evidence-based.

Before any optimization:

1. Identify the actual bottleneck through measurement.
2. Measure the current implementation.
3. Quantify the performance characteristic.
4. Establish a performance baseline.

Do not optimize code paths that are not performance-critical.

Do not optimize based on intuition alone.

### 2.2. Correctness before performance

Correctness is never sacrificed for performance.

An optimized program that produces incorrect results is not faster — it is broken.

Ensure that:

- The original implementation is correct.
- The optimized implementation produces identical results.
- All edge cases and error paths are preserved.
- Thread safety is maintained.
- Resource management is correct.

### 2.3. Algorithmic complexity before micro-optimization

Algorithmic improvements provide orders-of-magnitude better results than micro-optimizations.

Always consider:

- Algorithmic complexity first.
- Data structure choice second.
- Implementation details last.

Do not micro-optimize an O(n²) algorithm when an O(n log n) alternative exists.

### 2.4. Measurable improvement

Every optimization must provide measurable improvement.

After implementing an optimization:

1. Measure the same metric as before.
2. Quantify the improvement.
3. Verify that the improvement is significant.
4. Verify that no regression was introduced.

If an optimization does not provide measurable improvement, reconsider whether it was worth the added complexity.

### 2.5. Simplicity over speed

Prefer simple, correct code over complex, fast code.

Only introduce complexity when:

- The performance problem is real and measured.
- The optimization provides significant improvement.
- No simpler alternative exists.
- The complexity is justified by the benefit.

## 3. Analysis Workflow

### Step 1. Understand the performance requirement

Identify:

- What is the expected performance?
- What is the acceptable performance?
- What is the current performance?
- What is the observed problem?
- Is the problem user-visible or internal?
- What are the data volume and call frequency expectations?

Do not optimize without a clear performance target.

### Step 2. Identify the scope

Determine what needs to be analyzed:

- A specific method or function.
- A class or module.
- An entire subsystem.
- Application-wide behavior.

Focus the analysis on the scope that matters.

### Step 3. Establish a baseline

Measure the current performance:

1. Identify the metric to measure (time, memory, allocations, I/O).
2. Construct a controlled test scenario.
3. Measure multiple times to account for variance.
4. Record the baseline measurement.
5. Document the test conditions.

The baseline must be reproducible and documented.

### Step 4. Identify the bottleneck

Use profiling and measurement to identify the actual bottleneck:

1. Profile the application under realistic conditions.
2. Identify the hottest code paths.
3. Identify the most frequent operations.
4. Identify the most expensive operations.
5. Identify resource contention (locks, I/O, network).
6. Identify memory allocation patterns.

Do not assume that the most obvious code path is the bottleneck.

### Step 5. Analyze the bottleneck

For each identified bottleneck:

1. Examine the algorithmic complexity.
2. Examine the data structure choice.
3. Examine memory allocation patterns.
4. Examine I/O patterns.
5. Examine synchronization overhead.
6. Examine platform-specific costs.
7. Examine cache locality and data layout.

Understand why the bottleneck exists before proposing an optimization.

### Step 6. Evaluate optimization options

For each bottleneck, consider possible optimizations:

- **Algorithmic** — use a better algorithm or data structure.
- **Structural** — reduce unnecessary work, avoid redundant operations.
- **Memory** — reduce allocations, avoid copies, use better layouts.
- **I/O** — batch operations, use buffering, reduce system calls.
- **Concurrency** — parallelize independent work, reduce contention.
- **Micro-optimization** — inline, unroll loops, optimize hot paths.

Evaluate each option by:

- Expected improvement.
- Implementation complexity.
- Risk of introducing defects.
- Impact on maintainability.
- Impact on readability.

### Step 7. Select the optimization

Select the optimization that provides:

- The best improvement-to-complexity ratio.
- The lowest risk.
- The least impact on maintainability.
- The best alignment with the performance requirement.

Do not select an optimization simply because it is technically clever.

### Step 8. Implement the optimization

Implement the selected optimization:

1. Make the minimal change that achieves the optimization.
2. Preserve all existing behavior.
3. Preserve all error handling.
4. Preserve all resource management.
5. Preserve thread safety.

Do not mix multiple unrelated optimizations into a single change.

### Step 9. Verify the optimization

Verify the optimization:

1. Measure the same metric as the baseline.
2. Quantify the improvement.
3. Verify that the result is correct.
4. Verify that no regression was introduced.
5. Verify that the improvement is significant.
6. Test on all relevant platforms if applicable.

If the optimization does not provide measurable improvement, revert it and reconsider.

### Step 10. Document the results

Document:

- The original performance problem.
- The identified bottleneck.
- The optimization applied.
- The measured improvement.
- Any trade-offs or limitations.
- What was verified.

## 4. Performance Metrics

### 4.1. Time

Measure:

- Wall-clock time.
- CPU time.
- Per-operation time.
- Throughput (operations per second).
- Latency (time per operation).

Use high-resolution timers for accurate measurement.

### 4.2. Memory

Measure:

- Total memory usage.
- Peak memory usage.
- Allocation frequency.
- Allocation size.
- Copy frequency.
- Garbage collection overhead (if applicable).

### 4.3. I/O

Measure:

- Read and write throughput.
- I/O latency.
- Number of I/O operations.
- Buffer utilization.
- System call frequency.

### 4.4. Concurrency

Measure:

- Thread utilization.
- Lock contention.
- Thread switch frequency.
- Deadlock and starvation incidents.
- Work distribution balance.

## 5. Common Performance Problems

### 5.1. Excessive allocations

Symptoms:

- High memory usage.
- Slow performance under load.
- GC pressure (if applicable).

Common causes:

- Allocating in tight loops.
- Creating temporary objects unnecessarily.
- String concatenation in loops.
- Unnecessary dynamic array resizing.

Optimization approaches:

- Pre-allocate buffers.
- Use object pools.
- Use stack-allocated records where appropriate.
- Avoid unnecessary temporaries.

### 5.2. String operations

Symptoms:

- Slow text processing.
- High allocation rate.
- Reference count churn.

Common causes:

- String concatenation in loops.
- Unnecessary string conversions.
- Implicit encoding conversions.
- Copying large strings.

Optimization approaches:

- Use `TStringList` or `TStringBuilder` for concatenation.
- Avoid unnecessary conversions.
- Use string views or pointers where possible.
- Pre-allocate buffers.

### 5.3. Unnecessary copying

Symptoms:

- High CPU usage for data movement.
- Slow collection operations.

Common causes:

- Passing large records by value.
- Copying dynamic arrays.
- Copying strings unnecessarily.
- Returning large values by value.

Optimization approaches:

- Pass large types by constant reference.
- Use `Move` for verified raw memory operations.
- Use pointers or indices instead of copies.
- Return small records by value, large ones by reference.

### 5.4. Virtual method overhead

Symptoms:

- Slow dispatch in tight loops.
- High method call overhead.

Common causes:

- Excessive virtual method calls in hot paths.
- Virtual methods that could be non-virtual.

Optimization approaches:

- Make methods non-virtual when overriding is not needed.
- Use inline methods for simple operations.
- Use direct calls in hot loops when the concrete type is known.

Do not eliminate virtual methods for architectural reasons. Only optimize when the hot path has been identified through profiling.

### 5.5. Lock contention

Symptoms:

- Threads waiting for locks.
- Poor scalability with thread count.
- Deadlock or starvation.

Common causes:

- Locks held too long.
- Locks with too broad scope.
- Nested locks causing contention.

Optimization approaches:

- Reduce lock scope.
- Reduce lock hold time.
- Use lock-free data structures where appropriate.
- Use read-write locks for read-heavy workloads.
- Redesign to eliminate shared state.

### 5.6. I/O bottlenecks

Symptoms:

- Slow file or network operations.
- High I/O latency.
- Blocked threads.

Common causes:

- Small, frequent I/O operations.
- Synchronous I/O in hot paths.
- Unbuffered I/O.
- Synchronous database queries.

Optimization approaches:

- Use buffered I/O.
- Batch operations.
- Use asynchronous I/O where appropriate.
- Cache frequently accessed data.

## 6. Profiling Tools

### 6.1. Compiler profiling switches

FPC provides profiling support:

| Switch | Purpose |
|---|---|
| `-Px` | gprof-compatible profiling |
| `-pg` | BSD-style profiling |
| `-dPROFILE` | Custom profile define |

### 6.2. Time measurement

For simple time measurement:

```pascal
uses
  SysUtils;

var
  Tick: Cardinal;
begin
  Tick := GetTickCount;
  // Code to measure.
  WriteLn(Format('Time: %d ms', [GetTickCount - Tick]));
end;
```

For higher resolution, use platform-specific high-resolution timer APIs.

### 6.3. Allocation tracking

Track allocations using:

- HeapTrc in keepreleased mode.
- Custom memory manager hooks.
- Allocation counters in debug builds.

### 6.4. Log-based profiling

Strategic log output can identify performance problems:

- Log entry and exit of hot methods.
- Log timing of expensive operations.
- Log allocation and deallocation patterns.

Do not use logging for production profiling. It adds overhead and obscures results.

## 7. Optimization Checklist

### Algorithmic

- [ ] Is the algorithmic complexity optimal for the data volume?
- [ ] Is the data structure appropriate for the access pattern?
- [ ] Can redundant operations be eliminated?

### Memory

- [ ] Are allocations minimized in hot paths?
- [ ] Are unnecessary copies eliminated?
- [ ] Is the memory layout cache-friendly?

### I/O

- [ ] Is I/O buffered?
- [ ] Are operations batched?
- [ ] Can I/O be asynchronous?

### Concurrency

- [ ] Is lock contention minimized?
- [ ] Is work distributed evenly?
- [ ] Are shared resources minimized?

### Micro-optimization

- [ ] Are hot methods inlined where appropriate?
- [ ] Are loops unrolled where beneficial?
- [ ] Is the compiler optimization level appropriate?

## 8. Performance Verification Standard

A performance optimization is considered verified only when:

1. The baseline measurement is documented.
2. The same metric is measured after optimization.
3. The improvement is quantified and significant.
4. Correctness is verified.
5. No regression is introduced.
6. The trade-off (complexity vs. improvement) is justified.
7. The result is tested on all relevant platforms.

An unmeasured optimization is not verified.

An optimization that does not provide measurable improvement should be reverted.

## 9. Final Engineering Standard

Performance optimization is a disciplined, evidence-based process.

The objective is not to make every part of the program as fast as possible.

The objective is to make the parts that matter fast enough, while maintaining correctness, clarity, and maintainability.

Measure first. Optimize second. Verify always.
