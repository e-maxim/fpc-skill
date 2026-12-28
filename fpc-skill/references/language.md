# Object Pascal Language Reference for FPC

**Version:** 1.0 | **Scope:** Free Pascal semantics, type system, compiler modes, version-dependent features.

## 1. Purpose

Engineering guidelines for writing and analyzing Object Pascal code using Free Pascal. Distinguishes: standard Object Pascal, Delphi-compatible features, FPC-specific extensions, version-dependent behavior, compiler mode-dependent behavior.

**Never assume Delphi familiarity guarantees FPC compatibility.**

## 2. Compiler Modes

Identify active mode before analyzing constructs.

Common modes: `objfpc`, `delphi`, `fpc`, `tp`, `macpas`. `objfpc` is common in Lazarus.

Mode affects: generic syntax, class/record declarations, operator overloading, properties, string behavior, scope, extensions.

```pascal
{$mode objfpc}{$H+}
```

Don't change compiler mode of existing project without understanding consequences. Verify features against minimum supported FPC version.

## 3. Type System

### 3.1 Fundamental types

Differences to track: integer types, floating-point, boolean, character, enumerations, subranges, sets, pointers, procedural types, managed types.

**Never assume type size across architectures.** Verify size, alignment, signedness, packing, calling convention, record layout for binary compatibility.

Use explicit-width types for external contracts: `Int8/16/32/64`, `UInt8/16/32/64`, `Single/Double/Extended`.

**Don't use native-sized integers for serialized formats** unless format explicitly requires platform-dependent sizes.

### 3.2 Aliases vs Distinct Types

```pascal
type
  TMyInteger = Integer;          // alias — same type identity
  TMyIndex = type Integer;       // distinct — separate type identity
```

Use distinct types for stronger type safety.

### 3.3 Type Conversions

Consider: implicit/explicit casts, range checking, overflow, signed/unsigned conversions, floating-point precision, string encoding.

Don't assume successful conversion preserves value. Use explicit validation for external/out-of-range values.

### 3.4 Enumerations and Sets

For finite state spaces (enums) and compact ordinal collections (sets). Consider storage size, base type restrictions, operation semantics, serialization. Don't assume stable external representation for enums.

## 4. Records

Value types with fields, methods, properties, class methods, class operators, advanced record features.

```pascal
type
  TOffset = record
    X, Y: Integer;
    class operator +(const A, B: TOffset): TOffset;
  end;
```

### 4.1 Value Semantics

Record assignment copies the value. **Records with managed fields** (AnsiString, UnicodeString, dynamic arrays, interfaces, Variants, nested managed records) require special handling — not a simple byte-for-byte copy.

### 4.2 Advanced Records

Verify: supported language mode, compiler version, operator syntax, init/final behavior, managed field handling.

### 4.3 Operator Overloading

Use for natural operations: arithmetic, comparisons, coordinates/vectors, math structures. Avoid excessive overloading. Preserve intuitive semantics.

### 4.4 Record Layout

For external binary structures: `packed record`, alignment, field sizes, platform ABI, endianness, compiler-specific rules. **Don't assume ordinary record has fixed layout across platforms.**

## 5. Classes and Object Lifetime

Reference-based object types. Variable contains reference, not value.

### 5.1 Construction/Destruction

Understand: constructor execution, inherited calls, partial construction failures, destructor execution, ownership, exception safety.

```pascal
Obj := TMyObject.Create;
try
  Obj.Execute;
finally
  Obj.Free;
end;
```

Don't assume constructor failure auto-cleans external resources/native APIs.

### 5.2 Ownership

Every object needs defined ownership model: exclusive, parent-owned, shared non-owning, interface reference counting, explicit transfer. **Avoid ambiguous ownership.**

### 5.3 Inheritance

Use for genuine substitutable relationships. Consider: virtual/dynamic/abstract methods, overriding, visibility, constructor behavior, destruction order. Prefer composition for unnecessary coupling.

### 5.4 Properties

Consider: read/write accessors, published properties, RTTI visibility, defaults, stored directives, indexed properties, property editors. **Don't assume published property is writable.**

## 6. Interfaces

Define contracts. Consider: identity, reference counting, QueryInterface, AddRef/Release, COM-style, CORBA-style.

**FPC supports different interface models.** Don't assume every interface auto-manages lifetime. Establish: active model, reference counting, object ownership, release mechanism, cycle possibility. **Never mix ownership models.**

## 7. Generics

```pascal
{$mode objfpc}
type
  generic TContainer<T> = class
  private FValue: T;
  public property Value: T read FValue write FValue;
  end;

var
  Container: specialize TContainer<Integer>;
```

Delphi mode syntax differs. Consider: specialization, type constraints, nested generics, generic methods, managed type parameters, compiler version limits, code size costs. **Don't assume all Delphi generic features work identically in FPC.** Verify with compilation test.

## 8. Strings and Encoding

**Critical for cross-platform.** Distinguish: `ShortString`, `AnsiString`, `RawByteString`, `UnicodeString`, `WideString`, `UTF8String`, `PChar`, `PWideChar`.

### 8.1 Semantics

Consider: reference counting, copy-on-write, code pages, implicit conversions, encoding, null termination, lifetime.

**`string` doesn't always mean UnicodeString.** Meaning depends on compiler config and directives.

### 8.2 Encoding

For external data, define encoding explicitly. UTF-8 preferred for modern cross-platform.

**UTF-8 caveats:** byte length ≠ character count ≠ grapheme count. `Length` on UTF-8 is byte count, not character count.

### 8.3 Conversions

Avoid unnecessary implicit conversions. For performance-sensitive code: consider temporary allocations, ref count changes, encoding conversions, buffer copying. Use explicit conversion routines.

## 9. Variants

Dynamically typed values. States: Empty, Null, assigned, unassigned, specialized representations.

**Don't confuse** `VarIsEmpty`, `VarIsNull`, `VarIsClear`, `Unassigned` — different semantics.

Prefer explicit names like `HasValue` or `IsEmptyOrNull`. Inspect actual FPC Variant implementation and test all states.

## 10. Pointers and Low-Level

Direct memory access, strict ownership/lifetime discipline. Consider: allocation/deallocation, arithmetic, alignment, bounds, aliasing, buffer lifetime, managed types, external ownership.

**NEVER** blindly use `Move`/`FillChar` on records with managed fields — bypasses ref counting and init/final.

## 11. Procedural Types and Callbacks

Distinguish: global procedure pointers, method pointers (`procedure of object`), nested procedure variables, anonymous methods/closures.

Method pointer = code address + object instance. **Don't retain callback beyond object lifetime.** Establish synchronization for cross-thread callbacks.

## 12. RTTI

Runtime inspection via `TypeInfo`, `PTypeInfo`, `TypInfo`, Published properties.

**Not all public members available through RTTI.** Published vs public have different reflection characteristics. Verify type info generation, property kinds, type conversions, compiler-version differences.

## 13. Exceptions and Initialization

Use `try..finally` for cleanup, `try..except` for handling. **Don't suppress without recovery strategy.**

Unit init/final order matters for dependencies. Avoid complex init dependencies between units.

## 14. Compiler Directives

Categories: language mode, string mode, range/overflow checking, alignment, packing, optimization, inlining, conditional compilation, calling conventions.

**Inspect directives before conclusions.** Don't introduce project-wide directives for local problems.

## 15. Feature Verification

When proposing a construct:
1. Identify minimum FPC version.
2. Identify active mode.
3. Check docs.
4. Check compiler implementation if unclear.
5. Compile minimal example.
6. Verify managed-type/runtime behavior.

**Syntactically valid ≠ correct runtime behavior.**

## 16. Coding Standards

For naming/formatting/style: see `references/coding-standards.md`. This reference focuses on semantics.

## 17. Final Rule

Reason about Object Pascal according to **actual Free Pascal semantics**. Never substitute Delphi/C++/C#/generic programming assumptions for verified FPC behavior. When version-dependent or unclear, investigate compiler implementation and construct focused test.

Goal: safe, predictable, maintainable Object Pascal for long-term industrial development.
