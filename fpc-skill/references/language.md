# Object Pascal Language Reference for FPC

**Version:** 1.0
**Scope:** Free Pascal, Object Pascal, language semantics, type system, compiler modes, version-dependent features.

## 1. Purpose

This document defines engineering guidelines for writing and analyzing Object Pascal code using Free Pascal.

It focuses on language semantics, type system behavior, compiler-specific features and constructs that require particular attention in production software.

The agent must distinguish:
- Standard Object Pascal concepts.
- Delphi-compatible language features.
- FPC-specific extensions.
- Version-dependent compiler behavior.
- Compiler mode-dependent behavior.

Never assume that familiarity with Delphi guarantees compatibility with Free Pascal.

## 2. Compiler Modes and Language Compatibility

Before analyzing language constructs, identify the active compiler mode.

Common modes:

- `objfpc`
- `delphi`
- `fpc`
- `tp`
- `macpas`

The `objfpc` mode is commonly used in Lazarus applications.

The mode can affect:
- Generic syntax.
- Class and record declarations.
- Operator overloading.
- Properties.
- String behavior.
- Scope and visibility.
- Language extensions.

Use explicit mode directives when appropriate.

Example:

```pascal
{$mode objfpc}{$H+}
```

Do not change the compiler mode of an existing project without understanding the consequences for the entire codebase.

When using advanced language features, verify their availability in the minimum supported FPC version.

## 3. Type System

### 3.1 Fundamental types

Understand the differences between:

- Integer types.
- Floating-point types.
- Boolean types.
- Character types.
- Enumerations.
- Subranges.
- Sets.
- Pointers.
- Procedural types.
- Managed types.

Never assume that a type has the same size on every target architecture.

When binary compatibility matters, verify:
- Size.
- Alignment.
- Signedness.
- Packing.
- Calling convention.
- Record layout.

Use explicit-width types when data representation is part of an external contract.

Examples:

- `Int8`, `Int16`, `Int32`, `Int64`.
- `UInt8`, `UInt16`, `UInt32`, `UInt64`.
- `Single`, `Double`, `Extended`.

Do not use native-sized integer types for serialized formats or external binary structures unless the format explicitly requires platform-dependent sizes.

### 3.2 Type aliases and distinct types

Distinguish between aliases and newly declared types.

```pascal
type
  TMyInteger = Integer;
  TMyIndex = type Integer;
```

An alias reuses the original type identity, whereas a distinct type introduces a separate type identity.

Use distinct types when stronger type safety is useful.

### 3.3 Type conversions

Consider:
- Implicit conversions.
- Explicit casts.
- Range checking.
- Overflow.
- Signed and unsigned conversions.
- Floating-point precision.
- String encoding conversions.

Do not assume that a successful type conversion preserves the original value.

Use explicit validation when converting external input or potentially out-of-range values.

### 3.4 Enumerations and sets

Enumerations are useful for representing finite state spaces.

Sets are appropriate for compact collections of ordinal values.

Consider:
- Enumeration storage size.
- Set base type restrictions.
- Set operation semantics.
- Serialization requirements.

Do not assume that the in-memory representation of an enumeration is a stable external format.

## 4. Records

Records are value types with potentially complex behavior.

They can contain:
- Fields.
- Methods.
- Properties.
- Class methods.
- Class operators.
- Advanced record features.

Example:

```pascal
type
  TOffset = record
    X: Integer;
    Y: Integer;

    class operator +(const A, B: TOffset): TOffset;
  end;
```

### 4.1 Value semantics

Record assignment generally copies the record value.

However, records containing managed fields require additional consideration.

Examples include:
- AnsiString.
- UnicodeString.
- Dynamic arrays.
- Interfaces.
- Variants.
- Nested managed records.

Do not treat every record assignment as a simple byte-for-byte copy.

### 4.2 Advanced records

When using advanced records, verify:
- Supported language mode.
- Compiler version.
- Operator syntax.
- Initialization and finalization behavior.
- Managed field handling.

### 4.3 Operator overloading

Use overloaded operators when they express natural operations on the type.

Examples:
- Arithmetic operations.
- Comparisons.
- Coordinate and vector operations.
- Mathematical structures.

Avoid excessive operator overloading that makes expressions difficult to understand.

Operators should preserve intuitive semantics.

### 4.4 Record layout

For external binary structures, investigate:
- `packed record`.
- Alignment directives.
- Field sizes.
- Platform ABI.
- Endianness.
- Compiler-specific layout rules.

Do not assume that an ordinary record has a fixed binary layout across platforms.

## 5. Classes and Object Lifetime

Classes are reference-based object types.

A variable of class type contains an object reference, not the complete object value.

### 5.1 Construction and destruction

Understand:
- Constructor execution.
- Inherited constructor calls.
- Partial construction failures.
- Destructor execution.
- Ownership relationships.
- Exception safety.

Typical resource management:

```pascal
Obj := TMyObject.Create;
try
  Obj.Execute;
finally
  Obj.Free;
end;
```

Do not assume that a constructor failure automatically cleans up resources acquired by unrelated external objects or native APIs.

### 5.2 Ownership

Every object should have a clearly defined ownership model.

Common models:
- Exclusive ownership.
- Parent-owned components.
- Shared non-owning references.
- Interface reference counting.
- Explicit ownership transfer.

Avoid ambiguous ownership.

Do not allow multiple owners to independently destroy the same object.

### 5.3 Inheritance

Use inheritance when a genuine substitutable relationship exists.

Consider:
- Virtual methods.
- Dynamic methods.
- Abstract methods.
- Method overriding.
- Visibility.
- Constructor behavior.
- Destruction order.

Prefer composition when inheritance creates unnecessary coupling.

### 5.4 Properties

Properties provide controlled access to fields or methods.

Consider:
- Read and write accessors.
- Published properties.
- RTTI visibility.
- Default values.
- Stored directives.
- Indexed properties.
- Property editor integration in Lazarus.

Do not assume that a published property necessarily has a writable setter.

A property may expose read-only behavior.

## 6. Interfaces

Interfaces define contracts between objects.

Important considerations:

- Interface identity.
- Reference counting.
- QueryInterface.
- AddRef and Release.
- COM-style interfaces.
- CORBA-style interfaces.

FPC supports different interface models.

Do not assume that every interface automatically manages object lifetime.

Before using interfaces, establish:
- Which interface model is active.
- Whether reference counting is implemented.
- Who owns the implementing object.
- How interface references are released.
- Whether cycles are possible.

Never mix ownership assumptions from different interface models.

## 7. Generics

FPC supports generic types and routines.

Example in `objfpc` mode:

```pascal
type
  generic TContainer<T> = class
  private
    FValue: T;
  public
    property Value: T read FValue write FValue;
  end;

var
  Container: specialize TContainer<Integer>;
```

In Delphi mode, generic syntax differs.

When using generics, consider:

- Specialization.
- Type constraints.
- Nested generic types.
- Generic methods.
- Managed type parameters.
- Compiler version limitations.
- Code size and specialization costs.

Do not assume that all Delphi generic features are supported identically in FPC.

Verify complicated generic constructs with a minimal compilation test.

## 8. Strings and Character Encoding

String handling is particularly important in cross-platform applications.

Distinguish between:

- `ShortString`.
- `AnsiString`.
- `RawByteString`.
- `UnicodeString`.
- `WideString`.
- `UTF8String`.
- `PChar`.
- `PWideChar`.

### 8.1 String semantics

Consider:
- Reference counting.
- Copy-on-write.
- Code pages.
- Implicit conversions.
- Character encoding.
- Null termination.
- String lifetime.

Do not assume that `string` always means UnicodeString.

Its meaning depends on compiler configuration and directives.

### 8.2 Encoding

For external data, explicitly define the encoding contract.

UTF-8 is generally preferable for modern cross-platform text interfaces.

However:
- A string containing UTF-8 bytes is not necessarily a UnicodeString.
- Byte length is not character count.
- Character count is not grapheme count.
- PChar conversion can introduce lifetime and encoding issues.

Do not use `Length` as a universal measure of displayed character count.

### 8.3 String conversions

Avoid unnecessary implicit conversions between different string types.

For performance-sensitive code, consider:
- Temporary allocations.
- Reference count changes.
- Encoding conversions.
- Buffer copying.

Use explicit conversion routines when encoding requirements must be unambiguous.

## 9. Variants

Variants support dynamically typed values.

Important Variant states include:

- Empty.
- Null.
- Assigned values.
- Unassigned values.
- Variant types with specialized representations.

Do not confuse `VarIsEmpty`, `VarIsNull`, `VarIsClear` and comparisons with `Unassigned`.

These operations have different semantics.

When designing Variant helper methods, clearly distinguish:
- Whether a Variant has an assigned value.
- Whether it represents Empty or Null.
- Whether it can be converted to a requested type.

Avoid method names such as `IsAssigned` unless the method precisely matches the expected semantics.

Prefer explicit names such as `HasValue` or `IsEmptyOrNull` when their definitions are unambiguous.

When implementing Variant helpers, inspect the actual FPC Variant implementation and test all relevant states.

## 10. Pointers and Low-Level Operations

Pointers provide direct memory access and require strict ownership and lifetime discipline.

Consider:
- Allocation and deallocation.
- Pointer arithmetic.
- Alignment.
- Bounds.
- Aliasing.
- Buffer lifetime.
- Managed types.
- External memory ownership.

Low-level operations such as `Move`, `FillChar`, pointer casts and direct memory access require special care.

Never blindly use `Move` or `FillChar` on records containing managed fields.

Such operations can bypass reference counting and initialization/finalization requirements.

Use ordinary assignment for managed values unless a carefully verified low-level implementation is necessary.

## 11. Procedural Types and Callbacks

Procedural types are useful for callbacks and event-driven designs.

Distinguish between:
- Global procedure pointers.
- Method pointers (`procedure of object`).
- Nested procedure variables.
- Anonymous methods or closure-like constructs where supported.

For method pointers, understand that the reference contains both the code address and the associated object instance.

Do not retain a callback referencing an object beyond that object's lifetime.

When using callbacks across threads, establish synchronization and ownership rules.

## 12. RTTI and Type Information

RTTI allows runtime inspection of types and members.

Consider:
- `TypeInfo`.
- `PTypeInfo`.
- `TypInfo`.
- Published properties.
- Property editors.
- Runtime type inspection.
- Type registration.

Do not assume that all public members are available through RTTI.

Published properties and ordinary public properties have different reflection characteristics.

When using RTTI:
- Verify the relevant type information is generated.
- Check supported property kinds.
- Validate type conversions.
- Handle unsupported property types.
- Consider compiler-version differences.

For Lazarus design-time integration, distinguish compiler RTTI from IDE registration and property editor infrastructure.

## 13. Exceptions and Initialization

Object Pascal provides structured exception handling.

Use:
- `try..finally` for cleanup.
- `try..except` for exception handling.

Do not suppress exceptions without a clear recovery strategy.

Consider initialization and finalization of:
- Global variables.
- Managed types.
- Units.
- Resources.
- External libraries.

Unit initialization order and finalization order matter when units depend on one another.

Avoid complex initialization dependencies between units.

## 14. Compiler Directives

Compiler directives can alter language semantics and generated code.

Common categories:
- Language mode.
- String mode.
- Range and overflow checking.
- Alignment.
- Packing.
- Optimization.
- Inlining.
- Conditional compilation.
- Calling conventions.

Always inspect relevant directives before drawing conclusions about code behavior.

Do not introduce project-wide directives to solve a problem that can be handled locally.

## 15. Language Feature Verification

When proposing a language construct:

1. Identify the minimum supported FPC version.
2. Identify the active language mode.
3. Check official documentation.
4. Check compiler implementation if semantics are unclear.
5. Compile a minimal example when practical.
6. Verify behavior involving managed types or runtime semantics.

A syntactically valid example is not sufficient proof of correct runtime behavior.

## 16. Coding Standards

Prefer:
- Explicit types where they improve clarity.
- Consistent naming.
- Clear ownership.
- Small cohesive methods.
- Predictable side effects.
- Explicit conversion at API boundaries.
- Strongly typed interfaces.

Avoid:
- Unnecessary casts.
- Unchecked pointer arithmetic.
- Unclear Variant semantics.
- Hidden ownership transfer.
- Excessive implicit conversions.
- Unsafe memory manipulation.
- Unnecessary global state.

Follow existing project conventions unless they create a concrete correctness or maintainability problem.

## 17. Final Rule

The agent must reason about Object Pascal according to actual Free Pascal semantics.

Never substitute assumptions based on Delphi, C++, C# or generic programming knowledge for verified FPC behavior.

When semantics are version-dependent or unclear, investigate the compiler implementation and construct a focused test.

The objective is safe, predictable and maintainable Object Pascal code suitable for long-term industrial development.
