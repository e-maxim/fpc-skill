## 3. Development Workflow

### Step 1. Understand the requirement

Clarify: what feature must do, explicit requirements, implicit constraints, expected usage scenario, performance requirements, platforms/compiler versions, existing similar features as reference. **Ask only when requirement ambiguous or incomplete.**

### Step 2. Analyze existing code

Before designing: inspect existing code in affected area, identify existing interfaces/extension points, identify existing patterns for similar functionality, identify existing tests, identify relevant RTL/FCL units, identify version-specific constraints.

### Step 3. Design the solution

Consider: correctness (works in all expected scenarios), complexity (simplest solution), compatibility (target compiler/platforms), ownership (clear owner for every object), thread safety (synchronization rules if multi-threaded), performance (meets requirements without premature optimization), maintainability (understandable/modifiable by others), testability (verifiable through tests/controlled scenarios).

Present design to user when feature is complex or multiple approaches possible.

### Step 4. Design the interface

Define public interface before implementation: public methods/properties, parameter types/return types, exception behavior, ownership semantics, thread safety guarantees, error reporting mechanism. Interface is most stable part of module — design carefully.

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

Follow: existing project conventions, established naming patterns, existing code structure/formatting, correct ownership/lifetime management, proper error handling, exception safety, consistent naming/formatting.

Implement order: (1) interface declarations → (2) internal helper methods → (3) public method implementations → (4) error handling/validation → (5) resource management. **Don't implement error handling/logging/validation before core logic is correct.**

### Step 6. Implement supporting code

After core implementation: (1) init/final code → (2) cleanup/shutdown logic → (3) error handling/validation → (4) logging if required → (5) configuration support if required.

### Step 7. Verify the implementation

Verify: project compiles, existing tests run, feature tested in expected usage scenario, error/failure paths tested, boundary conditions tested, concurrent access tested (if applicable), all relevant platforms tested (if applicable). **Don't claim verified unless actually tested.**

### Step 8. Document the change

Document: what added/modified, why this approach, important implementation details, known limitations, what verified, what remains unverified.

## 4. Interface Design Guidelines

### 4.1. Stability

Public interfaces: stable (avoid frequent changes), explicit (document preconditions/postconditions), cohesive (single coherent responsibility), minimal (expose only what callers need).

### 4.2. Error handling

Define: which exceptions may be raised, under what conditions, whether object valid state after exception, whether caller must perform cleanup after exception.

### 4.3. Ownership

Define: whether interface transfers ownership, whether caller owns returned object, whether interface returns non-owning reference, whether implementing object outlives interface.

### 4.4. Thread safety

Define: whether interface is thread-safe, which methods callable from any thread, which methods require caller thread, whether concurrent calls supported.

## 5. Error Handling

### 5.1. Validation

Validate at public interface boundary: check parameter validity, check state preconditions, check resource availability. Validate early, fail fast, report clearly.

### 5.2. Exception safety

Ensure: every acquired resource released, every constructed object destroyed, every opened file/stream closed, every acquired lock released. Use `try..finally` for deterministic cleanup.

### 5.3. Error reporting

Report clearly: include operation that failed, include relevant context, use consistent error messages, distinguish recoverable vs non-recoverable errors.

## 6. Performance Considerations

### 6.1. Design for expected usage

Optimize for expected scenario: data volume, call frequency, concurrency level. **Don't optimize for scenarios that won't occur.**

### 6.2. Avoid premature optimization

Don't optimize before: feature works correctly, expected usage scenario understood, actual bottleneck identified.

### 6.3. Performance-relevant design decisions

Consider during design: data structure choice, allocation frequency, copy vs reference semantics, synchronization strategy, I/O strategy. These are much more expensive to change after implementation.

## 7. Testing

### 7.1. Unit tests

Test: normal operation, boundary values, invalid input, exceptional conditions, resource cleanup, concurrent access (if applicable).

### 7.2. Integration tests

Test in context of existing system: interaction with existing modules/data/configuration.

### 7.3. Regression tests

If feature modifies existing behavior: add tests for existing behavior, verify existing behavior preserved, add tests for new behavior.

## 8. Version Compatibility

### 8.1. Compiler version

Before implementing: identify minimum supported FPC version, verify all language features available in that version, use conditional compilation for version-specific features.

### 8.2. Platform compatibility

Consider: platform-specific RTL/FCL behavior, platform-specific API differences, platform-specific encoding/character handling, platform-specific filesystem semantics.

### 8.3. Backward compatibility

When modifying existing functionality: preserve existing public interfaces, preserve existing behavior, preserve serialized data compatibility, document any incompatible changes.

## 9. Completion Checklist

- [ ] Feature solves actual requirement
- [ ] Implementation technically correct
- [ ] Ownership and lifetime explicit
- [ ] Error handling covers all failure paths
- [ ] Resource cleanup guaranteed
- [ ] Compatible with target compiler and platforms
- [ ] Consistent with existing architecture
- [ ] Verified through testing
- [ ] Change documented
- [ ] Known limitations documented

## 10. Final Engineering Standard

Feature complete when: (1) solves actual requirement, (2) technically correct and verified, (3) consistent with existing architecture, (4) handles relevant failure conditions, (5) compatible with specified compiler/platforms, (6) verification status accurately reported.

Objective: deliver reliable, maintainable, efficient functionality suitable for industrial use — **not to write new code.**
