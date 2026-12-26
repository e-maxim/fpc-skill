# Memory Management in Free Pascal

**Version:** 1.0
**Scope:** Free Pascal, memory model, ownership, managed types, heaptrc diagnostics, exception-safe cleanup.

## 1. Purpose

This document defines memory management, resource ownership and memory diagnostics practices for industrial Free Pascal applications.

The primary objectives are:

- Prevent memory leaks.
- Prevent use-after-free.
- Prevent double-free.
- Ensure correct object ownership.
- Handle managed types safely.
- Ensure exception-safe resource cleanup.
- Detect memory corruption.
- Establish repeatable memory diagnostics procedures.

Memory correctness is a mandatory engineering requirement.

The agent must understand both the language-level memory model and the actual FPC runtime implementation.

## 2. Memory Model

FPC applications use several different memory management mechanisms.

Distinguish between:

### 2.1 Stack memory

Typically used for:
- Local variables.
- Parameters.
- Temporary values.
- Return values.

Stack-allocated values normally have automatic lifetime management.

Do not return pointers to local variables whose lifetime ends when the routine exits.

### 2.2 Heap memory

Used for:
- Class instances.
- Dynamically allocated records.
- Dynamic arrays.
- Strings.
- Other dynamically allocated data.

Heap memory must be managed according to the type's ownership and lifetime rules.

### 2.3 Managed types

FPC performs automatic initialization, reference management and finalization for managed types.

Examples:
- AnsiString.
- UnicodeString.
- Dynamic arrays.
- Interfaces.
- Variants.
- Records containing managed fields.

Do not treat managed types as ordinary raw memory.

### 2.4 External resources

Not all resources are managed by the Pascal heap manager.

Examples:
- File handles.
- Operating system handles.
- Sockets.
- Native graphics resources.
- Memory mapped files.
- External library allocations.
- GPU resources.

These require explicit lifecycle management.

A clean heaptrc report does not prove that all external resources have been released.

## 3. Ownership and Object Lifetime

Every dynamically allocated object must have a clearly defined ownership model.

### 3.1 Ownership models

Common models:

- Exclusive ownership.
- Parent-owned objects.
- Reference-counted ownership.
- Borrowed references.
- Explicit ownership transfer.

Prefer exclusive ownership when possible.

Avoid ambiguous ownership where multiple components independently assume responsibility for destruction.

### 3.2 Object creation

Every object created dynamically must have an identified destruction strategy.

Typical pattern:

```pascal
Obj := TMyObject.Create;
try
  Obj.Execute;
finally
  Obj.Free;
end;
```

The cleanup section must execute even when an exception occurs.

### 3.3 Ownership transfer

When ownership is transferred:

- Clearly identify the previous owner.
- Clearly identify the new owner.
- Prevent the previous owner from destroying the object.
- Ensure the new owner is responsible for cleanup.
- Consider failures during the transfer.

Do not use implicit ownership transfer without a clear contract.

### 3.4 Non-owning references

A non-owning reference does not control object lifetime.

Before using such a reference, ensure the referenced object is still alive.

Pay particular attention to:
- Event handlers.
- Callbacks.
- Observer relationships.
- Parent-child relationships.
- Cross-thread references.

### 3.5 Component ownership

Lazarus components frequently use parent ownership.

Understand the difference between:
- Component ownership (`Owner`).
- Visual containment (`Parent`).
- Other references to the component.

Do not confuse visual parentage with ownership.

Check the actual destruction behavior of the relevant component classes.

## 4. Managed Types

### 4.1 Strings

Strings are managed types.

Consider:
- Reference counting.
- Copy-on-write.
- Temporary values.
- Implicit conversions.
- Code page conversions.
- Lifetime of pointers obtained from strings.

Do not retain a `PChar` or pointer to string data beyond the lifetime or validity of the corresponding string storage.

Avoid unnecessary low-level modifications of string buffers.

### 4.2 Dynamic arrays

Dynamic arrays use managed memory.

Assignment and parameter passing have managed-type semantics.

Consider:
- Reference sharing.
- Copying.
- Reallocation.
- Reference lifetime.
- Array resizing.
- Nested managed elements.

Do not use `Move` or `FillChar` on managed arrays without a specifically verified implementation.

### 4.3 Interfaces

Interface lifetime depends on the interface model.

For reference-counted interfaces:
- Assignment can increase reference counts.
- Releasing references can destroy objects.
- Circular references can prevent destruction.

For non-reference-counted interfaces:
- Object lifetime must be managed separately.

Always verify the active FPC interface model.

### 4.4 Variants

Variants may allocate memory for their values and internal representations.

Use normal Variant assignment and finalization mechanisms.

Do not manipulate Variant internal data structures unless implementing a specifically verified low-level operation.

## 5. Records and Low-Level Memory Operations

Records containing managed fields require special treatment.

Dangerous operations include:

```pascal
FillChar(ARecord, SizeOf(ARecord), 0);
Move(Source, Destination, SizeOf(Source));
```

These operations bypass normal managed-type assignment and finalization semantics.

They can cause:
- Lost references.
- Incorrect reference counts.
- Double finalization.
- Memory corruption.
- Memory leaks.

Use ordinary assignment for managed records.

Use `FillChar` and `Move` only when the memory layout and managed-type restrictions have been verified.

For unmanaged binary structures, consider:
- Alignment.
- Packing.
- Padding.
- Endianness.
- Field sizes.
- Platform ABI.

## 6. Exception Safety

Resource cleanup must be guaranteed across exceptional execution paths.

### 6.1 try..finally

Use `try..finally` for deterministic cleanup.

```pascal
Stream := TFileStream.Create(FileName, fmOpenRead);
try
  ProcessStream(Stream);
finally
  Stream.Free;
end;
```

### 6.2 Multiple resources

When acquiring multiple resources, ensure each successfully acquired resource is released.

Prefer nested try..finally blocks or a clearly defined ownership object.

```pascal
Stream := TFileStream.Create(FileName, fmOpenRead);
try
  Buffer := TMemoryStream.Create;
  try
    ProcessData(Stream, Buffer);
  finally
    Buffer.Free;
  end;
finally
  Stream.Free;
end;
```

### 6.3 Constructors

Constructors can fail after partially acquiring resources.

Ensure partially acquired resources are released.

Do not assume that an exception during construction automatically cleans up every external resource acquired by the constructor.

### 6.4 Destructors

Destructors must release owned resources safely.

Consider:
- Inherited destructor calls.
- Partially initialized objects.
- Exceptions during cleanup.
- Repeated cleanup attempts.
- Dependencies between owned resources.

Do not allow cleanup failures to prevent the release of unrelated resources.

## 7. Pointers and Manual Allocation

Manual memory management requires explicit ownership.

Relevant operations include:

- `GetMem`
- `FreeMem`
- `AllocMem`
- `ReAllocMem`
- `New`
- `Dispose`

For each allocation, establish:
- Who owns the memory.
- Who is responsible for release.
- Which size and alignment requirements apply.
- Whether the allocated memory contains managed types.
- Whether the pointer can be retained or transferred.

Never free memory:
- More than once.
- With an incorrect size.
- Through an incompatible allocator.
- After ownership has been transferred.

Check allocation results where the API permits allocation failure to return nil.

## 8. Multithreaded Memory Safety

Memory management and object lifetime become more complicated in concurrent applications.

Identify:
- Which thread owns an object.
- Which threads can access it.
- Whether references can outlive the owner.
- Which synchronization protects access.
- When destruction becomes safe.

### 8.1 Shared objects

A shared object must not be destroyed while another thread can access it.

Use explicit shutdown protocols.

### 8.2 Synchronization objects

Never destroy a critical section, mutex or other synchronization primitive while any thread may still use it.

Before destruction:
1. Stop accepting new work.
2. Request worker termination.
3. Wake blocked workers where necessary.
4. Wait for worker termination.
5. Release shared resources.
6. Destroy synchronization objects.

### 8.3 Reference counting

Reference counting alone does not guarantee thread safety.

Verify:
- Atomicity of reference count operations.
- Object state synchronization.
- Thread-safe destruction.
- Lifetime of referenced dependencies.

Do not assume that an interface reference automatically makes the implementing object thread-safe.

## 9. Heap Leak Detection with HeapTrc

FPC provides a built-in heap debugging mechanism through the `heaptrc` unit.

It tracks heap allocation and deallocation and reports unreleased memory blocks when the application terminates.

It can also detect certain memory management inconsistencies, including:
- Incorrect block sizes during deallocation.
- Double-free situations.
- Invalid memory block operations.

### 9.1 Activation

Enable heap tracing using the compiler switch:

```bash
-gh
```

The compiler automatically inserts `heaptrc` in the appropriate position in the main program's unit initialization sequence.

Do not manually add `heaptrc` to the `uses` clause.

The unit must be inserted before other units that may allocate memory during initialization.

### 9.2 Source line information

Combine heap tracing with:

```bash
-gl
```

The `-gl` switch enables line information through the LineInfo mechanism.

It allows heaptrc call traces to include source filenames and line numbers when the relevant information is available.

Recommended command:

```bash
fpc -gh -gl MyApplication.lpr
```

For easier debugging, consider disabling optimization:

```bash
fpc -B -O- -gh -gl MyApplication.lpr
```

The `-O-` option is useful for diagnostic builds but is not a requirement for heaptrc itself.

The `-B` option forces recompilation of units.

### 9.3 MemoryCheck build mode

Every industrial Lazarus project should have a dedicated build mode for memory diagnostics.

Recommended build modes:

| Build mode | Purpose |
|---|---|
| Debug | Normal debugging |
| MemoryCheck | Heap tracing and memory diagnostics |
| Release | Production optimization |

MemoryCheck configuration:

```text
Compiler options:
  -gh
  -gl
  -O-
```

Recommended additional settings:
- Enable assertions where appropriate.
- Enable useful runtime checks.
- Include debug information.
- Keep separate output directories.
- Rebuild project units when changing diagnostic configuration.

Do not enable heap tracing in Release builds by default.

### 9.4 Lazarus configuration

In Lazarus:

1. Open Project Options.
2. Open Build Modes.
3. Create a new build mode named `MemoryCheck`.
4. Copy settings from `Debug`.
5. Open Compiler Options.
6. Add `-gh -gl -O-` to custom compiler options.
7. Configure separate executable and unit output directories.
8. Build and run using `MemoryCheck`.

Keep compiled units from different build modes separate to avoid configuration inconsistencies.

Do not add `heaptrc` manually to the project source.

### 9.5 Output and reports

By default, heaptrc produces a report when the application terminates.

The report includes information about:
- Total allocated memory.
- Remaining allocated blocks.
- Allocation addresses.
- Call traces.
- Detected memory inconsistencies.

Use `-gl` to obtain source locations where available.

For applications without a usable console, redirect the report to a file using the `HEAPTRC` environment variable.

Example:

```text
HEAPTRC=log=heap.log
```

For a more aggressive diagnostic configuration:

```text
HEAPTRC="keepreleased log=heap.log"
```

`keepreleased` retains released blocks for additional diagnostics. This can help investigate certain invalid accesses, but increases memory consumption substantially.

Environment variable syntax and output behavior should be checked for the target operating system.

### 9.6 HeapTrc limitations

HeapTrc is a heap memory diagnostic tool, not a complete memory safety system.

Important limitations:

- It does not detect every possible invalid memory access.
- It does not replace bounds checking.
- It does not automatically identify the logical owner of a leaked object.
- It does not detect every external resource leak.
- It changes memory allocation behavior and performance.
- Its report must be interpreted in the context of application shutdown and global state.

A remaining allocation is not automatically proof of an ownership defect.

Some allocations may be intentionally retained until process termination.

Investigate the allocation stack and application lifecycle before classifying a block as a defect.

### 9.7 Alternative memory managers

HeapTrc operates as a memory manager.

Do not combine it blindly with alternative memory managers such as `cmem` or custom memory manager implementations.

Verify allocator initialization order and compatibility before changing the memory manager.

The diagnostic configuration must use a consistent allocation and deallocation mechanism.

### 9.8 Programmatic control

The heap tracing state can be inspected using `UseHeapTrace` when the compiler has included heaptrc.

Example:

```pascal
function IsHeapTraceActive: Boolean;
begin
  {$if declared(UseHeapTrace)}
  Result := UseHeapTrace;
  {$else}
  Result := False;
  {$endif}
end;
```

The report can be suppressed by setting `UseHeapTrace` to `False`.

This does not unload heaptrc or replace its memory manager. It only changes reporting behavior.

Do not use runtime toggling as a substitute for configuring a dedicated diagnostic build.

## 10. Memory Diagnostic Procedure

When investigating a memory leak:

1. Build the application in MemoryCheck mode.
2. Start the application from a controlled state.
3. Execute a reproducible scenario.
4. Close windows, forms and owned components.
5. Stop background workers.
6. Release application-level resources.
7. Allow unit finalization to complete.
8. Inspect the heaptrc report.
9. Locate allocation call sites.
10. Determine the actual ownership defect.
11. Implement a minimal correction.
12. Repeat the test.
13. Verify that the leak no longer appears.

Do not investigate leaks using only a short application startup test.

Exercise the relevant functionality and lifecycle.

## 11. Leak Classification

Classify remaining allocations before modifying code.

### Category A: Actual ownership leak

An object or buffer was allocated and its owner failed to release it.

Action: Correct the ownership or cleanup logic.

### Category B: Lost reference

The last reference to an allocated object was overwritten or discarded.

Action: Identify the missing ownership transfer or cleanup.

### Category C: Circular reference

Reference-counted objects retain references to each other.

Action: Break the cycle using an appropriate ownership design.

### Category D: Global or process-lifetime allocation

Memory is intentionally retained until process termination.

Action: Verify that retention is intentional and bounded.

### Category E: External allocator

Memory is allocated by a native library or a different allocator.

Action: Investigate the allocator's own diagnostics and release contract.

### Category F: Shutdown or concurrency defect

A worker thread or callback retains an object during application termination.

Action: Correct shutdown ordering and object lifetime management.

## 12. Runtime Checks

Memory diagnostics should be complemented by other compiler checks.

Where supported and appropriate, consider:

```bash
-Cr
-Co
-Ct
```

These switches enable:
- Range checking.
- Overflow checking.
- Stack checking.

They are separate from heaptrc and should be configured according to the project's diagnostic requirements and target support.

Do not assume that enabling these switches detects all memory corruption.

## 13. Static Review Checklist

During code review, inspect:

- Every `Create` and corresponding destruction path.
- Every `GetMem` and `FreeMem`.
- Every `New` and `Dispose`.
- Every ownership transfer.
- Every pointer retained beyond the current routine.
- Every callback retaining an object reference.
- Every managed record modified using low-level memory operations.
- Every thread accessing shared objects.
- Every resource acquired before a possible exception.
- Every destructor and finalization path.

Pay special attention to error handling and early exits.

## 14. Verification Standard

A memory management change is considered verified only after the relevant lifecycle has been tested.

Where practical:
- Compile with MemoryCheck.
- Run the complete affected workflow.
- Inspect heaptrc output.
- Repeat the scenario.
- Verify exception paths.
- Verify shutdown behavior.
- Test concurrent execution where applicable.

A clean heaptrc report is useful evidence, but it does not prove the absence of all memory errors.

## 15. Final Rule

Memory management must be explicit in terms of ownership and lifecycle, even when the language provides automatic management for certain types.

The agent must prioritize deterministic cleanup, safe object lifetime and verifiable ownership contracts.

For industrial applications, MemoryCheck must be a repeatable build configuration rather than an occasional manual debugging option.
