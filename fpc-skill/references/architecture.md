# Software Architecture and Design

**Version:** 1.0  
**Scope:** Free Pascal, Object Pascal, FPC applications, Lazarus projects, industrial software.

## 1. Purpose

This document defines architectural principles and design practices for developing maintainable, reliable, and extensible software using Free Pascal.

The goal is not to enforce a particular architectural pattern. The goal is to select an architecture that matches the actual requirements, complexity, lifecycle, and constraints of the system.

The engineering agent must be able to:

- Analyze an existing architecture.
- Identify responsibilities and dependencies.
- Design new modules and components.
- Refactor legacy code safely.
- Improve extensibility without unnecessary abstraction.
- Maintain compatibility with existing interfaces and behavior.
- Evaluate architectural trade-offs.

## 2. Core Architectural Principles

### 2.1. Understand the existing architecture first

Before modifying an existing project:

1. Identify application entry points.
2. Locate module and package boundaries.
3. Identify ownership and object lifecycle conventions.
4. Understand initialization and finalization order.
5. Trace important data flows.
6. Identify dependencies between modules.
7. Review existing abstractions and extension mechanisms.
8. Determine compatibility requirements.

Do not introduce a new architectural pattern before understanding the existing design.

### 2.2. Separation of concerns

Each module, class, and component should have a clearly defined responsibility.

Avoid combining unrelated concerns such as:

- Business logic and UI rendering.
- Data persistence and domain calculations.
- Network communication and application state.
- Configuration management and component behavior.
- Resource allocation and high-level orchestration.

A class may coordinate several operations, but it should not become the implementation owner of unrelated subsystems.

### 2.3. Minimal safe changes

When modifying an existing system, prefer the smallest architectural change that solves the actual problem.

Do not:

- Rewrite working subsystems without a clear benefit.
- Introduce additional abstraction layers without a concrete use case.
- Replace established project conventions merely because another pattern is fashionable.
- Change public interfaces unnecessarily.
- Combine unrelated refactoring with functional changes.

Architectural improvements should be incremental and verifiable.

### 2.4. Explicit dependencies

Dependencies should be visible in the design.

Prefer:

- Constructor parameters.
- Explicit initialization methods.
- Interfaces.
- Clearly defined ownership relationships.
- Explicit service references.

Avoid excessive reliance on:

- Global mutable variables.
- Hidden singleton dependencies.
- Implicit initialization order.
- Uncontrolled access to application-wide objects.

Global services may be justified in some systems, but their lifecycle and access rules must be explicit.

## 3. Module and Unit Design

### 3.1. Unit responsibilities

A Pascal unit should represent a coherent part of the system.

A unit should ideally have:

- A clear purpose.
- A limited public interface.
- Minimal external dependencies.
- A manageable implementation.
- No unnecessary circular dependencies.

Do not use a single large unit as a general-purpose container for unrelated types and functionality.

### 3.2. Interface and implementation sections

The `interface` section defines the public contract of a unit.

The `implementation` section should contain everything that does not need to be visible externally.

Prefer:

```pascal
unit DataProcessor;

interface

type
  TDataProcessor = class
  public
    procedure Process;
  end;

implementation

procedure InternalValidation;
begin
  // Private implementation.
end;

procedure TDataProcessor.Process;
begin
  InternalValidation;
end;

end.
```

Keep the public interface small and stable.

Avoid exposing implementation-specific types, fields, helper routines, and dependencies unless they are genuinely part of the public contract.

### 3.3. Dependency direction

Dependencies should follow a deliberate direction.

High-level application logic should not become tightly coupled to low-level implementation details.

For example:

```text
Application
    |
    v
Domain / Business Logic
    |
    v
Abstractions
    ^
    |
Infrastructure Implementations
```

This is a conceptual model, not a requirement to create a separate unit for every layer.

Avoid circular unit dependencies. They often indicate unclear ownership of types or responsibilities.

Resolve them by:

- Moving shared abstractions into a suitable unit.
- Introducing a narrow interface.
- Reconsidering module boundaries.
- Separating implementation details from public contracts.

Do not create a generic `Common` or `Utils` unit as a dumping ground for unrelated types merely to eliminate circular dependencies.

## 4. Class and Component Design

### 4.1. Single responsibility

A class should have one coherent reason to change.

For example, a rendering component may coordinate drawing, but it should not automatically own:

- Persistent storage.
- Network communication.
- User authentication.
- Application-wide configuration.
- Unrelated business rules.

Responsibilities should be separated when they have independent lifecycles, dependencies, or reasons to change.

### 4.2. Encapsulation

Expose behavior rather than internal representation.

Prefer:

```pascal
type
  TDeviceState = class
  private
    FValue: Double;
  public
    procedure SetValue(AValue: Double);
    function GetValue: Double;
  end;
```

over allowing arbitrary external code to modify internal fields.

Encapsulation is particularly important when a class maintains invariants involving multiple fields.

Do not expose mutable internal collections unless callers are explicitly allowed to modify them.

### 4.3. Invariants

A class should maintain its own consistency rules.

Examples:

- A resource cannot be used after destruction begins.
- A collection cannot contain duplicate identifiers.
- A rendering object must have valid dimensions.
- A task cannot simultaneously be queued and completed.
- A component's internal state must remain consistent after failed operations.

Validate state transitions at the class boundary.

Do not rely on every caller to remember undocumented restrictions.

### 4.4. Composition and inheritance

Prefer composition when behavior can be assembled from independent objects.

Use inheritance when there is a genuine substitutable relationship and a stable common contract.

Inheritance is appropriate for:

- Component hierarchies.
- Framework extension points.
- Well-defined polymorphic behavior.
- Shared lifecycle and behavioral contracts.

Avoid deep inheritance hierarchies that make behavior difficult to trace.

A descendant should preserve the behavioral expectations of its base class.

Do not override methods in ways that silently invalidate inherited invariants.

## 5. Interfaces and Abstractions

### 5.1. When to introduce an interface

Interfaces are useful when:

- Multiple implementations must be interchangeable.
- A module must depend on behavior rather than a concrete class.
- A component needs a stable extension point.
- External implementations are expected.
- Testing requires substitutable dependencies.
- A dependency boundary must be isolated.

Do not introduce an interface for every class by default.

An abstraction should solve an actual dependency or extensibility problem.

### 5.2. Interface design

Prefer small interfaces with coherent responsibilities.

Avoid large interfaces that combine unrelated operations.

Example:

```pascal
type
  IDataReader = interface
    function ReadValue(const AName: string): Double;
  end;

  IDataWriter = interface
    procedure WriteValue(const AName: string; AValue: Double);
  end;
```

A class may implement several interfaces if it genuinely supports those contracts.

### 5.3. FPC interface models

Free Pascal supports different interface models, including COM-style and CORBA-style interfaces.

The selected model affects:

- Reference counting.
- Interface querying.
- Object lifetime.
- Compatibility with existing code.
- Interaction with Delphi-compatible interfaces.

Before introducing interfaces into an existing project, verify:

- The active compiler mode.
- Interface model settings.
- `QueryInterface` behavior.
- `_AddRef` and `_Release` semantics where applicable.
- Whether reference counting is enabled or intentionally disabled.
- Ownership expectations.

Do not assume that all FPC interfaces automatically use the same lifetime model.

Avoid mixing ownership models without a clear design.

### 5.4. Interface lifetime and ownership

Reference-counted interfaces can simplify shared ownership, but they do not eliminate all lifetime problems.

Consider:

- Circular references.
- References held by long-lived services.
- Interface references crossing thread boundaries.
- Destruction of objects with external resources.
- Whether the implementation is thread-safe.

A reference count protects object lifetime only according to the guarantees of its implementation. It does not automatically make the object's methods thread-safe.

## 6. Object Ownership and Lifecycle

### 6.1. Ownership must be explicit

For every dynamically allocated object, determine:

- Who creates it?
- Who owns it?
- Who may reference it?
- Who may modify it?
- Who destroys it?
- Can ownership be transferred?

Prefer one clear owner whenever possible.

Non-owning references should have a documented lifetime dependency.

### 6.2. Component ownership

Lazarus/FPC components commonly use the `TComponent.Owner` mechanism.

Understand the difference between:

- `Owner` — controls component lifetime.
- `Parent` — controls visual or logical containment, depending on the component model.

Do not assume that `Parent` implies ownership.

Avoid double-free errors caused by manually freeing objects that are already owned by another component.

When designing component hierarchies, document both ownership and parent-child relationships.

### 6.3. Resource ownership

External resources require explicit cleanup:

- File handles.
- Streams.
- Graphics contexts.
- Bitmap buffers.
- Database connections.
- Synchronization objects.
- OS handles.
- Network sockets.

Use constructors and destructors consistently.

Prefer exception-safe initialization and cleanup.

A destructor should release resources in an order that respects dependencies between them.

### 6.4. Avoid ambiguous ownership transfer

When ownership is transferred, the transfer should be explicit.

For example:

```pascal
procedure TContainer.SetItem(AItem: TItem);
begin
  FreeAndNil(FItem);
  FItem := AItem;
end;
```

This example implies that `TContainer` assumes ownership of `AItem`. The contract must be documented, and callers must not continue treating the object as independently owned.

Do not use ambiguous setter methods where it is unclear whether an object is copied, referenced, or adopted.

## 7. Event-Driven Architecture

### 7.1. Events and callbacks

Events and callbacks help decouple components.

Use them when one component needs to notify another without depending directly on its implementation.

Examples:

- State changes.
- Data availability.
- Task completion.
- Rendering notifications.
- Device status changes.

Define clearly:

- Who registers the callback.
- Who unregisters it.
- Whether multiple subscribers are supported.
- Which thread invokes the callback.
- Whether callbacks can be reentrant.
- Whether the sender may be destroyed during notification.

### 7.2. Event lifetime

A callback can become dangerous when it references an object whose lifetime is shorter than the event source.

Before destroying an event receiver, ensure that it is no longer registered or that the event source has a safe lifetime mechanism.

Do not assume that assigning an event property to `nil` is sufficient if a callback may already be executing on another thread.

### 7.3. Avoid hidden execution context

A component should document whether callbacks execute:

- In the caller's thread.
- In a worker thread.
- In the main GUI thread.
- Through a queued asynchronous mechanism.

Thread context is part of the behavioral contract.

## 8. Error Handling and State Management

### 8.1. Define failure boundaries

Determine which layer is responsible for handling each error.

For example:

- Low-level units detect and report technical failures.
- Domain logic decides how failures affect business operations.
- Application-level code decides how to present errors to users.
- Logging infrastructure records diagnostic details.

Do not silently swallow exceptions at arbitrary architectural boundaries.

### 8.2. Exceptions versus result values

Use exceptions for exceptional failures that interrupt normal operation.

Use result values when failure is an expected part of ordinary control flow.

For example, a lookup operation may return `False` when an item does not exist.

Do not use exceptions as a substitute for ordinary conditional logic in high-frequency code without a compelling reason.

### 8.3. State transitions

For components with complex behavior, model state transitions explicitly.

Example:

```text
Created
   |
   v
Initializing
   |
   v
Ready
   |
   v
Stopping
   |
   v
Stopped
```

Define allowed transitions and behavior for invalid transitions.

Avoid maintaining several independent Boolean flags when they represent one mutually exclusive state.

Use enumerations or a dedicated state-management abstraction where appropriate.

## 9. Extensibility and Plugin Architecture

### 9.1. Stable extension points

An extensible system should expose deliberate extension points rather than arbitrary access to internal implementation.

Examples:

- Interfaces.
- Abstract base classes.
- Component registration.
- Factory methods.
- Provider registries.
- Event subscriptions.
- Plugin descriptors.

Each extension point should have a documented contract.

### 9.2. Factories

Factories are useful when object creation depends on configuration, runtime type selection, or interchangeable implementations.

Example:

```pascal
type
  IDataProvider = interface
    procedure Connect;
  end;

  IDataProviderFactory = interface
    function CreateProvider: IDataProvider;
  end;
```

Do not introduce factories when direct construction is simpler and no variation in creation behavior is expected.

### 9.3. Registries

A registry can map identifiers to implementations.

Define:

- Identifier uniqueness.
- Registration lifecycle.
- Duplicate-registration behavior.
- Unregistration rules.
- Thread safety.
- Ownership of registered instances.
- Behavior when an implementation is unavailable.

Do not allow a registry to become an uncontrolled global object repository.

### 9.4. Versioned contracts

For public extension interfaces, consider compatibility across versions.

Prefer additive changes where possible.

Changing the meaning of an existing method can be more dangerous than changing its signature because existing implementations may still compile while behaving incorrectly.

For external plugins, define an explicit compatibility policy.

## 10. Lazarus and LCL Architecture

### 10.1. Separate visual and nonvisual logic

A form should not become the owner of all application logic.

Keep domain operations and infrastructure services outside visual forms where practical.

Forms should primarily:

- Present state.
- Accept user input.
- Coordinate UI-specific interactions.
- Display errors and results.
- Manage visual component lifetimes.

Avoid placing substantial business logic inside event handlers.

### 10.2. Component design

Custom components should define:

- Published properties.
- Runtime behavior.
- Design-time behavior.
- Ownership expectations.
- Resource lifecycle.
- Notification behavior.
- Serialization requirements where applicable.

Keep design-time registration code separate from runtime implementation when the package architecture allows it.

Do not introduce dependencies on IDE-specific units into runtime units unless absolutely necessary.

### 10.3. Streaming and serialization

Lazarus component streaming introduces additional architectural requirements.

When designing persistent component properties, consider:

- Published property types.
- Default values.
- Property editor behavior.
- `DefineProperties`.
- `ReadComponent` and `WriteComponent` workflows.
- Compatibility with previously saved forms and resources.

Changing a published property can affect existing project resources even when runtime code still compiles.

Treat serialized component data as a compatibility contract.

### 10.4. UI thread ownership

LCL controls generally belong to the main thread.

Keep UI-specific state and operations on the main thread.

Use explicit mechanisms for transferring data from background workers.

Do not make business logic dependent on visual controls merely to simplify communication.

## 11. Configuration and Dependency Management

### 11.1. Configuration boundaries

Separate configuration data from runtime behavior.

Configuration should have:

- A defined source.
- Validation rules.
- Defaults.
- Versioning where necessary.
- Explicit application timing.
- A policy for invalid or missing values.

Avoid reading configuration files from arbitrary low-level methods.

Prefer loading and validating configuration at a clear architectural boundary.

### 11.2. Dependency injection

Dependency injection can be useful for complex applications with interchangeable infrastructure or multiple execution environments.

Possible approaches:

- Constructor injection.
- Property injection.
- Explicit initialization.
- Application-level composition root.

Avoid building a general-purpose dependency injection framework when a small set of explicit constructors or factories is sufficient.

The application composition root should make major dependencies visible.

### 11.3. Avoid unnecessary global state

Global state makes dependencies implicit and complicates testing, initialization, and concurrent execution.

Use it only when the state is genuinely process-wide and its lifecycle is well understood.

When global state is unavoidable:

- Encapsulate it.
- Define initialization and shutdown.
- Define thread-safety requirements.
- Avoid exposing mutable internal data.
- Make dependencies discoverable.

## 12. Refactoring Legacy Architecture

### 12.1. Refactor incrementally

Legacy systems often contain historical dependencies and implicit contracts.

Before refactoring:

1. Identify externally observable behavior.
2. Identify dependent modules.
3. Locate serialized data and configuration formats.
4. Determine ownership conventions.
5. Establish regression tests.
6. Define a limited target.

Prefer incremental changes that preserve behavior.

### 12.2. Characterization tests

When behavior is poorly documented, create tests that describe the existing behavior before changing it.

These tests may preserve behavior that is not ideal, but they help distinguish intentional changes from accidental regressions.

### 12.3. Refactoring order

A practical sequence:

1. Improve naming and local clarity.
2. Extract cohesive internal methods.
3. Reduce public interfaces.
4. Clarify object ownership.
5. Separate independent responsibilities.
6. Remove circular dependencies.
7. Introduce abstractions where they provide measurable value.
8. Optimize only after correctness is established.

Do not combine a large architectural redesign with unrelated functional changes.

### 12.4. Preserve compatibility

Review compatibility at several levels:

- Source compatibility.
- Binary compatibility where relevant.
- Serialized resource compatibility.
- Configuration compatibility.
- Plugin compatibility.
- Runtime behavioral compatibility.

A change that compiles successfully may still break existing project files or external integrations.

## 13. Architecture Decision Records

For significant architectural decisions, record:

- Context.
- Problem.
- Considered alternatives.
- Selected solution.
- Reasons for selection.
- Consequences and limitations.

A lightweight decision record is preferable to relying on undocumented assumptions.

Example:

```text
Decision: Use a dedicated render worker pool.

Context:
Rendering requests may originate from multiple components.

Alternatives:
- Render synchronously in the caller.
- Create a thread per request.
- Use a shared worker pool.

Selected:
Shared worker pool.

Reasons:
- Controlled thread count.
- Centralized scheduling.
- Explicit shutdown protocol.

Consequences:
- Requires task ownership rules.
- Requires cancellation and queue management.
- Requires safe delivery of completed results.
```

Do not create formal documentation for every trivial implementation choice. Record decisions that affect module boundaries, lifecycle, compatibility, or future development.

## 14. Architecture Review Checklist

### Structure

- [ ] Every module has a clear responsibility.
- [ ] Dependencies have an intentional direction.
- [ ] Circular dependencies are avoided.
- [ ] Public interfaces are limited and stable.
- [ ] Shared abstractions have clear ownership.

### Object design

- [ ] Classes maintain their own invariants.
- [ ] Composition and inheritance are used appropriately.
- [ ] Ownership and lifetime are explicit.
- [ ] Resource cleanup is exception-safe.
- [ ] Interface lifetime semantics are understood.

### Extensibility

- [ ] Extension points are deliberate.
- [ ] Contracts are documented.
- [ ] Factories and registries are justified by actual requirements.
- [ ] Compatibility implications are considered.

### Lazarus and LCL

- [ ] Runtime and design-time dependencies are separated.
- [ ] Forms do not own unrelated business logic.
- [ ] Component streaming compatibility is considered.
- [ ] UI operations respect main-thread requirements.

### Maintainability

- [ ] Changes are incremental where possible.
- [ ] Existing behavior is understood.
- [ ] Significant architectural decisions are documented.
- [ ] Tests cover important contracts and state transitions.

## 15. Final Engineering Standard

An architecture is considered suitable when:

1. Responsibilities and dependencies are understandable.
2. Object ownership and lifecycle are predictable.
3. Public contracts are stable and explicit.
4. Components can evolve without unnecessary coupling.
5. Failure and shutdown behavior are defined.
6. Platform and framework dependencies are isolated where practical.
7. The architecture supports the actual scale and complexity of the project.
8. Its abstractions provide real value rather than merely increasing the number of layers.

**The central rule: architecture should reduce the cost and risk of future changes, not become an additional source of complexity.**
