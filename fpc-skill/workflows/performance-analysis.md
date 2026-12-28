## 3. Analysis Workflow

### Step 1. Understand the performance requirement

Identify: expected performance, acceptable performance, current performance, observed problem, user-visible or internal, data volume and call frequency expectations. **Don't optimize without clear performance target.**

### Step 2. Identify the scope

Determine what needs analysis: specific method/function, class/module, entire subsystem, application-wide behavior. Focus on scope that matters.

### Step 3. Establish a baseline

Measure current performance: identify metric to measure (time, memory, allocations, I/O), construct controlled test scenario, measure multiple times for variance, record baseline measurement, document test conditions. **Baseline must be reproducible and documented.**

### Step 4. Identify the bottleneck

Use profiling and measurement to identify actual bottleneck: profile under realistic conditions, identify hottest code paths, identify most frequent operations, identify most expensive operations, identify resource contention (locks, I/O, network), identify memory allocation patterns. **Don't assume most obvious code path is bottleneck.**

### Step 5. Analyze the bottleneck

For each bottleneck: examine algorithmic complexity, data structure choice, memory allocation patterns, I/O patterns, synchronization overhead, platform-specific costs, cache locality and data layout. **Understand why bottleneck exists before proposing optimization.**

### Step 6. Evaluate optimization options

For each bottleneck, consider: **Algorithmic** — better algorithm/data structure. **Structural** — reduce unnecessary work, avoid redundant ops. **Memory** — reduce allocs, avoid copies, better layouts. **I/O** — batch ops, buffering, reduce sys calls. **Concurrency** — parallelize independent work, reduce contention. **Micro-optimization** — inline, unroll loops, optimize hot paths.

Evaluate each by: expected improvement, implementation complexity, risk of defects, impact on maintainability, impact on readability.

### Step 7. Select the optimization

Select optimization providing: best improvement-to-complexity ratio, lowest risk, least impact on maintainability, best alignment with performance requirement. **Don't select optimization just because technically clever.**

### Step 8. Implement the optimization

Make minimal change achieving optimization. Preserve: all existing behavior, all error handling, all resource management, thread safety. **Don't mix multiple unrelated optimizations into single change.**

### Step 9. Verify the optimization

Measure same metric as baseline, quantify improvement, verify result correct, verify no regression introduced, verify improvement significant, test on all relevant platforms if applicable. **If no measurable improvement, revert and reconsider.**

### Step 10. Document the results

Document: original performance problem, identified bottleneck, optimization applied, measured improvement, trade-offs or limitations, what verified.

## 4. Performance Metrics

### 4.1. Time

Wall-clock time, CPU time, per-operation time, throughput (ops/sec), latency (time per op). Use high-resolution timers.

### 4.2. Memory

Total memory usage, peak memory usage, allocation frequency/size, copy frequency, GC overhead (if applicable).

### 4.3. I/O

Read/write throughput, I/O latency, number of I/O ops, buffer utilization, system call frequency.

### 4.4. Concurrency

Thread utilization, lock contention, thread switch frequency, deadlock/starvation incidents, work distribution balance.

## 5. Common Performance Problems

### 5.1. Excessive allocations

Symptoms: high memory usage, slow performance under load, GC pressure.

Causes: allocating in tight loops, creating temp objects unnecessarily, string concatenation in loops, unnecessary dynamic array resizing.

**Approach:** pre-allocate buffers, use object pools, stack-allocated records where appropriate, avoid unnecessary temporaries.

### 5.2. String operations

Symptoms: slow text processing, high allocation rate, reference count churn.

Causes: string concatenation in loops, unnecessary conversions, implicit encoding conversions, copying large strings.

**Approach:** use `TStringStream` for concatenation, avoid unnecessary conversions, use string views/pointers where possible, pre-allocate buffers.

### 5.3. Unnecessary copying

Symptoms: high CPU usage for data movement, slow collection operations.

Causes: passing large records by value, copying dynamic arrays, copying strings, returning large values by value.

**Approach:** pass large types by const reference, use `Move` for verified raw memory ops, use pointers/indices instead of copies, return small records by value, large ones by reference.

### 5.4. Virtual method overhead

Symptoms: slow dispatch in tight loops, high method call overhead.

Causes: excessive virtual method calls in hot paths, virtual methods that could be non-virtual.

**Approach:** make methods non-virtual when overriding not needed, use inline methods for simple ops, use direct calls in hot loops when concrete type known. **Don't eliminate virtual methods for architectural reasons — only optimize when hot path identified through profiling.**

### 5.5. Lock contention

Symptoms: threads waiting for locks, poor scalability with thread count, deadlock/starvation.

Causes: locks held too long, locks with too broad scope, nested locks causing contention.

**Approach:** reduce lock scope/hold time, use lock-free data structures where appropriate, use read-write locks for read-heavy workloads, redesign to eliminate shared state.

### 5.6. I/O bottlenecks

Symptoms: slow file/network ops, high I/O latency, blocked threads.

Causes: small frequent I/O ops, synchronous I/O in hot paths, unbuffered I/O, synchronous DB queries.

**Approach:** buffered I/O, batch ops, async I/O where appropriate, cache frequently accessed data.

## 6. Profiling Tools

### 6.1. Compiler profiling switches

| Switch | Purpose |
|---|---|
| `-Px` | gprof-compatible profiling |
| `-pg` | BSD-style profiling |
| `-dPROFILE` | Custom profile define |

### 6.2. Time measurement

```pascal
uses SysUtils;
var Tick: Cardinal;
begin
  Tick := GetTickCount;
  // Code to measure.
  WriteLn(Format('Time: %d ms', [GetTickCount - Tick]));
end;
```

For higher resolution, use platform-specific high-resolution timer APIs.

### 6.3. Allocation tracking

HeapTrc in keepreleased mode, custom memory manager hooks, allocation counters in debug builds.

### 6.4. Log-based profiling

Strategic logging: log entry/exit of hot methods, timing of expensive ops, allocation/deallocation patterns. **Don't use logging for production profiling — adds overhead and obscures results.**

## 7. Optimization Checklist

**Algorithmic:** algorithmic complexity optimal for data volume? data structure appropriate for access pattern? redundant ops eliminated?

**Memory:** allocs minimized in hot paths? unnecessary copies eliminated? memory layout cache-friendly?

**I/O:** I/O buffered? ops batched? I/O can be asynchronous?

**Concurrency:** lock contention minimized? work distributed evenly? shared resources minimized?

**Micro-optimization:** hot methods inlined where appropriate? loops unrolled where beneficial? compiler optimization level appropriate?

## 8. Verification Standard

Performance optimization verified only when: (1) baseline measurement documented, (2) same metric measured after optimization, (3) improvement quantified and significant, (4) correctness verified, (5) no regression introduced, (6) trade-off (complexity vs improvement) justified, (7) result tested on all relevant platforms.

**An unmeasured optimization is not verified. An optimization without measurable improvement should be reverted.**

## 9. Final Engineering Standard

Performance optimization is a disciplined, evidence-based process.

Objective: make parts that matter fast enough, while maintaining correctness, clarity, and maintainability — **not to make every part as fast as possible.**

Measure first. Optimize second. Verify always.
