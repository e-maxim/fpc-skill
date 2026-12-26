# Testing and Verification in Free Pascal

**Version:** 1.0
**Scope:** FPCUnit, unit tests, integration tests, regression tests, performance tests, test design, verification standards.

## 1. Purpose

This document defines testing and verification practices for Free Pascal applications.

Testing is not an optional activity. It is a fundamental engineering practice that:

- Validates correctness.
- Prevents regression.
- Validates performance characteristics.
- Supports safe refactoring.
- Documents expected behavior.

The agent must consider testing as an integral part of every engineering task.

## 2. Testing Principles

### 2.1. Tests validate observable behavior

Tests should validate what the system does, not how it does it.

Observable behavior includes:

- Return values.
- Side effects on external state.
- Exception behavior.
- Resource management.
- Performance characteristics (when specified).

Do not test internal implementation details that may change without affecting external behavior.

### 2.2. Tests are code

Tests are part of the codebase. They must:

- Be readable and understandable.
- Be maintainable.
- Follow the same naming and formatting conventions as production code.
- Be reviewed like any other code.
- Be version-controlled.

### 2.3. Test coverage is not the goal

The goal is effective testing, not maximum coverage.

A small set of well-designed tests that cover important scenarios is more valuable than a large set of redundant or trivial tests.

Prioritize:

- Important business logic.
- Complex algorithms.
- Edge cases and boundary conditions.
- Error and failure paths.
- Concurrency scenarios.
- Platform-specific behavior.

### 2.4. Tests must be reliable

Unreliable tests are worse than no tests.

Tests must:

- Produce consistent results.
- Not depend on timing or external state.
- Not be flaky.
- Not depend on execution order.
- Be reproducible.

If a test is unreliable, fix it or remove it. Do not ignore failures.

## 3. Testing Frameworks

### 3.1. FPCUnit

FPCUnit is the built-in unit testing framework for Free Pascal.

It provides:

- Test case and test suite organization.
- Assertion macros.
- Test run results.
- Fixtures (setup and teardown).

FPCUnit is available in the `testutils` package and is included in standard FPC distributions.

### 3.2. Minimal test framework

For simple projects, a minimal test framework may be sufficient:

```pascal
procedure AssertEqual(Expected, Actual: Integer; const Msg: string);
begin
  if Expected <> Actual then
    raise Exception.Create(Msg);
end;
```

A minimal framework is acceptable when the project requirements do not justify a full testing framework.

### 3.3. External testing frameworks

External testing frameworks may be used when:

- FPCUnit does not support required features.
- Integration with external CI/CD is required.
- The project already uses a specific framework.

## 4. Test Categories

### 4.1. Unit tests

Unit tests verify the behavior of individual units, classes, or methods in isolation.

Characteristics:

- Fast execution.
- No external dependencies (mock or stub them).
- Deterministic results.
- Easy to understand.

Unit tests should cover:

- Normal operation.
- Boundary values.
- Invalid input.
- Exception conditions.
- State transitions.

### 4.2. Integration tests

Integration tests verify that multiple components work together correctly.

Characteristics:

- May use real dependencies.
- Slower than unit tests.
- More complex setup.
- Closer to real usage.

Integration tests should cover:

- Component interaction.
- Data flow between modules.
- Configuration and initialization.
- Error propagation.

### 4.3. Regression tests

Regression tests verify that previously fixed defects do not reappear.

Characteristics:

- Based on specific failure scenarios.
- Reproduce the exact conditions of the original defect.
- Should fail if the defect reappears.

Every significant bug fix should have a corresponding regression test.

### 4.4. Performance tests

Performance tests verify that performance characteristics meet requirements.

Characteristics:

- Measure specific metrics (time, memory, throughput).
- Compare against baselines.
- May have acceptable variance.

Performance tests are optional but recommended for performance-critical code.

## 5. Test Design

### 5.1. Test structure

Each test should follow a clear structure:

1. **Arrange** — set up the test state and dependencies.
2. **Act** — execute the code under test.
3. **Assert** — verify the expected behavior.

Example:

```pascal
procedure TMyTest.TestPositiveCase;
var
  Obj: TMyClass;
begin
  // Arrange.
  Obj := TMyClass.Create;
  try
    Obj.Initialize;

    // Act.
    Obj.Process;

    // Assert.
    AssertEqual(ExpectedValue, Obj.Result, 'Result should match expected');
  finally
    Obj.Free;
  end;
end;
```

### 5.2. Test naming

Test names should describe the scenario being tested:

- `TestPositiveCase`
- `TestInvalidInputRaisesException`
- `TestEmptyCollectionReturnsFalse`
- `TestConcurrentAccessIsThreadSafe`

Test names should be descriptive enough to understand the scenario from the name alone.

### 5.3. Test isolation

Each test must be independent:

- Do not share state between tests.
- Do not depend on test execution order.
- Each test must set up its own state.
- Each test must clean up after itself.

Shared state between tests makes failures difficult to diagnose.

### 5.4. Test data

Test data should be:

- Minimal — use the smallest data that exercises the scenario.
- Representative — cover normal, boundary, and edge cases.
- Deterministic — use fixed data, not random data (unless testing randomness).
- Isolated — do not use production data in tests.

### 5.5. Mocking and stubbing

External dependencies should be mocked or stubbed:

- File system — use in-memory streams.
- Network — use stubs.
- Database — use in-memory databases or stubs.
- Time — use injectable time sources.

Do not test external dependencies through their real interfaces. Test your code's interaction with them.

## 6. Assertion Practices

### 6.1. Meaningful assertions

Assertions should:

- Verify specific expected behavior.
- Include descriptive error messages.
- Test one thing per assertion when possible.

### 6.2. Assertion categories

| Category | Purpose |
|---|---|
| Value equality | Verify return values and state |
| Null / nil checks | Verify object and pointer state |
| Exception checking | Verify expected exceptions |
| Collection checks | Verify collection contents and size |
| State checks | Verify object state transitions |
| Performance checks | Verify performance characteristics |

### 6.3. Avoid trivial assertions

Do not write tests that assert obvious implementation details:

- Do not test that a getter returns the value that was set (unless the getter has non-trivial logic).
- Do not test framework behavior.
- Do not test compiler behavior.

Test your code's behavior, not the language or framework.

## 7. Testing Checklist

### Unit tests

- [ ] Tests cover normal operation.
- [ ] Tests cover boundary values.
- [ ] Tests cover invalid input.
- [ ] Tests cover exception conditions.
- [ ] Tests cover resource cleanup.
- [ ] Tests are independent and isolated.
- [ ] Tests are deterministic.
- [ ] Tests have descriptive names.

### Integration tests

- [ ] Tests cover component interaction.
- [ ] Tests cover data flow.
- [ ] Tests cover error propagation.
- [ ] Tests cover initialization and shutdown.

### Regression tests

- [ ] Every significant bug fix has a regression test.
- [ ] Regression tests reproduce the original failure conditions.

### Performance tests

- [ ] Performance tests measure specific metrics.
- [ ] Performance tests compare against baselines.
- [ ] Performance test variance is acceptable.

## 8. Test Execution

### 8.1. Build configuration

Tests should be buildable as a separate target:

- Separate project or package for tests.
- Separate output directory.
- Separate compiler options if needed.

### 8.2. Test execution order

Tests should be executable in any order.

Do not rely on a specific execution order.

If tests must be executed in a specific order, they share state and should be redesigned.

### 8.3. Continuous integration

Tests should be integrated into the build and deployment process:

- Run on every build.
- Fail the build on test failure.
- Report test results.
- Track test coverage over time.

## 9. Testing and Verification in Engineering Tasks

Testing is part of every engineering task defined in this skill:

- **Bug investigation** — regression tests prevent recurrence.
- **Code review** — tests validate correctness.
- **Feature development** — tests validate the new functionality.
- **Refactoring** — tests verify behavior preservation.
- **Performance analysis** — performance tests verify optimization.

Testing is not a separate phase. It is integrated into every step of the engineering process.

## 10. Final Engineering Standard

Testing is considered adequate when:

1. Important scenarios are covered.
2. Tests are reliable and deterministic.
3. Tests are maintainable and readable.
4. Tests support safe refactoring.
5. Regression tests cover previously fixed defects.
6. Performance characteristics are validated where required.

The objective is not maximum coverage.

The objective is confident, verifiable correctness.
