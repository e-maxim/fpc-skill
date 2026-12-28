# Performance Engineering

**Version:** 1.0 | **Scope:** FPC, RTL/FCL, Lazarus, algorithms, memory, multithreading, graphics, system optimization.

## 1. Purpose

Identify bottlenecks, optimize algorithms before low-level details, reduce allocation/copying, improve CPU/memory efficiency, optimize multithreading/graphics, preserve correctness/compatibility, measure/document results.

**Optimization must be evidence-driven. Don't optimize based on intuition.**

## 2. Core Principles

### 2.1 Measure before optimizing

Define problem → identify workload → establish baseline → measure time/resources → locate bottleneck → form hypothesis → implement smallest change → repeat measurements under equivalent conditions. **No claim of success without measurements.**

### 2.2 Optimize dominant cost

Largest gains from eliminating unnecessary work, not faster instructions. Priority: (1) algorithmic complexity → (2) unnecessary ops → (3) excessive alloc/copy → (4) cache/memory access → (5) sync overhead → (6) expensive lib/sys calls → (7) compiler/instruction-level. **Don't optimize small method if bottleneck elsewhere.**

### 2.3 Preserve correctness

Optimization ≠ improvement if it introduces: incorrect results, data races, memory corruption, UB, platform failures, unstable rendering, hard-to-reproduce defects. **Verify correctness before and after.**

### 2.4 Understand workload

Performance depends on: input distribution, execution environment. Consider: typical/worst-case sizes, op frequency, data locality, concurrency, memory pressure, cache, CPU arch, OS, ext lib versions. **Synthetic microbenchmark may make real app slower.**

## 3. Establishing Baseline

### 3.1 Metrics

| Metric | Purpose |
|---|---|
| Execution time | Operation duration |
| Throughput | Ops per time unit |
| Latency | Time per op |
| CPU utilization | Processor consumption |
| Peak memory | Max usage |
| Allocation count | Alloc overhead |
| Lock contention | Sync overhead |
| Frame time | Rendering responsiveness |
| Startup time | Init cost |

**Don't use single metric for multi-characteristic workload.**

### 3.2 Repeat Measurements

Affected by: OS scheduling, background processes, CPU scaling, cache state, disk caching, memory state, thermal throttling. **Use repeated runs, compare distributions, not single execution.**

For latency: record P50, P95, P99, max. Average hides long pauses.

### 3.3 Control Environment

Record: FPC/Lazarus version, target OS, CPU arch, compiler options, build mode, ext lib versions, input dataset, benchmark config. **Compare same environment and equivalent workloads.**

### 3.4 Documentation

```text
Operation:
Input:
Environment:
Compiler:
Build mode:
Optimization options:
Baseline: time/throughput/memory/other
Expected bottleneck:
Measurement method:
```

## 4. Algorithmic Optimization

### 4.1 Complexity First

O(1) → O(log n) → O(n) → O(n log n) → O(n²). **O(n²) → O(n log n) > optimizing individual ops.**

### 4.2 Reduce Repeated Work

Repeated calculations, string conversions, parsing, searches, object construction, temp collection alloc, expensive property access. Cache only when lifetime/invalidation clear. **Avoid stale data or complex sync from caches.**

### 4.3 Data Structures

Choose based on access patterns: arrays (contiguous, indexed), dynamic arrays (resizable), linked (stable node refs, frequent insert), hash tables (key lookup), sorted arrays/trees (ordered lookup), queues (producer-consumer). **Don't choose by asymptotic complexity alone — memory locality and alloc overhead dominate real perf.**

### 4.4 Batch Operations

Replace many small ops with fewer larger: file writes, DB ops, rendering updates, notifications, queue processing. Reduces API overhead, sync, context switching.

## 5. Memory and Allocation

### 5.1 Allocation Overhead

Frequent heap alloc reduces perf via: allocator overhead, fragmentation, sync inside managers, cache misses, memory pressure. **Identify allocation-heavy code before introducing pools.**

### 5.2 Managed Types

Auto-managed: long strings, dynamic arrays, ref-counted interfaces, Variants, records with managed fields. Repeated assignments/temp values = ref counting/alloc overhead. **Assignment ≠ fixed-size record copy.** Understand compiler behavior for selected type and FPC version.

### 5.3 Dynamic Arrays

Avoid repeated resizing when final size known. Set capacity or allocate size in advance. For appends: `SetLength`, explicit capacity, geometric growth, buffer reuse. **Don't allocate new array for every element.**

### 5.4 String Optimization

Depends on: type, encoding, length, ref counting, copy-on-write, conversion needs, temporaries. For repeated concatenation: preallocation or string-building strategy when measurements justify. **Avoid unnecessary conversions between string/UTF8String/UnicodeString/RawByteString.** Preserve encoding/semantics.

### 5.5 Object Reuse and Pooling

Pools help allocation-intensive workloads but add complexity: reset state, ownership, thread safety, cleanup, capacity, retained memory, failure handling. **Use only when alloc measurements show bottleneck. Pool must never return object with stale state/resources.**

## 6. CPU and Compiler Optimization

### 6.1 Build Modes

Debug, MemoryCheck, Release, Benchmark. Release = verified optimization for target compiler/platform. **Don't benchmark debug config unless debugging overhead is target scenario.**

### 6.2 Compiler Options

`-O1`, `-O2`, `-O3`, `-Oo...`. Behavior depends on FPC version, target arch, config. **Higher optimization ≠ faster executable. Benchmark with representative workloads.**

### 6.3 Runtime Checks

Range, overflow, stack, assertions affect perf. Keep diagnostic configs separate from production. **Don't remove checks just for benchmark numbers without understanding safety implications.**

### 6.4 Inlining

Reduces call overhead for small, frequent routines. Excessive inlining: increases exe size, instruction-cache pressure, complicates debugging, may show no improvement. **Use selectively, verify where needed.**

### 6.5 Generated Code

When perf depends on code gen: inspect assembly. Questions: actually inlined? unnecessary temporaries? managed-type ops generated? bounds checks? repeated conversions? expensive ops in loops? **Don't infer machine behavior from Pascal syntax alone.**

## 7. Data Access and Memory Locality

### 7.1 Cache Locality

Modern CPUs sensitive to access patterns. Prefer predictable sequential access. **Contiguous arrays often outperform pointer-heavy structures: better cache, less pointer chasing, lower alloc overhead, better prefetching.**

### 7.2 Data-Oriented Design

For large datasets: AoS vs SoA.

AoS (convenient when ops consume all fields of one object):
```pascal
type TPoint = record X, Y, Z: Single; end;
var Points: array of TPoint;
```

SoA (efficient when ops process one field across many):
```pascal
var XValues, YValues, ZValues: array of Single;
```

**Choose based on actual access patterns.**

### 7.3 Alignment and Layout

For memory-intensive code: record alignment, padding, field ordering, cache-line utilization, SIMD, ABI constraints. **Don't change packing/layout without checking serialization/external compatibility.**

## 8. Multithreading Performance

### 8.1 Parallelism ≠ Faster

Threading overhead: creation, context switch, sync, data transfer, cache coherence, scheduling, contention. **Parallelize only when enough independent work justifies overhead.**

### 8.2 Granularity

Small tasks: more scheduling/sync than useful work. Consider: larger batches, persistent worker pools, reduced task creation, local accumulation, aggregation before shared updates.

### 8.3 Lock Contention

Measure time waiting for locks. Improvements: reduce critical section duration, separate unrelated protected state, batch updates, immutable snapshots, reduce shared mutable data, exclusive ownership for worker-local resources. **Don't split locks excessively without considering ordering/consistency.**

### 8.4 False Sharing

Independent vars on different CPUs in same cache line reduce scalability even without logical races. For high-freq counters/per-thread stats: separate frequently modified data. **Verify actual impact before arch-specific padding.**

### 8.5 Scaling Analysis

Measure with different worker counts (1, 2, 4, 8). Compare throughput/latency. If adding workers reduces perf: investigate memory bandwidth, lock contention, task granularity, CPU oversubscription, ext resource bottlenecks. **Worker count ≠ CPU cores.**

## 9. Graphics and Rendering Performance

### 9.1 Separate Stages

Analyze by: data prep, layout/transform, geometry gen, rasterization, text render, bitmap ops, upload/presentation, repaint scheduling. **Measure each stage independently.**

### 9.2 Avoid Unnecessary Redraws

Dirty-region updates, partial repaint, cached intermediates, reuse geometry, avoid repeated layout calcs, batch drawing. **Cache must include correct invalidation.**

### 9.3 Bitmap Operations

Depends on: pixel format, stride, alignment, dimensions, copying, clipping, alpha blending, backend impl. **Avoid assuming logically equivalent ops have identical perf. Verify memory layout and stride.**

### 9.4 Text Rendering

Expensive stages: measurement, font selection, shaping, glyph layout, rasterization, clipping, bitmap transfer. **Avoid recalculating layout when text/font/params unchanged. Cache where library permits. Verify invalidation on property change.**

### 9.5 Backend-Specific

Cairo, Pango, BGRABitmap, LCL have different perf across OS/versions. **Investigate actual backend. Don't replace correct path with faster-looking alternative without visual correctness verification. For pixel-sensitive rendering: compare output images, inspect clipping, antialiasing, alpha, transforms, pixel alignment.**

## 10. I/O and External Operations

### 10.1 Avoid Blocking Critical Path

Disk, network, DB, ext process ops dominate latency. Consider: async execution, buffering, batching, caching, connection reuse, reduced serialization, timeouts. **Don't move to workers without defining cancellation/ownership.**

### 10.2 Buffering

Reduces expensive sys calls. Choose sizes based on measurements/workload. **Avoid excessive buffering increasing memory or delaying data.**

### 10.3 External Library Overhead

Repeated cross-boundary calls = overhead. Batch when API supports. **Don't duplicate complex library functionality for small call overhead.**

## 11. Profiling and Diagnostics

### 11.1 Profiling

Sampling, instrumentation, function-level timing, hardware counters, app telemetry. **Tool compatible with target platform/FPC format. Instrumentation changes timing.**

### 11.2 Function Timing

Measure individual ops. Use monotonic high-res timer for short intervals. **Exclude unrelated init/output unless part of workload.**

### 11.3 Memory Profiling

Allocation frequency, peak memory, retained memory, fragmentation, growth over time. **Heap tracing = leak detection, not general perf profiler. Don't use instrumented memory-check builds for production perf comparison.**

### 11.4 Benchmark Design

Defined workload, representative data, no unnecessary output, warm-up where relevant, repeated measurements, relevant stats, reproducible. **Avoid measuring artificial loop excluding actual work.**

## 12. Optimization Workflow

1. Define problem: what slow, conditions, performance target.
2. Establish baseline: current behavior and metrics.
3. Identify bottleneck: profiling or targeted measurements.
4. Form hypothesis: why current expensive, why change helps.
5. Design smallest change: no unrelated refactoring.
6. Implement: readable, preserve contracts.
7. Verify correctness: functional/regression tests.
8. Measure again: same environment/workload.
9. Analyze result: time, throughput, memory, other metrics.
10. Document: change, measured effect, limitations, environment.

## 13. Review Checklist

**Measurement:** bottleneck by measurements, reproducible baseline, benchmark represents actual workload, repeated runs, documented build config.

**Implementation:** algorithmic complexity considered, unnecessary work eliminated, alloc/copy evaluated, memory access appropriate, sync overhead understood, platform assumptions verified.

**Correctness:** functional behavior preserved, memory ownership correct, thread safety preserved, edge cases covered, cross-platform verified.

**Results:** improvement measured, memory impact measured, no significant regressions, limitations/trade-offs documented.

## 14. Final Standard

Optimization successful when: (1) bottleneck identified by evidence, (2) change addresses that bottleneck, (3) correctness preserved, (4) improvement measurable/reproducible, (5) memory/sync consequences understood, (6) remains maintainable, (7) platform/compiler differences considered, (8) doesn't introduce disproportionate complexity.

**Central rule: optimize measured bottlenecks, preserve correctness, retain only changes with demonstrated benefits.**
