# Multithreading and Synchronization

**Version:** 1.0  
**Scope:** Free Pascal, RTL/FCL, `Classes`, `SyncObjs`

## 1. Purpose

This document defines engineering practices for multithreaded applications written in Free Pascal.

The primary goals are:

- Correct thread lifecycle management.
- Safe access to shared objects and data.
- Predictable synchronization and cancellation.
- Deadlock and race-condition prevention.
- Safe shutdown and resource destruction.
- Efficient execution without unnecessary synchronization overhead.

Multithreading must be designed around explicit ownership, synchronization, and lifetime guarantees. Using a critical section around individual operations is not sufficient if the lifetime of the protected object is not controlled.

## 2. Core Principles

### 2.1. Shared state must have an explicit synchronization policy

Every mutable resource accessed by multiple threads must have a documented synchronization strategy.

Possible strategies:

1. Thread confinement — only one thread accesses the resource.
2. Immutable data — the resource is initialized once and never modified.
3. Exclusive ownership transfer — ownership moves between threads.
4. Lock-based synchronization — access is protected by a synchronization primitive.
5. Atomic operations — used for suitable independent scalar state transitions.

Do not rely on assumptions about execution order, thread scheduling, or incidental implementation behavior.

### 2.2. Synchronization and lifetime are separate concerns

A critical section protects data only while a thread successfully owns the lock.

It does not guarantee that:

- The object containing the critical section still exists.
- Another thread will not destroy the object.
- A thread waiting to enter the critical section will eventually proceed.
- The protected object will remain alive after the lock is released.

Object lifetime must be controlled independently of the lock protecting its internal state.

### 2.3. Prefer explicit ownership

Every dynamically allocated object should have a clearly defined owner.

For shared objects, document:

- Who creates the object.
- Which threads may access it.
- Whether access is read-only or mutable.
- Who is responsible for destruction.
- How the application guarantees that no thread is still using the object when it is destroyed.

Avoid ambiguous ownership where several threads can independently decide to free the same object.

## 3. TThread Lifecycle

### 3.1. Thread creation

Free Pascal provides `TThread` in the `Classes` unit.

Important lifecycle operations include:

- `Create` — constructs the thread object.
- `Start` — starts execution for a suspended thread.
- `Execute` — thread entry point.
- `Terminate` — requests cooperative termination.
- `WaitFor` — waits for thread completion.
- `Free` — destroys the thread object.

The exact constructor behavior depends on the constructor overload and FPC version. Explicitly verify whether the selected constructor creates a suspended thread.

Prefer an explicit lifecycle:

1. Construct the thread.
2. Initialize all fields required by `Execute`.
3. Configure thread properties.
4. Start the thread.
5. Request termination when necessary.
6. Wait for completion.
7. Destroy the thread object.

Do not start a thread before its initialization is complete.

### 3.2. Cooperative termination

`TThread.Terminate` does not forcibly stop a thread. It sets a termination request that the thread must periodically inspect.

Typical pattern:

```pascal
procedure TWorker.Execute;
begin
  while not Terminated do
  begin
    ProcessNextItem;

    if Terminated then
      Break;
  end;
end;
```

Long-running operations must provide cancellation points.

For example, a worker processing a large collection should periodically check its termination state rather than waiting until the entire collection has been processed.

Do not use forced thread termination as a normal shutdown mechanism. It can interrupt execution while locks are held or resources are partially modified.

### 3.3. Blocking operations

A thread blocked indefinitely in an operation cannot react promptly to `Terminated`.

Examples:

- Waiting on an event.
- Waiting on a queue.
- Blocking network or file operations.
- Waiting for another thread.
- Waiting on a synchronization primitive.

Use one of the following strategies:

- A dedicated cancellation event.
- A finite timeout followed by a termination check.
- A cancellation-aware queue or operation.
- A mechanism that explicitly wakes the blocked thread.

Example:

```pascal
while not Terminated do
begin
  if FWorkEvent.WaitFor(100) = wrSignaled then
    ProcessPendingWork;
end;
```

The timeout is an example, not a universal recommendation. Select it based on responsiveness and wake-up overhead.

## 4. Synchronization Primitives

### 4.1. TCriticalSection

`TCriticalSection` provides mutual exclusion for threads accessing shared data.

Typical usage:

```pascal
FLock.Enter;
try
  FValue := AValue;
finally
  FLock.Leave;
end;
```

Rules:

- Always pair `Enter` with `Leave`.
- Use `try..finally`.
- Keep critical sections short.
- Do not perform slow I/O while holding a lock.
- Avoid calling external code or callbacks while holding a lock.
- Avoid waiting for another thread while holding a lock.
- Document lock ordering when multiple locks are involved.

A critical section should protect a coherent state transition, not necessarily every individual field assignment.

For example, if several fields represent one logical state, update them under the same lock.

### 4.2. TCriticalSection lifecycle

A critical section must not be destroyed while any thread:

- Owns it.
- Is waiting to enter it.
- May attempt to enter it in the future.

Calling `Free` on the critical section does not provide synchronization with threads that use it.

A correct shutdown protocol must first prevent new accesses and then wait until all existing users have finished.

Recommended sequence:

1. Mark the owning object as shutting down.
2. Prevent new work from being submitted.
3. Wake blocked workers if necessary.
4. Request worker termination.
5. Wait for all workers to finish.
6. Ensure no external caller can still access the object.
7. Destroy synchronization primitives.
8. Destroy the owning object.

The lifetime of the critical section must be at least as long as the lifetime of every possible user.

### 4.3. TEvent

`TEvent` is useful for signaling state changes between threads.

Typical use cases:

- Wake a worker when new work arrives.
- Signal cancellation.
- Notify that initialization is complete.
- Signal that shutdown has started.

Understand the difference between event modes:

- Manual-reset event: remains signaled until explicitly reset.
- Auto-reset event: automatically resets after a successful wait, typically releasing one waiter.

Do not assume that an event is equivalent to a queue. An event signals that something happened; it does not necessarily count the number of pending operations.

If multiple work items must be processed, maintain an explicit queue or counter protected by an appropriate synchronization mechanism.

### 4.4. TThreadList

`TThreadList` provides synchronized access to a list.

Use its locking mechanism consistently:

```pascal
L := FList.LockList;
try
  // Access the list.
finally
  FList.UnlockList;
end;
```

Do not retain references to internal list elements beyond the protected period unless their lifetime is independently guaranteed.

Avoid executing lengthy operations while holding the list lock.

For complex operations, consider copying the required references or values under the lock and processing them after releasing it.

Remember that protecting the list structure does not automatically protect the objects stored inside it.

### 4.5. Atomic operations

Atomic operations are appropriate for simple state variables such as:

- Cancellation flags.
- Reference counters.
- Independent counters.
- State transitions that fit into one atomic operation.

Free Pascal provides atomic operations through RTL facilities such as `InterlockedIncrement`, `InterlockedDecrement`, `InterlockedExchange`, and compare-and-exchange operations. Exact declarations and availability should be verified for the target FPC version and platform.

Example:

```pascal
InterlockedExchange(FStopping, 1);
```

Atomic operations do not automatically make a group of related fields consistent.

For example, changing a pointer atomically does not guarantee that the pointed-to object remains alive.

Do not implement lock-free structures without understanding memory ordering, publication guarantees, ABA problems, and reclamation of objects.

For ordinary application code, a well-designed lock-based solution is usually preferable to an unnecessarily complex lock-free implementation.

## 5. Shared Object Access

### 5.1. Shared object with multiple worker threads

An object may be accessed by several independent `TThread` instances.

A common architecture is:

- One object owns the shared state.
- Several worker threads perform operations on that state.
- A synchronization mechanism protects mutable data.
- A separate shutdown protocol controls object lifetime.

The object should expose thread-safe operations rather than exposing internal mutable fields.

Example:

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
```

Example operation:

```pascal
function TSharedState.TrySetValue(AValue: Integer): Boolean;
begin
  FLock.Enter;
  try
    Result := not FStopping;

    if Result then
      FValue := AValue;
  finally
    FLock.Leave;
  end;
end;
```

This protects the internal state and rejects operations after shutdown has started.

However, it does not by itself guarantee that the object will remain alive while a caller is entering the method. That guarantee must come from the owner or a separate lifetime-management protocol.

### 5.2. Object lifetime and external callers

A particularly dangerous situation occurs when one thread destroys an object while another thread is about to call one of its methods.

A lock inside the object cannot solve this problem because the second thread must dereference the object before it can enter the lock.

Possible solutions:

- The owner joins all threads before destruction.
- The owner controls access through a separate lifetime gate.
- The application uses reference counting with a correctly designed acquisition protocol.
- Access is serialized through a dedicated owner thread.
- The object is never destroyed until the application-wide shutdown phase.

The simplest reliable solution is often to make the owner responsible for ensuring that all users have finished before destruction.

### 5.3. Reference counting

Reference counting can help manage shared object lifetime, but only when acquisition and release are themselves safe.

A naive sequence such as:

1. Read a shared object pointer.
2. Increment its reference count.
3. Use the object.

is not safe if another thread can destroy the object between steps 1 and 2.

The process of obtaining a reference must be synchronized with the process of removing and destroying the object.

Do not assume that `IInterface` reference counting automatically solves every shared-object lifetime problem. Verify the interface model, reference-counting implementation, and thread-safety properties.

## 6. Cancellation and Shutdown

### 6.1. Shutdown is a protocol

Shutdown should be designed before implementing worker threads.

A typical protocol:

1. Stop accepting new tasks.
2. Publish the stopping state.
3. Signal cancellation or wake blocked workers.
4. Allow workers to finish or abandon pending work according to the policy.
5. Wait for all workers.
6. Release shared resources.
7. Destroy synchronization primitives.
8. Destroy the owning object.

The order matters.

Do not destroy queues, events, locks, or shared objects while workers may still access them.

### 6.2. Cancellation policies

Choose a clear policy for pending work:

- Drain: workers finish all queued tasks before exiting.
- Cancel pending: active tasks may finish, but queued tasks are discarded.
- Immediate cooperative cancellation: workers stop at their next cancellation point.
- Deadline-based shutdown: workers are given a bounded period to finish, after which the application reports an incomplete shutdown.

The policy should be explicit and consistent across the application.

### 6.3. Graceful shutdown example

The following is a conceptual example. It assumes that the owner controls the worker collection and that no external code can create new workers during shutdown.

```pascal
procedure TWorkerManager.Shutdown;
var
  I: Integer;
begin
  if FStopping then
    Exit;

  FStopping := True;

  // Wake workers and request termination.
  for I := 0 to FWorkers.Count - 1 do
  begin
    FWorkers[I].Terminate;
    FWorkers[I].WakeUp;
  end;

  // Wait for all workers.
  for I := 0 to FWorkers.Count - 1 do
    FWorkers[I].WaitFor;

  // Only now can worker-related resources be destroyed.
  FreeAndNil(FWorkers);
end;
```

`WakeUp` is illustrative and must be implemented using the actual blocking primitive used by the worker.

If `Shutdown` may be called concurrently, its own execution must be serialized. A simple Boolean flag is not sufficient to make concurrent shutdown calls safe.

Also consider whether `WaitFor` can be called from the main thread, whether workers require main-thread synchronization to finish, and whether waiting can create a deadlock.

## 7. Deadlocks and Race Conditions

### 7.1. Deadlock

A deadlock occurs when threads wait indefinitely for resources or events that cannot become available.

Common causes:

- Acquiring locks in inconsistent order.
- Waiting for another thread while holding a lock.
- Calling synchronization-dependent callbacks while holding a lock.
- Circular dependencies between worker queues.
- Blocking the main thread while workers require main-thread execution.

Lock ordering rule:

If an operation needs multiple locks, acquire them in a globally consistent order.

For example:

```text
Lock A -> Lock B -> Lock C
```

Never allow another code path to acquire the same locks in the opposite order.

### 7.2. Race conditions

A race condition occurs when correctness depends on the timing or ordering of concurrent operations.

Typical examples:

- Checking a flag and then acting on it without synchronization.
- Reading a pointer while another thread frees the object.
- Updating related fields independently.
- Modifying a list while another thread enumerates it.
- Destroying an event while another thread is waiting on it.

Review every shared state transition, not just individual assignments.

### 7.3. Avoid lock inversion

Do not call arbitrary user code while holding internal locks.

Callbacks, event handlers, virtual methods, and interface calls may acquire other locks or invoke code that re-enters the original object.

A safer pattern:

1. Acquire the lock.
2. Update internal state.
3. Copy the information needed for notification.
4. Release the lock.
5. Invoke external code.

This reduces the risk of deadlocks and unexpected reentrancy.

## 8. Thread Pools and Task Queues

### 8.1. Separate task ownership from worker execution

A thread pool should distinguish:

- Task creation.
- Task submission.
- Task queue ownership.
- Task execution.
- Cancellation.
- Completion notification.
- Task destruction.

The queue should have an explicit synchronization policy.

A task should not be destroyed while a worker is executing it.

### 8.2. Queue design

A typical queue contains:

- A protected task collection.
- A synchronization event.
- A stopping state.
- A documented task ownership policy.

A worker loop conceptually performs:

```text
Wait for work or shutdown
        |
        v
Acquire queue lock
        |
        v
Check shutdown and pending tasks
        |
        v
Remove one task from queue
        |
        v
Release queue lock
        |
        v
Execute task
        |
        v
Repeat
```

Execute tasks outside the queue lock.

Otherwise, a long-running task can block all other producers and consumers.

### 8.3. Backpressure

A task queue should have a defined capacity or overload policy when the producer rate can exceed the processing rate.

Possible policies:

- Bounded queue with producer blocking.
- Reject new tasks.
- Replace obsolete tasks.
- Drop low-priority tasks.
- Apply task coalescing.
- Separate queues by priority.

An unbounded queue can turn a temporary performance problem into uncontrolled memory consumption.

## 9. Main Thread and GUI Applications

In Lazarus/LCL applications, GUI controls generally belong to the main thread.

Worker threads must not directly manipulate GUI controls unless the relevant API explicitly guarantees thread safety.

Use appropriate main-thread synchronization mechanisms, such as:

- `TThread.Synchronize`.
- `TThread.Queue`.
- An application-level message queue.

Consider the following:

- `Synchronize` may block the worker until the main thread processes the call.
- Calling `WaitFor` on the main thread can deadlock if a worker is waiting for `Synchronize`.
- Queued callbacks may outlive the objects they reference.
- A callback must not access a form or component after its destruction.

For frequent updates, batch notifications or transfer data through a queue rather than synchronizing every small operation.

## 10. Exception Handling

Exceptions must not silently terminate worker execution or leave shared state inconsistent.

A worker should define an explicit exception policy:

- Catch and log task-level exceptions.
- Preserve the worker pool if one task fails.
- Mark failed tasks appropriately.
- Notify the owner when necessary.
- Ensure all acquired resources are released.

Example:

```pascal
procedure TWorker.Execute;
begin
  while not Terminated do
  begin
    try
      ExecuteNextTask;
    except
      on E: Exception do
        LogWorkerException(E);
    end;
  end;
end;
```

The example is intentionally simplified. The actual implementation must distinguish recoverable task errors from errors that invalidate the worker or the entire subsystem.

Do not allow exceptions to cross thread boundaries without an explicit handling mechanism.

## 11. Performance Considerations

Correctness comes first, but synchronization can become a performance bottleneck.

Prefer:

- Short critical sections.
- Minimal shared mutable state.
- Thread-local temporary data.
- Batching of updates.
- Immutable snapshots for read-heavy data.
- Dedicated owner threads for complex shared resources.
- Coarse-grained synchronization when it simplifies correctness without unacceptable contention.

Avoid:

- Excessive locking around independent fields.
- Busy waiting.
- Repeated creation and destruction of threads for short tasks.
- Holding locks during I/O.
- Unbounded task queues.
- High-frequency main-thread synchronization.

Measure contention and throughput under realistic workloads. Do not optimize based solely on theoretical lock costs.

## 12. Diagnostics and Testing

Multithreaded code requires tests that exercise lifecycle transitions, not only normal execution.

Important scenarios:

- Shutdown while workers are idle.
- Shutdown while workers are executing tasks.
- Shutdown while workers are blocked.
- Cancellation during long-running operations.
- Concurrent task submission.
- Concurrent access to shared state.
- Repeated initialization and shutdown.
- Exceptions during task execution.
- Queue overload.
- Destruction of objects with pending callbacks.

Useful diagnostics:

- Thread identifiers in logs.
- Task identifiers.
- State transition logging.
- Worker start/stop events.
- Queue size and processing latency.
- Lock acquisition timing.
- Shutdown duration.

Use stress tests and repeat execution under different timing conditions.

A test that passes once does not prove thread safety.

## 13. Engineering Checklist

### Ownership and lifetime

- [ ] Every shared object has a documented owner.
- [ ] Object lifetime exceeds the lifetime of all possible users.
- [ ] No thread can access an object after destruction begins.
- [ ] Synchronization primitives are destroyed only after all users have finished.

### Synchronization

- [ ] Every mutable shared resource has a synchronization policy.
- [ ] Every lock acquisition has exception-safe release.
- [ ] Lock ordering is consistent.
- [ ] External callbacks are not invoked under internal locks without a clear reason.
- [ ] Atomic operations are used only where their guarantees are sufficient.

### Cancellation and shutdown

- [ ] Termination is cooperative.
- [ ] Blocking workers can be awakened.
- [ ] New tasks are rejected after shutdown begins.
- [ ] Pending task behavior is explicitly defined.
- [ ] All workers are joined before shared resources are destroyed.
- [ ] Concurrent shutdown calls are handled safely.

### Reliability

- [ ] Worker exceptions are handled.
- [ ] Main-thread synchronization cannot create shutdown deadlocks.
- [ ] Queues have an overload policy.
- [ ] Lifecycle transitions are tested.
- [ ] Diagnostic logging is sufficient to investigate failures.

## 14. Source-Based Verification

Threading behavior must be verified against the actual FPC version and target platform.

When investigating implementation details, inspect:

- `Classes` — `TThread` lifecycle and synchronization methods.
- `SyncObjs` — synchronization primitive implementations.
- RTL atomic operation declarations and platform-specific implementations.
- Platform threading backends.
- FPC tests and regression cases.

Pay particular attention to:

- Constructor defaults and suspended-thread behavior.
- `FreeOnTerminate` semantics.
- `WaitFor` behavior.
- `Synchronize` and `Queue` implementation.
- Event reset and wait semantics.
- Atomic operation guarantees.
- Platform-specific synchronization behavior.

Do not assume that Delphi documentation fully describes the behavior of a particular FPC release.

## 15. Final Engineering Standard

A multithreaded component is considered reliable only when:

1. Its ownership model is explicit.
2. Its shared state is consistently synchronized.
3. Its shutdown protocol prevents new access and waits for existing users.
4. Its cancellation behavior is predictable.
5. Its synchronization primitives outlive every possible user.
6. Its failure and overload behavior is defined.
7. Its behavior has been tested under concurrent execution.
8. Version- and platform-dependent assumptions have been verified against the actual implementation.

**The central rule: never destroy a shared resource until the system can prove that no thread can still access it.**
