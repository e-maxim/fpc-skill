# Testing and Verification in Free Pascal

**Version:** 1.0 | **Scope:** FPCUnit, unit/integration/regression/performance tests, test design, verification standards.

## 1. Purpose

Testing validates correctness, prevents regression, validates performance, supports safe refactoring, documents expected behavior. **Testing = integral part of every engineering task, not optional.**

## 2. Principles

### 2.1 Validate observable behavior

Return values, side effects, exception behavior, resource management, specified performance. **Don't test internal implementation details that may change.**

### 2.2 Tests are code

Readable, maintainable, follow project conventions, reviewed, version-controlled.

### 2.3 Coverage ≠ goal

Effective testing > maximum coverage. Prioritize: important business logic, complex algorithms, edge cases, error/failure paths, concurrency, platform-specific behavior.

### 2.4 Tests must be reliable

Consistent, no timing/external state dependency, not flaky, no execution order dependency, reproducible. **Unreliable tests = worse than no tests. Fix or remove.**

## 3. Frameworks

### 3.1 FPCUnit

Built-in framework: test case/suite organization, assertion macros, test run results, fixtures. Available in `testutils` package, standard FPC distribution.

### 3.2 Minimal Framework

```pascal
procedure AssertEqual(Expected, Actual: Integer; const Msg: string);
begin
  if Expected <> Actual then raise Exception.Create(Msg);
end;
```

Acceptable when project doesn't justify full framework.

### 3.3 External Frameworks

When FPCUnit lacks features, CI/CD integration needed, or project already uses specific framework.

## 4. Test Categories

### 4.1 Unit Tests

Individual units/classes/methods in isolation. Fast, no ext deps (mock/stub), deterministic, easy to understand. Cover: normal op, boundary values, invalid input, exceptions, state transitions.

### 4.2 Integration Tests

Multiple components working together. May use real deps, slower, complex setup, closer to real usage. Cover: component interaction, data flow, config/init, error propagation.

### 4.3 Regression Tests

Previously fixed defects don't reappear. Based on specific failure scenarios, reproduce exact original conditions. **Every significant bug fix needs regression test.**

### 4.4 Performance Tests

Verify performance characteristics meet requirements. Measure specific metrics, compare baselines, may have acceptable variance. Optional but recommended for perf-critical code.

## 5. Test Design

### 5.1 Structure

Arrange → Act → Assert.

```pascal
procedure TMyTest.TestPositiveCase;
var
  Obj: TMyClass;
begin
  Obj := TMyClass.Create;
  try
    Obj.Initialize;
    Obj.Process;
    AssertEqual(ExpectedValue, Obj.Result, 'Result should match expected');
  finally
    Obj.Free;
  end;
end;
```

### 5.2 Naming

Descriptive: `TestPositiveCase`, `TestInvalidInputRaisesException`, `TestEmptyCollectionReturnsFalse`, `TestConcurrentAccessIsThreadSafe`. Understand scenario from name alone.

### 5.3 Isolation

Independent tests: no shared state, no execution order dependency, each sets up own state, each cleans up. Shared state = hard-to-diagnose failures.

### 5.4 Test Data

Minimal, representative (normal/boundary/edge), deterministic (fixed data, not random unless testing randomness), isolated (no production data).

### 5.5 Mocking

External deps mocked/stubbed: filesystem → in-memory streams, network → stubs, DB → in-memory/stubs, time → injectable sources. **Test your code's interaction, not external deps through real interfaces.**

## 6. Assertions

Verify specific behavior, descriptive error messages, one thing per assertion when possible.

| Category | Purpose |
|---|---|
| Value equality | Return values and state |
| Null/nil checks | Object and pointer state |
| Exception checking | Expected exceptions |
| Collection checks | Contents and size |
| State checks | State transitions |
| Performance checks | Performance characteristics |

**Avoid trivial assertions:** don't test getters returning set values (unless non-trivial logic), framework behavior, compiler behavior. Test your code, not language/framework.

## 7. Checklist

**Unit tests:** normal op, boundary values, invalid input, exceptions, resource cleanup, independent/isolated, deterministic, descriptive names.

**Integration tests:** component interaction, data flow, error propagation, init/shutdown.

**Regression tests:** every significant bug fix has regression test reproducing original conditions.

**Performance tests:** measure specific metrics, compare baselines, acceptable variance.

## 8. Execution

### 8.1 Build

Separate target: separate project/package, separate output dir, separate compiler options if needed.

### 8.2 Order

Executable in any order. Specific order = shared state = redesign needed.

### 8.3 CI

Run on every build, fail on test failure, report results, track coverage over time.

## 9. Testing in Engineering Tasks

Integrated into every task: bug investigation → regression tests, code review → validate correctness, feature development → validate new functionality, refactoring → verify behavior preservation, performance analysis → verify optimization. **Testing not separate phase — integrated into engineering process.**

## 10. Final Standard

Testing adequate when: (1) important scenarios covered, (2) reliable/deterministic, (3) maintainable/readable, (4) support safe refactoring, (5) regression tests cover fixed defects, (6) performance validated where required.

**Objective: confident, verifiable correctness — not maximum coverage.**
