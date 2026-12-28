# Software Architecture and Design

**Version:** 1.0 | **Scope:** Free Pascal, Object Pascal, FPC/Lazarus applications, industrial software.

## 1. Purpose

Architectural principles for maintainable, reliable, extensible Free Pascal software. Goal: select architecture matching requirements, complexity, lifecycle, constraints — not enforce a pattern.

Capabilities: analyze existing architecture, identify responsibilities/dependencies, design modules, refactor legacy, improve extensibility, maintain compatibility, evaluate trade-offs.

## 2. Core Principles

### 2.1 Understand existing architecture first

Before modifying: identify entry points, module/package boundaries, ownership/lifecycle conventions, init/final order, data flows, dependencies, existing abstractions, compatibility requirements. **Don't introduce new patterns before understanding existing design.**

### 2.2 Separation of concerns

Each module/class/component has clearly defined responsibility. **Avoid combining:** business logic + UI, persistence + domain calculations, networking + app state, config + component behavior.

### 2.3 Minimal safe changes

Smallest architectural change that solves the problem. **Don't:** rewrite working subsystems, add abstraction layers without use case, replace conventions for fashion, change public APIs unnecessarily, mix refactoring with functional changes.

### 2.4 Explicit dependencies

Visible in design: constructor parameters, explicit init methods, interfaces, ownership relationships, service references. **Avoid:** global mutable variables, hidden singletons, implicit init order, uncontrolled app-wide object access. Global services OK if lifecycle/access explicit.

## 3. Unit Design

### 3.1 Responsibilities

Unit should have: clear purpose, limited public interface, minimal external deps, manageable implementation, no circular deps. **Don't** use large unit as general-purpose container.

### 3.2 Interface vs Implementation

`interface` = public contract. `implementation` = everything else. Keep public interface small and stable. Don't expose implementation types/fields/helpers unless genuinely public.

### 3.3 Dependency Direction

High-level logic shouldn't couple to low-level details.

```
Application → Domain/Business Logic → Abstractions ← Infrastructure
```

Resolve circular deps by: moving shared abstractions, narrow interfaces, reconsidering boundaries, separating implementation from contracts. **Don't create generic `Common`/`Utils` unit to eliminate circular deps.**

## 4. Class Design

### 4.1 Single Responsibility

One coherent reason to change. A rendering component coordinates drawing, **doesn't own:** persistent storage, networking, auth, global config, unrelated business rules. Separate when independent lifecycles/dependencies/change reasons.

### 4.2 Encapsulation

Expose behavior, not internal representation. Maintain invariants through public methods. Don't expose mutable internal collections unless callers explicitly allowed to modify.

### 4.3 Invariants

Class maintains its own consistency: resource unusable after destruction, no duplicate IDs, valid dimensions, task not both queued and completed, internal state consistent after failed ops. **Validate at class boundary, not on every caller.**

### 4.4 Composition vs Inheritance

**Prefer composition** for assembled behavior. **Use inheritance** for genuine substitutable relationship with stable common contract: component hierarchies, framework extension points, polymorphic behavior, shared lifecycle/behavior.

Avoid deep hierarchies. Descendant preserves base class behavioral expectations. **Don't override to silently invalidate inherited invariants.**

## 5. Interfaces

### 5.1 When to Use

Interfaces when: multiple interchangeable implementations, module depends on behavior not class, stable extension point, external implementations expected, testable dependencies, dependency boundary isolation. **Don't introduce interface for every class.**

### 5.2 Design

Small interfaces, coherent responsibilities.

```pascal
type
  IDataReader = interface
    function ReadValue(const AName: string): Double;
  end;
  IDataWriter = interface
    procedure WriteValue(const AName: string; AValue: Double);
  end;
```

### 5.3 FPC Interface Models

Different models: COM-style, CORBA-style. Affects: ref counting, querying, lifetime, Delphi compatibility. Verify: active mode, interface model settings, QueryInterface, _AddRef/_Release, ref counting enabled/disabled, ownership expectations. **Don't mix ownership models.**

### 5.4 Lifetime

Reference counting simplifies shared ownership but doesn't eliminate all lifetime problems: circular refs, long-lived service refs, cross-thread refs, external resource destruction, thread safety. **Ref count ≠ thread safety.**

## 6. Object Ownership

### 6.1 Explicit Ownership

For every dynamic object: who creates, owns, references, modifies, destroys, transfers? **Prefer one clear owner.** Non-owning refs need documented lifetime dependency.

### 6.2 Component Ownership

`Owner` = lifetime control. `Parent` = visual/logical containment. **Don't assume Parent implies ownership.** Avoid double-free from manual free of Owner-managed objects.

### 6.3 Resource Ownership

External resources need explicit cleanup: file handles, streams, graphics contexts, bitmaps, DB connections, sync objects, OS handles, sockets. Consistent constructors/destructors. Exception-safe init/cleanup. Destructors release in dependency order.

### 6.4 Ownership Transfer

Explicit: `FreeAndNil(FItem); FItem := AItem;` implies container assumes ownership. Contract must be documented. **Don't use ambiguous setters.**

## 7. Event-Driven Architecture

### 7.1 Events/Callbacks

Decouple components. Define: who registers/unregisters, multiple subscribers?, invoking thread, reentrancy, sender lifetime during notification.

### 7.2 Event Lifetime

Dangerous when callback references shorter-lived object. **Unregister before destroying receiver.** `nil` assignment insufficient if callback executing on another thread.

### 7.3 Execution Context

Document: caller's thread, worker thread, main GUI thread, queued async. **Thread context = behavioral contract.**

## 8. Error Handling and State

### 8.1 Failure Boundaries

Low-level: detect/report technical failures. Domain: decide business impact. App-level: present to users. Logging: record diagnostics. **Don't swallow exceptions at arbitrary boundaries.**

### 8.2 Exceptions vs Results

Exceptions for exceptional failures. Results for expected failure in normal flow (e.g., lookup returns False). **Don't use exceptions as conditional logic** in high-frequency code without compelling reason.

### 8.3 State Transitions

Model explicitly: Created → Initializing → Ready → Stopping → Stopped. Define allowed/invalid transitions. **Don't use multiple Boolean flags for one mutually exclusive state.** Use enums or state abstraction.

## 9. Extensibility

### 9.1 Extension Points

Deliberate: interfaces, abstract base classes, component registration, factories, provider registries, event subscriptions, plugin descriptors. Each with documented contract.

### 9.2 Factories

When creation depends on config, runtime type, or interchangeable implementations. **Don't introduce when direct construction simpler.**

### 9.3 Registries

Map identifiers to implementations. Define: uniqueness, lifecycle, duplicate behavior, unregistration, thread safety, ownership, unavailable behavior. **Don't let registry become uncontrolled global object repository.**

### 9.4 Versioned Contracts

Prefer additive changes. Changing method meaning more dangerous than signature (existing impl compiles but behaves wrong). External plugins: explicit compatibility policy.

## 10. Lazarus/LCL Architecture

### 10.1 Separate Visual/Nonvisual

Form shouldn't own all logic. Keep domain/infrastructure outside forms. Forms: present state, accept input, coordinate UI, display errors, manage visual component lifetimes. **Don't put business logic in event handlers.**

### 10.2 Component Design

Custom components define: published properties, runtime behavior, design-time behavior, ownership, resource lifecycle, notifications, serialization. Separate design-time registration from runtime when package architecture allows. **Don't depend on IDE-specific units in runtime units.**

### 10.3 Streaming/Serialization

Published property types, defaults, property editors, `DefineProperties`, `ReadComponent`/`WriteComponent`, saved form compatibility. **Changing published property affects existing resources.** Treat serialized data as compatibility contract.

### 10.4 UI Thread

LCL controls = main thread. Keep UI state/operations on main thread. Use explicit mechanisms for background-to-UI data transfer. **Don't make business logic dependent on visual controls.**

## 11. Configuration and Dependencies

### 11.1 Configuration

Separate data from behavior. Define: source, validation, defaults, versioning, application timing, invalid/missing value policy. **Don't read config from arbitrary low-level methods.** Load/validate at clear boundary.

### 11.2 Dependency Injection

Constructor/property injection, explicit init, composition root. **Don't build full DI framework when explicit constructors/factories suffice.**

### 11.3 Global State

Makes dependencies implicit, complicates testing/init/concurrency. Use only for genuine process-wide state with well-understood lifecycle. When unavoidable: encapsulate, define init/shutdown, thread-safety, don't expose mutable data, make dependencies discoverable.

## 12. Refactoring Legacy

### 12.1 Incremental

Identify: externally observable behavior, dependent modules, serialized data/config, ownership conventions, regression tests, limited target. **Prefer incremental behavior-preserving changes.**

### 12.2 Characterization Tests

Describe existing behavior before changing. May preserve non-ideal behavior but distinguish intentional changes from regressions.

### 12.3 Refactoring Order

1. Improve naming/clarity
2. Extract cohesive internal methods
3. Reduce public interfaces
4. Clarify ownership
5. Separate responsibilities
6. Remove circular deps
7. Introduce abstractions with measurable value
8. Optimize after correctness

**Don't combine large redesign with unrelated functional changes.**

### 12.4 Preserve Compatibility

Source, binary, serialized resources, configuration, plugins, runtime behavior. **Compiles ≠ works.**

## 13. Architecture Decision Records

Record for significant decisions: context, problem, alternatives, solution, reasons, consequences/limitations. Lightweight record > undocumented assumptions.

**Don't document every trivial choice.** Record decisions affecting module boundaries, lifecycle, compatibility, future development.

## 14. Review Checklist

**Structure:** clear responsibility per module, intentional dependency direction, no circular deps, limited/stable public interfaces, shared abstraction ownership.

**Object design:** classes maintain invariants, composition/inheritance appropriate, ownership/lifetime explicit, exception-safe cleanup, interface lifetime understood.

**Extensibility:** deliberate extension points, documented contracts, justified factories/registries, compatibility considered.

**Lazarus/LCL:** runtime/design-time separated, forms don't own business logic, streaming compatibility considered, main-thread requirements respected.

**Maintainability:** incremental changes, understood existing behavior, significant decisions documented, tests cover contracts/state transitions.

## 15. Final Standard

Architecture suitable when: (1) responsibilities/dependencies understandable, (2) ownership/lifecycle predictable, (3) public contracts stable/explicit, (4) components evolve without coupling, (5) failure/shutdown defined, (6) platform/framework deps isolated, (7) supports actual scale/complexity, (8) abstractions provide real value not extra layers.

**Central rule: architecture should reduce cost/risk of future changes, not become additional complexity.**
