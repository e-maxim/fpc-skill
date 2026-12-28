# Memory Management in Free Pascal

**Version:** 1.0 | **Scope:** Memory model, ownership, managed types, heaptrc diagnostics, exception-safe cleanup.

## 1. Purpose

Prevent: memory leaks, use-after-free, double-free. Ensure: correct ownership, safe managed types, exception-safe cleanup, memory corruption detection.

**Memory correctness = mandatory engineering requirement.** Understand language-level model AND actual FPC runtime implementation.

## 2. Memory Model

### 2.1 Stack

Local variables, parameters, temporaries, return values. Automatic lifetime. **Don't return pointers to locals** — lifetime ends at routine exit.

### 2.2 Heap

Class instances, dynamic records, dynamic arrays, strings, other dynamic data. Managed per ownership/lifetime rules.

### 2.3 Managed Types

Auto init, ref management, finalization: AnsiString, UnicodeString, dynamic arrays, interfaces, Variants, records with managed fields. **Don't treat as raw memory.**

### 2.4 External Resources

Not managed by Pascal heap: file handles, OS handles, sockets, native graphics, mem maps, external lib allocations, GPU resources. **Explicit lifecycle required. Clean heaptrc ≠ all external resources released.**

## 3. Ownership

Every dynamic object needs defined ownership.

### 3.1 Models

Exclusive ownership, parent-owned, reference-counted, borrowed refs, explicit transfer. **Prefer exclusive. Avoid ambiguous ownership.**

### 3.2 Creation

```pascal
Obj := TMyObject.Create;
try
  Obj.Execute;
finally
  Obj.Free;
end;
```

Cleanup must execute even on exception.

### 3.3 Ownership Transfer

Identify previous/new owner, prevent previous from destroying, ensure new responsible, consider transfer failures. **Don't use implicit transfer without clear contract.**

### 3.4 Non-owning References

Don't control lifetime. Ensure referenced object alive before use. Pay attention to: event handlers, callbacks, observers, parent-child, cross-thread refs.

### 3.5 Component Ownership

`Owner` = lifetime. `Parent` = visual containment. **Don't confuse Parent with ownership.** Check actual destruction behavior of component classes.

## 4. Managed Types

### 4.1 Strings

Ref counting, copy-on-write, temporaries, implicit conversions, code page conversions, pointer lifetime. **Don't retain PChar beyond string validity. Avoid low-level buffer modifications.**

### 4.2 Dynamic Arrays

Managed semantics on assignment/passing. Consider: ref sharing, copying, reallocation, lifetime, resizing, nested managed elements. **Don't use Move/FillChar on managed arrays without verified impl.**

### 4.3 Interfaces

Reference-counted: assignment increases refs, releasing can destroy, circular refs prevent destruction. Non-reference-counted: manage lifetime separately. **Verify active FPC interface model.**

### 4.4 Variants

Allocate memory for values/representations. Use normal assignment/finalization. **Don't manipulate internal structures without verified low-level operation.**

## 5. Records and Low-Level Operations

**Dangerous on records with managed fields:**

```pascal
FillChar(ARecord, SizeOf(ARecord), 0);
Move(Source, Destination, SizeOf(Source));
```

Bypass managed-type assignment/finalization → lost refs, incorrect ref counts, double finalization, memory corruption, leaks.

**Use ordinary assignment for managed records.** Use FillChar/Move only when memory layout and managed-type restrictions verified.

For unmanaged binary structures: alignment, packing, padding, endianness, field sizes, platform ABI.

## 6. Exception Safety

### 6.1 try..finally

```pascal
Stream := TFileStream.Create(FileName, fmOpenRead);
try
  ProcessStream(Stream);
finally
  Stream.Free;
end;
```

### 6.2 Multiple Resources

Nested try..finally or clearly defined ownership object:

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

### 6.3-6.4 Constructors/Destructors

Constructors: partially acquired resources must be released on failure. Destructors: release owned resources, consider inherited calls, partial init, exceptions during cleanup, repeated attempts, resource dependencies. **Don't let cleanup failures prevent unrelated resource release.**

## 7. Manual Allocation

`GetMem`/`FreeMem`, `AllocMem`/`ReAllocMem`, `New`/`Dispose`. For each: who owns, who releases, size/alignment, managed types?, retain/transfer?

**Never free:** more than once, wrong size, incompatible allocator, after ownership transfer. Check nil on failure-permitting APIs.

## 8. Multithreaded Memory Safety

Identify: owner thread, access threads, outliving refs, synchronization, safe destruction time.

### 8.1 Shared Objects

**Don't destroy while another thread accesses.** Use explicit shutdown protocols.

### 8.2 Synchronization Objects

**Don't destroy CS/mutex while any thread may use it.** Shutdown sequence: stop accepting work → request termination → wake blocked → wait for workers → release shared resources → destroy sync objects.

### 8.3 Reference Counting

Ref counting ≠ thread safety. Verify: atomicity, state sync, thread-safe destruction, dependency lifetime. **Interface ref ≠ thread-safe object.**

## 9. HeapTrc Diagnostics

### 9.1 Activation

Compiler switch `-gh`. **Don't manually add heaptrc to uses** — unit auto-inserted before units allocating during init.

### 9.2 Source Lines

Combine with `-gl` for source filenames/line numbers.

```bash
fpc -B -O- -gh -gl MyApplication.lpr   # diagnostic build
```

### 9.3 MemoryCheck Build Mode

Every industrial project needs dedicated MemoryCheck build mode.

| Mode | Purpose |
|---|---|
| Debug | Normal debugging |
| MemoryCheck | Heap tracing |
| Release | Production |

MemoryCheck config: `-gh -gl -O-`. Enable assertions, runtime checks, debug info. Separate output dirs. **Don't enable heaptrc in Release by default.**

### 9.4 Lazarus Config

Project Options → Build Modes → create `MemoryCheck` → copy from Debug → compiler options `-gh -gl -O-` → separate output dirs → build/run.

### 9.5 Output

Report: total allocated, remaining blocks, addresses, call traces, inconsistencies. Use `-gl` for source locations. Redirect with `HEAPTRC=log=heap.log`. Aggressive: `HEAPTRC="keepreleased log=heap.log"` (increases memory).

### 9.6 Limitations

Not complete memory safety: doesn't detect every invalid access, no bounds checking, doesn't identify logical leak owner, doesn't detect every external resource leak, changes allocation behavior/perf, report needs shutdown context interpretation. **Remaining allocation ≠ ownership defect.** Some allocations intentionally retained until process termination.

### 9.7 Alternative Memory Managers

Don't combine heaptrc with `cmem` or custom managers blindly. Verify allocator init order and compatibility.

### 9.8 Programmatic Control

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

`UseHeapTrace := False` suppresses report but doesn't unload heaptrc. **Don't use runtime toggling instead of dedicated diagnostic build.**

## 10. Leak Investigation Procedure

1. Build in MemoryCheck mode.
2. Start from controlled state.
3. Execute reproducible scenario.
4. Close windows/forms/owned components.
5. Stop background workers.
6. Release app-level resources.
7. Allow unit finalization.
8. Inspect heaptrc report.
9. Locate allocation call sites.
10. Determine ownership defect.
11. Implement minimal correction.
12. Repeat test.
13. Verify leak gone.

**Don't use short startup test only.** Exercise relevant functionality and lifecycle.

## 11. Leak Classification

| Category | Description | Action |
|---|---|---|
| A | Actual ownership leak — owner failed to release | Correct ownership/cleanup |
| B | Lost reference — last ref overwritten | Identify missing transfer/cleanup |
| C | Circular reference — ref-counted objects retain each other | Break cycle with ownership design |
| D | Global/process-lifetime — intentionally retained | Verify intentional and bounded |
| E | External allocator — native lib/different allocator | Investigate allocator diagnostics |
| F | Shutdown/concurrency defect — worker/callback retains during termination | Correct shutdown ordering |

## 12. Runtime Checks

Complement with: `-Cr` (range), `-Co` (overflow), `-Ct` (stack). Separate from heaptrc. **These don't detect all corruption.**

## 13. Code Review Checklist

Inspect: every Create/destruction path, GetMem/FreeMem, New/Dispose, ownership transfer, pointers retained beyond routine, callbacks retaining refs, managed records modified with low-level ops, threads accessing shared objects, resources acquired before exceptions, destructors/finalization paths. **Pay special attention to error handling and early exits.**

## 14. Verification Standard

Memory change verified after: lifecycle tested, MemoryCheck compiled, affected workflow run, heaptrc output inspected, scenario repeated, exception paths verified, shutdown tested, concurrent execution tested (where applicable).

**Clean heaptrc ≠ absence of all memory errors.**

## 15. Final Rule

Memory management must be explicit in ownership and lifecycle, even with automatic management for some types. Prioritize: deterministic cleanup, safe object lifetime, verifiable ownership contracts. **MemoryCheck = repeatable build config, not occasional manual debugging.**
