# Feature Development Workflow

## 1. Purpose

This document defines the procedure for designing and implementing new functionality in Free Pascal projects.

Feature development is not a code generation task. It is a structured engineering process that:

- Understands the requirement and its constraints.
- Designs a solution consistent with the existing architecture.
- Implements the feature with correct ownership, error handling, and lifecycle management.
- Verifies the implementation.
- Documents the change.

The agent must produce production-quality code suitable for industrial use, not a proof-of-concept.

## 2. Principles

### 2.1. Understand before designing

Before designing a solution:

1. Understand the requirement fully.
2. Identify the affected modules and dependencies.
3. Understand the existing architecture in the affected area.
4. Identify compatibility constraints.
5. Identify the target compiler version and platforms.
6. Identify existing patterns and conventions.

Do not design a solution before understanding the constraints.

### 2.2. Minimal viable feature

A feature should be:

- Complete enough to solve the actual requirement.
- Minimal in terms of added complexity.
- Consistent with the existing architecture.
- Verifiable through tests or manual verification.

Do not add functionality that was not requested.

Do not introduce abstractions that may be useful "someday."

### 2.3. Architectural consistency

New functionality must:

- Follow existing architectural conventions.
- Respect existing ownership models.
- Use established patterns for similar functionality.
- Integrate cleanly with existing interfaces.

Do not introduce a new architectural pattern because it is theoretically preferable.

### 2.4. Correctness by design

Correctness is not added after implementation. It is designed in from the beginning:

- Correct ownership from construction.
- Correct error handling from the first line.
- Correct synchronization from the start.
- Correct resource management from initialization.

Do not assume that correctness can be added in a later pass.

## 3. Development Workflow

### Step 1. Understand the requirement

Clarify:

- What must the feature do?
- What are the explicit requirements?
- What are the implicit constraints?
- What is the expected usage scenario?
- What are the performance requirements?
- What platforms and compiler versions are involved?
- Are there existing similar features that should serve as a reference?

Ask only when the requirement is ambiguous or incomplete.

### Step 2. Analyze existing code

Before designing:

1. Inspect the existing code in the affected area.
2. Identify existing interfaces and extension points.
3. Identify existing patterns for similar functionality.
4. Identify existing tests.
5. Identify relevant RTL/FCL units.
6. Identify version-specific constraints.

Understand the existing code before proposing a change.

### Step 3. Design the solution

Design the feature considering:

- **Correctness** — the feature must work correctly in all expected scenarios.
- **Complexity** — prefer the simplest solution that solves the problem.
- **Compatibility** — the feature must work with the target compiler version and platforms.
- **Ownership** — every object must have a clear owner.
- **Thread safety** — if the feature may be used from multiple threads, define synchronization rules.
- **Performance** — the feature must meet performance requirements without premature optimization.
- **Maintainability** — the feature must be understandable and modifiable by other developers.
- **Testability** — the feature must be verifiable through tests or controlled scenarios.

Present the design to the user when the feature is complex or when multiple approaches are possible.

### Step 4. Design the interface

Define the public interface before implementing the feature:

- Public methods and properties.
- Parameter types and return types.
- Exception behavior.
- Ownership semantics.
- Thread safety guarantees.
- Error reporting mechanism.

The interface is the most stable part of a module. Design it carefully.

Example:

```pascal
type
  IDataProvider = interface
    ['{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}']
    function Connect: Boolean;
    procedure Disconnect;
    function ReadData: TData;
  end;
```

### Step 5. Implement the feature

Implement the feature following:

- Existing project conventions.
- Established naming patterns.
- Existing code structure and formatting.
- Correct ownership and lifetime management.
- Proper error handling.
- Exception safety.
- Consistent naming and formatting.

Implement in this order:

1. Interface declarations.
2. Internal helper methods (if needed).
3. Public method implementations.
4. Error handling and validation.
5. Resource management.

Do not implement error handling, logging, or validation before the core logic is correct.

### Step 6. Implement supporting code

After the core implementation:

1. Add initialization and finalization code.
2. Add cleanup and shutdown logic.
3. Add error handling and validation.
4. Add logging if required by the project.
5. Add configuration support if required.

### Step 7. Verify the implementation

Verify the feature:

1. Compile the project.
2. Run existing tests.
3. Test the feature in the expected usage scenario.
4. Test error and failure paths.
5. Test boundary conditions.
6. Test concurrent access if applicable.
7. Test on all relevant platforms if applicable.

Do not claim that a feature has been verified unless it has actually been tested.

### Step 8. Document the change

Document:

- What was added or modified.
- Why this approach was selected.
- Important implementation details.
- Known limitations.
- What was verified.
- What remains unverified.

## 4. Interface Design Guidelines

### 4.1. Interface stability

Public interfaces should be:

- Stable — avoid frequent changes.
- Explicit — document preconditions and postconditions.
- Cohesive — each interface should have a single coherent responsibility.
- Minimal — expose only what callers need.

### 4.2. Error handling in interfaces

Define clearly:

- Which exceptions may be raised.
- Under what conditions they are raised.
- Whether the object is in a valid state after an exception.
- Whether the caller must perform cleanup after an exception.

### 4.3. Ownership in interfaces

Define clearly:

- Whether the interface transfers ownership.
- Whether the caller owns the returned object.
- Whether the interface returns a non-owning reference.
- Whether the implementing object outlives the interface.

### 4.4. Thread safety in interfaces

Define clearly:

- Whether the interface is thread-safe.
- Which methods may be called from any thread.
- Which methods require the caller thread.
- Whether concurrent calls are supported.

## 5. Error Handling

### 5.1. Validation

Validate input at the public interface boundary:

- Check parameter validity.
- Check state preconditions.
- Check resource availability.

Validate early, fail fast, report clearly.

### 5.2. Exception safety

Ensure that:

- Every acquired resource is released.
- Every constructed object is destroyed.
- Every opened file or stream is closed.
- Every acquired lock is released.

Use `try..finally` for deterministic cleanup.

### 5.3. Error reporting

Report errors clearly:

- Include the operation that failed.
- Include the relevant context.
- Use consistent error messages.
- Distinguish recoverable and non-recoverable errors.

## 6. Performance Considerations

### 6.1. Design for expected usage

Optimize for the expected usage scenario:

- Expected data volume.
- Expected call frequency.
- Expected concurrency level.

Do not optimize for scenarios that will not occur.

### 6.2. Avoid premature optimization

Do not optimize before:

- The feature works correctly.
- The expected usage scenario is understood.
- The actual bottleneck is identified.

### 6.3. Performance-relevant design decisions

Consider performance during design:

- Choice of data structures.
- Allocation frequency.
- Copy vs. reference semantics.
- Synchronization strategy.
- I/O strategy.

These decisions are much more expensive to change after implementation.

## 7. Testing

### 7.1. Unit tests

Write tests for:

- Normal operation.
- Boundary values.
- Invalid input.
- Exceptional conditions.
- Resource cleanup.
- Concurrent access (if applicable).

### 7.2. Integration tests

Test the feature in the context of the existing system:

- Interaction with existing modules.
- Interaction with existing data.
- Interaction with existing configuration.

### 7.3. Regression tests

If the feature modifies existing behavior:

- Add tests for the existing behavior.
- Verify that the existing behavior is preserved.
- Add tests for the new behavior.

## 8. Version Compatibility

### 8.1. Compiler version

Before implementing:

1. Identify the minimum supported FPC version.
2. Verify that all language features used are available in that version.
3. Use conditional compilation for version-specific features.

### 8.2. Platform compatibility

Consider:

- Platform-specific RTL/FCL behavior.
- Platform-specific API differences.
- Platform-specific encoding and character handling.
- Platform-specific file system semantics.

### 8.3. Backward compatibility

When modifying existing functionality:

1. Preserve existing public interfaces.
2. Preserve existing behavior.
3. Preserve serialized data compatibility.
4. Document any incompatible changes.

## 9. Feature Completion Checklist

- [ ] The feature solves the actual requirement.
- [ ] The implementation is technically correct.
- [ ] Ownership and lifetime are explicit.
- [ ] Error handling covers all failure paths.
- [ ] Resource cleanup is guaranteed.
- [ ] The feature is compatible with the target compiler and platforms.
- [ ] The feature is consistent with existing architecture.
- [ ] The feature has been verified through testing.
- [ ] The change has been documented.
- [ ] Known limitations are documented.

## 10. Final Engineering Standard

A feature is considered complete when:

1. It solves the actual requirement.
2. It is technically correct and verified.
3. It is consistent with the existing architecture.
4. It handles relevant failure conditions.
5. It is compatible with the specified compiler and platforms.
6. Its verification status is accurately reported.

The objective is not to write new code.

The objective is to deliver reliable, maintainable, and efficient functionality suitable for industrial use.
