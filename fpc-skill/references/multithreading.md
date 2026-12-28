# Multithreading and Synchronization

**Version:** 1.0 | **Scope:** Free Pascal, RTL/FCL, `Classes`, `SyncObjs`

## 1. Purpose

Goals: correct thread lifecycle, safe shared data access, predictable sync/cancellation, deadlock/race prevention, safe shutdown, efficient execution without unnecessary sync overhead.

**Using critical section around individual ops ≠ thread safety** if object lifetime not controlled.

## 2. Core Principles

### 2.1 Explicit synchronization policy

Every mutable shared resource needs documented sync strategy:

1. Thread confinement — one thread only.
2. Immutable data — init once, never modify.
3. Exclusive ownership transfer.
4. Lock-based synchronization.
5. Atomic operations for suitable scalars.

**Don't rely on execution order, scheduling, or incidental behavior.**

### 2.2 Sync ≠ lifetime

Critical section protects data only while thread owns lock. Doesn't guarantee: object still exists, another thread won't destroy it, waiting thread will proceed, object alive after lock released. **Lifetime controlled independently of lock.**

### 2.3 Explicit ownership

Every dynamic object needs defined owner. For shared: who creates, which threads access, read-only or mutable, who destroys, how guaranteed no thread still using on destroy. **Avoid ambiguous ownership.**

## 3. TThread Lifecycle

### 3.1 Creation

`Create` → `Start` → `Execute` → `Terminate` → `WaitFor` → `Free`.

**Verify constructor creates suspended thread.** Explicit lifecycle: construct → init required fields → configure properties → start → terminate when needed → wait → destroy. **Don't start before init complete.**

### 3.2 Cooperative Termination

`Terminate` sets request — thread must inspect.

```pascal
procedure TWorker.Execute;
begin
  while not Terminated do
  begin
    ProcessNextItem;
    if Terminated then Break;
  end;
end;
```

Long ops need cancellation points. **Don't use forced termination as normal shutdown.**

### 3.3 Blocking Operations

Indefinite block = can't react to `Terminated`. Strategies: cancellation event, finite timeout + termination check, cancellation-aware queue, explicit wake mechanism.

```pascal
while not Terminated do
begin
  if FWorkEvent.WaitFor(100) = wrSignaled then
    ProcessPendingWork;
end;
```

Timeout is example — select based on responsiveness and wake-up overhead.

## 4. Synchronization Primitives

### 4.1 TCriticalSection

```pascal
FLock.Enter;
try
  FValue := AValue;
finally
  FLock.Leave;
end;
```

Rules: pair Enter/Leave with try..finally, keep short, no slow I/O under lock, no external code/callbacks under lock, no waiting for other threads under lock, document lock ordering.

Protect coherent state transition, not every field assignment.

### 4.2 TCriticalSection Lifecycle

**Don't destroy CS while any thread:** owns it, waits to enter, may attempt to enter.

Shutdown sequence: mark shutting down → prevent new work → wake blocked → request termination → wait for workers → ensure no external access → destroy sync primitives → destroy owning object.

**CS lifetime ≥ every possible user's lifetime.**

### 4.3 TEvent

Signal state changes: wake worker, signal cancellation, signal init complete, signal shutdown start.

Manual-reset: stays signaled until reset. Auto-reset: resets after wait, releases one waiter. **Event ≠ queue** — doesn't count pending ops. Maintain explicit queue/counter with sync.

### 4.4 TThreadList

```pascal
L := FList.LockList;
try
  // Access list.
finally
  FList.UnlockList;
end;
```

Don't retain internal refs beyond protected period unless lifetime guaranteed. Don't execute lengthy ops under lock. For complex ops: copy refs/values under lock, process after release. **Protecting list ≠ protecting stored objects.**

### 4.5 Atomic Operations

For simple state: cancellation flags, ref counters, independent counters, single-atom state transitions. RTL: `InterlockedIncrement`, `InterlockedDecrement`, `InterlockedExchange`, compare-and-exchange. **Verify for target FPC version/platform.**

```pascal
InterlockedExchange(FStopping, 1);
```

**Atom changing pointer ≠ object stays alive.** Don't implement lock-free structures without understanding memory ordering, publication, ABA, reclamation. Lock-based usually preferable.

## 5. Shared Object Access

### 5.1 Multiple Workers

One object owns shared state, several workers operate on it, sync protects mutable data, separate shutdown controls lifetime. Expose thread-safe operations, not internal mutable fields.

```pascal
type
  TSharedState = class
  private
    FLock: TCriticalSection;
    FValue: Integer;
    FStopping: Boolean;
  public
    constructor Create;
    destructor Destroy; override;
    function TrySetValue(AValue: Integer): Boolean;
    function TryGetValue(out AValue: Integer): Boolean;
    procedure BeginShutdown;
  end;

function TSharedState.TrySetValue(AValue: Integer): Boolean;
begin
  FLock.Enter;
  try
    Result := not FStopping;
    if Result then FValue := AValue;
  finally
    FLock.Leave;
  end;
end;
```

Protects state + rejects after shutdown. **Doesn't guarantee object alive during method entry** — guarantee from owner or separate protocol.

### 5.2 Object Lifetime

Dangerous: thread destroys object while another enters method. Lock inside object can't solve — second thread must dereference before entering lock.

Solutions: owner joins all threads before destroy, owner controls access via lifetime gate, ref counting with safe acquisition, dedicated owner thread, never destroyed until app shutdown. **Simplest: owner ensures all users finished before destroy.**

### 5.3 Reference Counting

Naive sequence (read ptr → inc ref → use) unsafe if another thread can destroy between read and inc. **Obtaining reference must be synchronized with removal/destruction.** `IInterface` ref counting ≠ automatic solution for every shared-object lifetime problem. Verify model, impl, thread-safety.

## 6. Cancellation and Shutdown

### 6.1 Shutdown Protocol

1. Stop accepting tasks.
2. Publish stopping state.
3. Signal cancellation/wake blocked.
4. Finish/abandon pending per policy.
5. Wait for all workers.
6. Release shared resources.
7. Destroy sync primitives.
8. Destroy owning object.

**Order matters. Don't destroy queues/events/locks/shared objects while workers may access.**

### 6.2 Cancellation Policies

- Drain: finish queued tasks.
- Cancel pending: active finish, queued discard.
- Immediate cooperative: stop at next point.
- Deadline-based: bounded period then report incomplete.

**Policy must be explicit and consistent.**

### 6.3 Graceful Shutdown

```pascal
procedure TWorkerManager.Shutdown;
var
  I: Integer;
begin
  if FStopping then Exit;
  FStopping := True;
  for I := 0 to FWorkers.Count - 1 do
  begin
    FWorkers[I].Terminate;
    FWorkers[I].WakeUp;
  end;
  for I := 0 to FWorkers.Count - 1 do
    FWorkers[I].WaitFor;
  FreeAndNil(FWorkers);
end;
```

`WakeUp` illustrative — implement with actual blocking primitive. If Shutdown called concurrently: Boolean flag insufficient for safety. Consider: WaitFor from main thread, workers requiring main-thread sync to finish, deadlock potential.

## 7. Deadlocks and Race Conditions

### 7.1 Deadlock

Causes: inconsistent lock order, waiting while holding lock, sync-dependent callbacks under lock, circular queue deps, main thread blocked while workers need main-thread.

**Lock ordering rule:** globally consistent order (A → B → C). Never opposite order.

### 7.2 Race Conditions

Correctness depends on timing/ordering. Examples: check flag then act without sync, read ptr while another frees, update related fields independently, modify list while enumerate, destroy event while another waits. **Review every shared state transition, not just assignments.**

### 7.3 Lock Inversion

Don't call user code under internal locks. Callbacks/events/virtual methods/interfaces may acquire other locks or re-enter.

Safer pattern: acquire lock → update state → copy info for notification → release lock → invoke external code.

## 8. Thread Pools and Task Queues

### 8.1 Separate Concerns

Distinguish: task creation, submission, queue ownership, execution, cancellation, completion notification, task destruction. Queue needs explicit sync policy. **Don't destroy task while worker executing.**

### 8.2 Queue Design

Contains: protected collection, sync event, stopping state, documented ownership policy.

Worker loop: wait for work/shutdown → acquire lock → check shutdown/tasks → remove task → release lock → execute → repeat. **Execute outside queue lock.**

### 8.3 Backpressure

Bounded queue or overload policy when producer rate > processing rate: producer block, reject, replace obsolete, drop low-priority, coalesce, separate priority queues. **Unbounded queue = uncontrolled memory.**

## 9. Main Thread and GUI

LCL controls = main thread. Don't access from workers directly. Use `TThread.Synchronize`, `TThread.Queue`, app-level message queue.

Consider: Synchronize may block worker, WaitFor on main thread can deadlock if worker waiting for Synchronize, queued callbacks may outlive referenced objects, callback must not access destroyed form/component.

**Frequent updates: batch or queue, don't synchronize every small op.**

## 10. Exception Handling

Exceptions must not silently terminate workers or leave shared state inconsistent.

```pascal
procedure TWorker.Execute;
begin
  while not Terminated do
  begin
    try
      ExecuteNextTask;
    except
      on E: Exception do LogWorkerException(E);
    end;
  end;
end;
```

Distinguish recoverable task errors from errors invalidating worker/subsystem. **Don't allow exceptions cross thread boundaries without handling.**

## 11. Performance

Correctness first. Prefer: short critical sections, minimal shared mutable state, thread-local temps, update batching, immutable read-heavy snapshots, dedicated owner threads, coarse-grained sync when simplifies correctness. Avoid: excessive locking, busy waiting, repeated thread creation for short tasks, holding locks during I/O, unbounded queues, high-freq Synchronize. **Measure under realistic workloads.**

## 12. Diagnostics and Testing

Test lifecycle transitions, not just normal execution: shutdown idle/working/blocked, cancellation during long ops, concurrent submission/access, repeated init/shutdown, task exceptions, queue overload, object destruction with pending callbacks.

Diagnostics: thread/task IDs, state transition logging, worker start/stop, queue size/latency, lock timing, shutdown duration. **Stress test, repeat under different timing. One passing test ≠ thread safety.**

## 13. Checklist

**Ownership/lifetime:** documented owner per shared object, lifetime exceeds all users, no access after destroy begins, sync primitives destroyed after all users finish.

**Synchronization:** sync policy per mutable shared resource, exception-safe lock release, consistent lock ordering, no external callbacks under internal locks (without clear reason), atomic ops guarantees sufficient.

**Cancellation/shutdown:** cooperative termination, blocked workers awoken, new tasks rejected after shutdown, pending task behavior defined, all workers joined before shared resource destroy, concurrent shutdown safe.

**Reliability:** worker exceptions handled, main-thread sync can't deadlock on shutdown, queues have overload policy, lifecycle tested, diagnostic logging sufficient.

## 14. Source-Based Verification

Verify against actual FPC version/platform: `Classes` (TThread lifecycle/sync), `SyncObjs` (sync primitives), RTL atomics (declarations/platform impl), platform threading backends, FPC tests/regressions.

Pay attention to: constructor defaults/suspended behavior, FreeOnTerminate semantics, WaitFor behavior, Synchronize/Queue impl, event reset/wait semantics, atomic guarantees, platform sync behavior. **Don't assume Delphi docs describe FPC release behavior.**

## 15. Final Standard

Multithreaded component reliable when: (1) ownership explicit, (2) shared state consistently synced, (3) shutdown prevents new access + waits for users, (4) cancellation predictable, (5) sync primitives outlive every user, (6) failure/overload defined, (7) tested under concurrency, (8) version/platform assumptions verified.

**Central rule: never destroy shared resource until system proves no thread can access it.**
