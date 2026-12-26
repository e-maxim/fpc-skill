# Performance Engineering

**Version:** 1.0  
**Scope:** Free Pascal, RTL/FCL, Lazarus, algorithms, memory management, multithreading, graphics and system-level optimization.

## 1. Purpose

This document defines engineering practices for analyzing and optimizing the performance of Free Pascal applications.

The primary goals are:

- Identify actual performance bottlenecks.
- Optimize algorithms before low-level implementation details.
- Reduce unnecessary memory allocation and copying.
- Improve CPU and memory efficiency.
- Optimize multithreaded workloads.
- Improve graphics and rendering performance.
- Preserve correctness and compatibility.
- Measure and document optimization results.

Performance optimization must be evidence-driven. Do not optimize code based solely on intuition or assumptions.

## 2. Core Principles

### 2.1. Measure before optimizing

Before changing implementation details:

1. Define the performance problem.
2. Identify the affected workload.
3. Establish a reproducible baseline.
4. Measure execution time and resource consumption.
5. Locate the bottleneck.
6. Form a hypothesis.
7. Implement the smallest relevant change.
8. Repeat measurements under equivalent conditions.

Do not claim an optimization is successful without measurements.

### 2.2. Optimize the dominant cost

The largest performance gains usually come from eliminating unnecessary work rather than making individual instructions faster.

Prioritize:

1. Algorithmic complexity.
2. Unnecessary operations.
3. Excessive allocations and copies.
4. Cache and memory access patterns.
5. Synchronization overhead.
6. Expensive library or system calls.
7. Compiler-level and instruction-level optimizations.

Do not spend time optimizing a small method if the actual bottleneck is elsewhere.

### 2.3. Preserve correctness

An optimization is not an improvement if it introduces:

- Incorrect results.
- Data races.
- Memory corruption.
- Undefined behavior.
- Platform-specific failures.
- Unstable rendering.
- Difficult-to-reproduce defects.

Correctness must be verified before and after performance changes.

### 2.4. Understand the workload

Performance depends on the actual input distribution and execution environment.

Consider:

- Typical and worst-case input sizes.
- Frequency of operations.
- Data locality.
- Concurrency level.
- Memory pressure.
- Cache behavior.
- CPU architecture.
- Operating system.
- External library versions.

An optimization for a synthetic microbenchmark may make the real application slower.

## 3. Establishing a Baseline

### 3.1. Define measurable metrics

Choose metrics appropriate to the problem.

| Metric | Purpose |
|---|---|
| Execution time | Overall operation duration |
| Throughput | Operations per unit of time |
| Latency | Time required to complete an individual operation |
| CPU utilization | Processor consumption |
| Peak memory | Maximum memory usage |
| Allocation count | Allocation overhead |
| Memory bandwidth | Data transfer pressure |
| Lock contention | Synchronization overhead |
| Frame time | Rendering responsiveness |
| Startup time | Application initialization cost |

Do not use a single metric to represent overall performance when the workload has several important characteristics.

### 3.2. Repeat measurements

Measurements are affected by:

- Operating-system scheduling.
- Background processes.
- CPU frequency scaling.
- Cache state.
- Disk caching.
- Memory allocation state.
- Thermal throttling.

Use repeated runs and compare distributions rather than relying on one execution.

For latency-sensitive operations, record percentiles such as:

- Median (P50).
- P95.
- P99.
- Maximum, where meaningful.

Average execution time alone can hide occasional long pauses.

### 3.3. Control the environment

Record:

- FPC version.
- Lazarus version, when applicable.
- Target operating system.
- CPU architecture.
- Compiler options.
- Build mode.
- External library versions.
- Input dataset.
- Benchmark configuration.

Compare implementations using the same environment and equivalent workloads.

### 3.4. Baseline documentation

For significant optimization work, record:

```text
Operation:
Input:
Environment:
Compiler:
Build mode:
Optimization options:

Baseline:
  Execution time:
  Throughput:
  Peak memory:
  Other relevant metrics:

Expected bottleneck:
Measurement method:
```

This makes results reproducible and helps identify later regressions.

## 4. Algorithmic Optimization

### 4.1. Complexity first

Evaluate algorithmic complexity before changing low-level code.

Typical complexity classes:

| Complexity | Example |
|---|---|
| O(1) | Direct indexed access |
| O(log n) | Binary search |
| O(n) | Linear traversal |
| O(n log n) | Efficient comparison sorting |
| O(n²) | Nested full traversal |

Replacing an O(n²) algorithm with an O(n log n) algorithm can provide a much larger improvement than optimizing individual operations.

### 4.2. Reduce repeated work

Look for:

- Repeated calculations.
- Repeated string conversions.
- Repeated parsing.
- Duplicate searches.
- Unnecessary object construction.
- Repeated allocation of temporary collections.
- Repeated access to expensive properties.

Cache intermediate results only when their lifetime and invalidation rules are clear.

Avoid introducing caches that create stale data or complex synchronization requirements.

### 4.3. Select appropriate data structures

Choose structures based on actual access patterns.

Consider:

- Arrays for contiguous storage and indexed access.
- Dynamic arrays for resizable contiguous collections.
- Linked structures when stable node references or frequent insertion patterns justify them.
- Hash tables for efficient key lookup.
- Sorted arrays or trees for ordered lookup.
- Queues for producer-consumer workflows.

Do not choose a data structure based solely on asymptotic complexity. Memory locality and allocation overhead can dominate real-world performance.

### 4.4. Batch operations

When possible, replace many small operations with fewer larger operations.

Examples:

- Batch file writes.
- Batch database operations.
- Batch rendering updates.
- Batch notifications.
- Batch queue processing.

Batching can reduce API overhead, synchronization, and context switching.

## 5. Memory and Allocation Optimization

### 5.1. Allocation overhead

Frequent heap allocation can reduce performance through:

- Allocator overhead.
- Fragmentation.
- Synchronization inside memory managers.
- Cache misses.
- Increased memory pressure.

Identify allocation-heavy code before introducing pools or custom allocators.

### 5.2. Managed types

Free Pascal manages several types automatically, including:

- Long strings.
- Dynamic arrays.
- Reference-counted interfaces.
- Variants.
- Records containing managed fields.

Repeated assignments and temporary values can introduce reference-counting or allocation overhead.

Do not assume that assignment of a managed type is equivalent to copying a fixed-size record.

Understand the compiler-generated behavior for the selected type and FPC version.

### 5.3. Dynamic arrays

Avoid repeated resizing when the expected final size is known.

Prefer setting capacity or allocating an appropriate size in advance.

For repeated append operations, consider:

- `SetLength`.
- Explicit capacity management.
- Geometric growth.
- Reusing buffers.

Do not repeatedly allocate a new array for every appended element.

### 5.4. String optimization

String performance depends on:

- String type.
- Encoding.
- Length.
- Reference counting.
- Copy-on-write behavior.
- Conversion requirements.
- Temporary allocations.

For repeated concatenation, prefer preallocation or a suitable string-building strategy when measurements justify it.

Avoid unnecessary conversions between `string`, `UTF8String`, `UnicodeString`, and `RawByteString`.

Preserve the intended encoding and semantics.

### 5.5. Object reuse and pooling

Object pools and reusable buffers may help in allocation-intensive workloads.

However, pooling introduces additional complexity:

- Resetting object state.
- Ownership.
- Thread safety.
- Resource cleanup.
- Pool capacity.
- Retained memory.
- Failure handling.

Use pooling only when allocation measurements demonstrate a meaningful bottleneck.

A pool must never return an object that still contains state or resources from a previous use.

## 6. CPU and Compiler Optimization

### 6.1. Build modes

Maintain separate build configurations for different purposes.

Typical modes:

- Debug.
- MemoryCheck.
- Release.
- Benchmark.

Release builds should use verified optimization settings appropriate for the target compiler and platform.

Do not benchmark using a debug configuration unless debugging overhead is part of the target scenario.

### 6.2. Compiler optimization options

Free Pascal provides optimization options that influence generated code.

Examples include:

- `-O1`
- `-O2`
- `-O3`
- `-Oo...` for specific optimization controls where supported.

Exact behavior depends on FPC version, target architecture, and compiler configuration.

Do not assume that a higher optimization level always produces a faster executable.

Benchmark relevant options with representative workloads.

### 6.3. Range and runtime checks

Runtime checks can affect execution performance.

Examples include:

- Range checking.
- Overflow checking.
- Stack checking.
- Assertions.

Keep diagnostic configurations separate from production configurations.

Do not remove checks simply to improve benchmark numbers without understanding the safety implications.

### 6.4. Inlining

Inlining can reduce call overhead for small, frequently executed routines.

However, excessive inlining may:

- Increase executable size.
- Increase instruction-cache pressure.
- Complicate debugging.
- Produce no measurable improvement.

Use it selectively and verify generated behavior where necessary.

### 6.5. Generated code

When performance depends on compiler code generation, inspect generated assembly or compiler output.

Useful investigation questions:

- Is the routine actually inlined?
- Are unnecessary temporary values created?
- Are managed-type operations generated?
- Are bounds checks present?
- Are conversions repeated?
- Are expensive operations emitted inside loops?

Do not infer machine-level behavior solely from Pascal source syntax.

## 7. Data Access and Memory Locality

### 7.1. Cache locality

Modern CPUs are sensitive to memory access patterns.

Prefer predictable, sequential access when appropriate.

Contiguous arrays often outperform pointer-heavy structures because of:

- Better cache utilization.
- Reduced pointer chasing.
- Lower allocation overhead.
- Better prefetching.

### 7.2. Data-oriented design

For large datasets, consider whether the current object layout is appropriate.

Compare:

- Array of structures (AoS).
- Structure of arrays (SoA).

AoS:

```pascal
type
  TPoint = record
    X: Single;
    Y: Single;
    Z: Single;
  end;

var
  Points: array of TPoint;
```

SoA:

```pascal
var
  XValues: array of Single;
  YValues: array of Single;
  ZValues: array of Single;
```

AoS is convenient when operations consume all fields of one object.

SoA may be more efficient when operations process one field across many elements.

Choose based on actual access patterns.

### 7.3. Alignment and layout

When optimizing memory-intensive code, consider:

- Record alignment.
- Padding.
- Field ordering.
- Cache-line utilization.
- SIMD requirements.
- ABI constraints.

Do not change record packing or binary layout without checking serialization and external interface compatibility.

## 8. Multithreading Performance

### 8.1. Parallelism is not automatically faster

Threading introduces overhead:

- Thread creation.
- Context switching.
- Synchronization.
- Data transfer.
- Cache coherence.
- Scheduling.
- Contention.

Parallelize only when the workload has enough independent work to justify the overhead.

### 8.2. Granularity

Tasks that are too small may spend more time on scheduling and synchronization than on useful work.

Consider:

- Larger batches.
- Persistent worker pools.
- Reduced task creation.
- Local accumulation.
- Aggregation before shared updates.

### 8.3. Lock contention

Measure how much time threads spend waiting for locks.

Possible improvements:

- Reduce critical-section duration.
- Separate unrelated protected state.
- Batch updates.
- Use immutable snapshots.
- Reduce shared mutable data.
- Assign exclusive ownership to worker-local resources.

Do not split locks excessively without considering lock ordering and consistency requirements.

### 8.4. False sharing

False sharing occurs when independent variables accessed by different CPUs occupy the same cache line.

It can reduce scalability even when there are no logical data races.

For high-frequency counters or per-thread statistics, consider separating frequently modified data.

Verify the actual impact before introducing architecture-specific padding.

### 8.5. Scaling analysis

Measure performance with different worker counts.

For example:

```text
1 worker
2 workers
4 workers
8 workers
```

Compare throughput and latency.

If adding workers reduces performance, investigate:

- Memory bandwidth.
- Lock contention.
- Task granularity.
- CPU oversubscription.
- External resource bottlenecks.

Do not assume that the number of workers should always equal the number of CPU cores.

## 9. Graphics and Rendering Performance

### 9.1. Separate rendering stages

Analyze graphics performance by stage:

1. Data preparation.
2. Layout and transformation.
3. Geometry generation.
4. Rasterization.
5. Text rendering.
6. Bitmap operations.
7. Upload or presentation.
8. Repaint scheduling.

Measure each stage independently where possible.

### 9.2. Avoid unnecessary redraws

Reduce redundant rendering operations.

Consider:

- Dirty-region updates.
- Partial repainting.
- Cached intermediate results.
- Reusing geometry.
- Avoiding repeated layout calculations.
- Batching drawing operations.

Caching must include a correct invalidation strategy.

### 9.3. Bitmap operations

Bitmap performance depends on:

- Pixel format.
- Memory stride.
- Alignment.
- Image dimensions.
- Copying.
- Clipping.
- Alpha blending.
- Backend implementation.

Avoid assuming that logically equivalent bitmap operations have identical performance.

When optimizing low-level pixel processing, verify the exact memory layout and stride.

### 9.4. Text rendering

Text rendering may involve several expensive stages:

- Text measurement.
- Font selection.
- Shaping.
- Glyph layout.
- Rasterization.
- Clipping.
- Bitmap transfer.

Avoid recalculating layout when the text, font, and layout parameters have not changed.

Cache reusable layout information where the library permits it.

Verify invalidation when any relevant property changes.

### 9.5. Backend-specific optimization

Cairo, Pango, BGRABitmap, and LCL may have different performance characteristics across operating systems and versions.

Investigate the actual backend implementation.

Do not replace a correct rendering path with a faster-looking alternative until visual correctness has been verified.

For pixel-sensitive rendering, compare output images and inspect clipping, antialiasing, alpha, coordinate transforms, and pixel alignment.

## 10. I/O and External Operations

### 10.1. Avoid blocking the critical path

Disk, network, database, and external process operations can dominate application latency.

Consider:

- Asynchronous execution.
- Buffering.
- Batching.
- Caching.
- Connection reuse.
- Reduced serialization.
- Timeouts.

Do not move operations to worker threads without defining cancellation and resource ownership.

### 10.2. Buffering

Buffering can reduce the number of expensive system calls.

Choose buffer sizes based on measurements and workload characteristics.

Avoid excessive buffering that increases memory consumption or delays important data.

### 10.3. External library overhead

Repeated calls across a library boundary may introduce overhead.

Consider batching when the API supports it.

However, do not duplicate complex library functionality merely to eliminate a small call overhead.

## 11. Profiling and Diagnostic Tools

### 11.1. Profiling

Use profiling to identify where execution time is spent.

Possible approaches include:

- Sampling profilers.
- Instrumentation profilers.
- Function-level timing.
- Hardware performance counters.
- Application-specific telemetry.

Select a tool compatible with the target platform and FPC executable format.

Be aware that instrumentation can change timing and execution behavior.

### 11.2. Function-level timing

For focused investigations, measure individual operations.

Use a monotonic high-resolution timer when measuring short intervals.

Do not use wall-clock time as the primary measurement source for elapsed execution time.

Ensure that the measured interval excludes unrelated initialization or output operations unless those are part of the workload.

### 11.3. Memory profiling

Measure:

- Allocation frequency.
- Peak memory usage.
- Retained memory.
- Fragmentation where observable.
- Memory growth over time.

Heap tracing is useful for detecting leaks, but it is not a general-purpose performance profiler.

Do not use heavily instrumented memory-check builds to compare production performance.

### 11.4. Benchmark design

A benchmark should:

- Have a clearly defined workload.
- Use representative input data.
- Avoid unnecessary output.
- Include warm-up where relevant.
- Repeat measurements.
- Report relevant statistics.
- Be reproducible.

Avoid benchmarks that measure only an artificial loop while excluding the actual work performed by the application.

## 12. Optimization Workflow

Use the following workflow for significant performance improvements.

### Step 1: Define the problem

Describe what is slow, under which conditions, and what performance target is required.

### Step 2: Establish a baseline

Record the current behavior and metrics.

### Step 3: Identify the bottleneck

Use profiling or targeted measurements.

### Step 4: Form a hypothesis

Explain why the current implementation is expensive and why the proposed change should help.

### Step 5: Design the smallest change

Avoid unrelated refactoring.

### Step 6: Implement

Keep the implementation readable and preserve existing contracts.

### Step 7: Verify correctness

Run functional tests and relevant regression tests.

### Step 8: Measure again

Use the same environment and workload.

### Step 9: Analyze the result

Compare execution time, throughput, memory, and other relevant metrics.

### Step 10: Document

Record the change, measured effect, limitations, and environment.

## 13. Performance Review Checklist

### Measurement

- [ ] The bottleneck is supported by measurements.
- [ ] A reproducible baseline exists.
- [ ] The benchmark represents the actual workload.
- [ ] Results are based on repeated runs.
- [ ] The build configuration is documented.

### Implementation

- [ ] Algorithmic complexity has been considered.
- [ ] Unnecessary work has been eliminated.
- [ ] Allocation and copying overhead has been evaluated.
- [ ] Memory access patterns are appropriate.
- [ ] Synchronization overhead is understood.
- [ ] Platform-specific assumptions are verified.

### Correctness

- [ ] Functional behavior is preserved.
- [ ] Memory ownership remains correct.
- [ ] Thread safety is preserved.
- [ ] Edge cases are covered.
- [ ] Cross-platform behavior is verified.

### Results

- [ ] Performance improvement is measured.
- [ ] Memory impact is measured where relevant.
- [ ] No significant regressions were introduced.
- [ ] Limitations and trade-offs are documented.

## 14. Final Engineering Standard

An optimization is considered successful when:

1. The original bottleneck was identified using evidence.
2. The proposed change addresses that bottleneck.
3. Correctness is preserved.
4. Performance improvement is measurable and reproducible.
5. Memory and synchronization consequences are understood.
6. The result remains maintainable.
7. Platform and compiler differences have been considered.
8. The change does not introduce disproportionate complexity.

**The central rule: optimize measured bottlenecks, preserve correctness, and retain only changes whose benefits can be demonstrated.**
