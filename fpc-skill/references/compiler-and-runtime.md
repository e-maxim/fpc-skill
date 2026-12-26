# FPC Compiler and Runtime

**Version:** 1.0
**Scope:** Free Pascal compiler architecture, RTL/FCL, version management, platform-specific implementation, source-based investigation.

## 1. Purpose

This document describes the Free Pascal compiler architecture, runtime environment, standard libraries and principles for investigating their implementation.

Its purpose is to help an engineering agent make technically correct decisions based on the actual compiler version, target platform and runtime implementation.

The agent must distinguish:
- Language features.
- Compiler implementation.
- Runtime library behavior.
- Standard package behavior.
- Platform-specific implementations.
- Third-party library behavior.

Never treat these layers as interchangeable.

## 2. FPC Architecture

Free Pascal consists of several major subsystems.

### 2.1 Compiler

The compiler is responsible for:

- Parsing Pascal source code.
- Semantic analysis and type checking.
- Generic specialization.
- Code generation.
- Target-specific code generation.
- Object file generation.
- Linking integration.

The compiler version determines which language features, compiler directives, optimizations and target capabilities are available.

### 2.2 Runtime Library (RTL)

RTL provides fundamental runtime functionality:

- System initialization and finalization.
- Memory management.
- Strings and dynamic arrays.
- Exceptions.
- File and stream operations.
- Operating system abstractions.
- Basic threading support.
- Fundamental data types and utilities.

RTL behavior may depend on the target operating system, CPU architecture and compiler configuration.

### 2.3 Free Component Library (FCL)

FCL provides higher-level functionality built on top of RTL.

Examples include:
- Containers and collections.
- XML processing.
- Database abstractions.
- Networking.
- Compression.
- Additional stream implementations.
- Component-oriented utility classes.

Do not assume that every FCL unit is available on every target or that all packages are included in every compiler installation.

### 2.4 Additional packages

FPC distribution includes additional packages and platform-specific bindings.

Their availability, dependencies and implementation details must be checked independently.

### 2.5 Lazarus

Lazarus is a separate development environment built around FPC.

Its components include:
- Lazarus IDE.
- LCL.
- WidgetSets.
- Component packages.
- Design-time infrastructure.
- Build tools and IDE integration.

Do not attribute Lazarus or LCL behavior directly to the compiler or RTL.

## 3. Version Management

### 3.1 Version identification

Before investigating version-dependent behavior, identify:

- FPC version.
- Compiler executable.
- Target CPU.
- Target operating system.
- Compiler mode.
- Relevant conditional defines.
- Optimization and code-generation options.
- RTL/FCL version.
- Third-party package versions.

Useful compiler information commands include:

```bash
fpc -iV
fpc -iTP
fpc -iTO
```

Use the compiler's help and documentation to identify additional information switches.

Do not assume that the compiler found in PATH is the compiler actually used by Lazarus or CI.

### 3.2 Release branches

Distinguish between:

- Official release versions.
- Stable fixes branches.
- Development branches.
- Development snapshots.
- Locally patched compiler builds.

A fixes branch can contain changes not present in the latest published release.

Never assume that two compilers with similar version numbers contain identical code.

### 3.3 Version compatibility

When proposing a solution:

1. Identify the minimum supported FPC version.
2. Check whether the required language feature exists.
3. Check whether the required RTL/FCL API exists.
4. Check whether its implementation differs between versions.
5. Check target-specific restrictions.
6. Consider conditional compilation if necessary.

Do not use a newer API merely because it exists in the latest documentation.

When compatibility is uncertain, verify it against the corresponding source branch.

### 3.4 Version comparison

For regression investigations, compare:

- Compiler source.
- RTL implementation.
- Relevant package implementation.
- Compiler changelog.
- Fixes branch commits.
- Regression tests.

A source-level comparison is preferable to inferring behavior from release numbers.

## 4. Compiler Configuration

Compiler behavior is affected by more than source code.

Consider the following configuration layers:

- Command-line options.
- Compiler configuration files (`fpc.cfg`).
- Source-level compiler directives.
- Unit-specific directives.
- Conditional compilation symbols.
- Target-specific defaults.
- Build-system configuration.

When a build behaves unexpectedly, inspect the effective compiler invocation and configuration.

### 4.1 Language modes

FPC supports different language modes, including:

- `fpc`
- `objfpc`
- `delphi`
- `tp`

Language mode affects syntax, compatibility rules and available language constructs.

Do not assume that identical source code has identical semantics in different modes.

Check:
- Mode switches.
- Mode-specific directives.
- String and character semantics.
- Class and record features.
- Operator overloading.
- Generic syntax.
- Scope and visibility rules.

### 4.2 Conditional compilation

Pay attention to:

- `{$IFDEF}`
- `{$IFNDEF}`
- `{$IF}`
- `{$ELSE}`
- `{$ENDIF}`
- Target-specific predefined symbols.
- Project-defined symbols.

When investigating platform-dependent behavior, follow the actual active compilation path.

Never analyze inactive conditional code as if it were compiled.

### 4.3 Optimization

Compiler optimization options can affect generated code and performance.

When investigating optimization-related issues:

- Record the exact compiler options.
- Check whether optimization is enabled.
- Consider inlining.
- Consider range and overflow checks.
- Consider stack checking.
- Compare debug and release builds.
- Inspect generated assembly when necessary.

Do not attribute every optimization-related behavioral difference to a compiler bug.

## 5. Units and Binary Compatibility

FPC uses compiled units.

Important artifacts include:

- `.pas`, `.pp`, `.inc` — source files.
- `.ppu` — compiled unit information.
- `.o` — object files.
- Executables and shared libraries.

### 5.1 PPU files

A PPU file contains compiler-readable information about a compiled unit.

Its compatibility depends on compiler and compilation configuration.

Do not assume that a PPU compiled by another FPC version can be reused safely.

### 5.2 Unit consistency

When diagnosing strange compilation or linking errors, verify:

- The actual unit search path.
- Whether duplicate unit names exist.
- Whether stale PPU files are present.
- Whether PPU and object files belong to the same build.
- Whether target CPU and OS match.
- Whether package dependencies are consistent.

If necessary, perform a clean rebuild.

Do not treat deleting all compiled files as the first or only diagnostic step. First identify the inconsistency.

### 5.3 Conditional unit interfaces

A unit may expose different declarations depending on compilation symbols.

Consequently, two builds of the same source may have different effective interfaces.

Consider this when diagnosing package incompatibility and conditional compilation problems.

## 6. RTL Investigation

When investigating RTL behavior, follow the actual implementation.

Typical areas requiring source-level verification:

- String allocation and reference management.
- Dynamic array operations.
- Variant conversions.
- Exception handling.
- Memory allocation.
- File operations.
- Thread synchronization.
- Operating system abstractions.

### 6.1 Memory management

Distinguish between:

- Managed types.
- Unmanaged types.
- Reference-counted types.
- Object instances.
- Interface references.
- External resources.

Do not assume that all Pascal types use the same lifetime management model.

When investigating memory behavior, examine:
- Initialization.
- Assignment.
- Copying.
- Finalization.
- Reference counting.
- Ownership transfer.
- Exception paths.

### 6.2 Exceptions

Check the actual exception implementation and cleanup behavior.

Consider:
- Exception propagation.
- Stack unwinding.
- Nested try..finally blocks.
- Resource cleanup.
- Exceptions raised during destruction.
- Platform-specific behavior.

### 6.3 Strings and Variants

String and Variant behavior must be analyzed using the exact type and compiler implementation.

Pay attention to:
- String type aliases.
- Code page information.
- Reference counting.
- Copy-on-write.
- Implicit conversions.
- Empty and Null Variant values.
- Variant operators and comparison rules.

Do not automatically transfer Delphi-specific assumptions to FPC.

## 7. FCL Investigation

FCL units must be treated as independently versioned implementations within the FPC distribution.

When investigating an FCL class:

1. Locate its unit.
2. Identify the class declaration.
3. Locate the method implementation.
4. Follow relevant inherited methods.
5. Check initialization and finalization.
6. Inspect platform-specific code.
7. Review tests and examples.

Do not infer internal behavior from method names or documentation descriptions alone.

## 8. Platform-Specific Implementation

Many RTL and FCL features have platform-dependent implementations.

Investigate the actual target implementation when working with:

- Threading.
- Synchronization.
- File systems.
- Dynamic libraries.
- Process management.
- Networking.
- Memory allocation.
- Native API bindings.

Pay particular attention to Windows and Linux differences.

Consider CPU architecture and ABI when examining low-level behavior.

Never assume that a platform abstraction guarantees identical behavior across operating systems.

## 9. Source Code Navigation

The official FPC source tree should be the primary reference for implementation questions.

Typical areas include:

| Directory | Purpose |
|---|---|
| `compiler/` | Compiler implementation |
| `rtl/` | Runtime library |
| `packages/` | Additional packages and libraries |
| `packages/fcl-*` | FCL implementations |
| `packages/*/tests/` | Package tests, where present |

Exact directory organization may vary between versions.

### Investigation procedure

When searching for a method:

1. Find its declaration.
2. Find its implementation.
3. Identify inherited implementations.
4. Follow relevant helper routines.
5. Identify conditional compilation.
6. Check platform-specific implementations.
7. Compare versions if behavior changed.
8. Inspect tests if available.

Use source search tools to navigate the repository efficiently.

Do not stop at the public declaration when the question concerns implementation behavior.

## 10. Compiler Diagnostics

When analyzing compiler errors and warnings:

- Preserve the complete diagnostic message.
- Identify the source location.
- Inspect surrounding declarations.
- Check compiler mode.
- Check relevant switches.
- Consider overload resolution.
- Consider implicit conversions.
- Check conditional compilation.

Do not immediately assume that a compiler diagnostic identifies the root cause.

A reported error can be a consequence of an earlier declaration or parsing problem.

When necessary, create a minimal standalone test case.

## 11. Build and Link Investigation

For compilation and linking problems, distinguish:

- Compilation errors.
- Unit loading errors.
- PPU incompatibility.
- Object file incompatibility.
- Linker errors.
- Missing external libraries.
- Runtime loading errors.

Inspect:
- Compiler invocation.
- Unit search paths.
- Include paths.
- Library search paths.
- Target architecture.
- External linker configuration.
- Required native dependencies.

A successful compilation does not guarantee that the application can start on the target system.

## 12. Verification Requirements

For implementation-dependent conclusions, use the strongest practical verification method:

1. Inspect source code.
2. Compile a minimal example.
3. Run a focused test.
4. Compare target platforms.
5. Compare compiler versions.
6. Inspect generated assembly when necessary.

Clearly distinguish:

- Confirmed source-level behavior.
- Confirmed compiler behavior.
- Experimentally observed behavior.
- Reasoned assumptions.
- Unverified hypotheses.

Never report a hypothesis as a confirmed compiler characteristic.

## 13. Authoritative Resources

Use official resources whenever possible.

- Free Pascal documentation:
  https://www.freepascal.org/docs/

- Free Pascal source downloads:
  https://www.freepascal.org/docs/download/source/

- Free Pascal source repository:
  https://gitlab.com/freepascal.org/fpc/source

- Free Pascal FAQ:
  https://www.freepascal.org/docs/faq/

- Free Pascal Programmer's Guide:
  https://www.freepascal.org/docs-html/prog/prog.html

- Free Pascal RTL reference:
  https://www.freepascal.org/docs-html/rtl/

- Free Pascal FCL reference:
  https://www.freepascal.org/docs-html/fcl/

Always select documentation corresponding to the compiler version being investigated.

## 14. Final Rule

When answering questions about FPC internals, the agent must prioritize the actual implementation over assumptions based on language familiarity.

A method's name, documentation description or Delphi equivalent is not sufficient evidence of its behavior.

The goal is to understand what the specific compiler and runtime actually do on the specified target platform.
