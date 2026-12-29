# FPC Compiler and Runtime

**Version:** 1.0 | **Scope:** FPC compiler architecture, RTL/FCL, version management, platform-specific implementation, source-based investigation.

## 1. Purpose

Guidelines for FPC compiler architecture, runtime environment, standard libraries, and investigating their implementation.

Distinguish: language features, compiler implementation, runtime library behavior, standard package behavior, platform-specific implementation, third-party libraries. **Never treat these layers as interchangeable.**

## 2. FPC Architecture

### 2.1 Compiler

Parsing, semantic analysis, type checking, generic specialization, code generation, target-specific code gen, object file generation, linking integration. Version determines features, directives, optimizations, target capabilities.

### 2.2 RTL

System init/final, memory management, strings/dynamic arrays, exceptions, file/stream ops, OS abstractions, basic threading, fundamental types. **Behavior depends on target OS, CPU, compiler config.**

### 2.3 FCL

Higher-level on RTL: containers/collections, XML, DB abstractions, networking, compression, streams, component utilities. **Not all FCL units available on every target; not all packages in every installation.**

### 2.4 Additional Packages & Lazarus

Additional packages: check availability/dependencies independently. Lazarus = separate IDE: LCL, WidgetSets, components, design-time, build tools. **Don't attribute Lazarus/LCL behavior to compiler/RTL.**

## 3. Version Management

### 3.1 Identification

Before version-dependent investigation: FPC version, compiler executable, target CPU/OS, compiler mode, conditional defines, optimization/code-gen options, RTL/FCL version, third-party packages.

```bash
fpc -iV       # version
fpc -iTP      # target platform
fpc -iTO      # target OS
```

**Don't assume PATH compiler = Lazarus/CI compiler.**

### 3.2 Release Branches

Distinguish: official releases, stable fixes branches, development branches, snapshots, locally patched builds. **Fixes branch may have changes not in latest release. Similar version numbers ≠ identical code.**

### 3.3 Compatibility

When proposing solution: (1) min supported FPC version, (2) feature exists?, (3) RTL/FCL API exists?, (4) implementation differs between versions?, (5) target restrictions?, (6) conditional compilation needed? **Don't use newer API just because docs say so.**

### 3.4 Regression Investigation

Compare: compiler source, RTL impl, package impl, changelog, fixes commits, regression tests. **Source comparison > inferring from release numbers.**

## 4. Compiler Configuration

More than source code affects behavior. Layers: command-line options, `fpc.cfg`, source directives, unit directives, conditional symbols, target defaults, build-system config. Inspect effective invocation on unexpected builds.

### 4.1 Language Modes

`fpc`, `objfpc`, `delphi`, `tp`. Affects: syntax, compatibility, constructs. **Identical source ≠ identical semantics in different modes.** Check mode switches, string/char semantics, class/record features, operator overloading, generics, scope/visibility.

### 4.2 Conditional Compilation

`{$IFDEF}`, `{$IFNDEF}`, `{$IF}`, `{$ELSE}`, `{$ENDIF}`, target symbols, project symbols. **Follow actual active path. Never analyze inactive conditional code.**

### 4.3 Optimization

Record compiler options, check optimization enabled, consider inlining, range/overflow checks, stack checking, debug vs release, inspect assembly when needed. **Not every optimization difference = compiler bug.**

## 5. Units and Binary Compatibility

Compiled units: `.pas/.pp/.inc` (source), `.ppu` (unit info), `.o` (object), executables/shared libs.

### 5.1 PPU Files

PPU = compiler-readable unit info. Compatibility depends on compiler/compilation config. **Don't assume PPU from another FPC version is safe.**

### 5.2 Unit Consistency

Strange compile/link errors: check unit search path, duplicate names, stale PPU, PPU/object build mismatch, target CPU/OS match, package dependency consistency. Clean rebuild when needed. **First identify inconsistency, don't just delete compiled files.**

### 5.3 Full Rebuild After Unit Changes

**Rule:** after changing any module/unit, always do a **full rebuild**. Stale `.ppu`/`.o` files from incremental builds can cause link errors or **internal compiler errors (ICE)**; a build reusing old PPUs is not valid verification.

- **CLI:** `fpc -B project.lpr` — `-B` = "Build all modules" (recompiles all used units, ignoring timestamps).
- **Lazarus / lazbuild:** `lazbuild -B project.lpi` (`--build-all`), `-r`/`--recursive` for dependencies; IDE: **Run → Clean up and Build**.
- `-B` does not rebuild precompiled RTL/FCL packages — rebuild those separately if changed.

### 5.4 Conditional Interfaces

Unit may expose different declarations based on compilation symbols. **Two builds of same source may have different effective interfaces.** Consider for package incompatibility.

## 6. RTL Investigation

Follow actual implementation. Typical areas needing source verification: string allocation/ref management, dynamic array ops, Variant conversions, exception handling, memory allocation, file ops, thread sync, OS abstractions.

### 6.1 Memory Management

Distinguish: managed vs unmanaged, reference-counted, object instances, interface refs, external resources. **Different types ≠ same lifetime model.** Examine: init, assignment, copying, finalization, ref counting, ownership transfer, exception paths.

### 6.2 Exceptions

Check actual implementation: propagation, stack unwinding, nested try..finally, resource cleanup, exceptions during destruction, platform-specific behavior.

### 6.3 Strings and Variants

String type aliases, code page info, ref counting, copy-on-write, implicit conversions. Variant: empty/null values, operators, comparison rules. **Don't transfer Delphi assumptions to FPC.**

## 7. FCL Investigation

FCL units = independently versioned. When investigating FCL class: locate unit → declaration → method impl → inherited methods → init/final → platform-specific code → tests. **Don't infer from names/docs alone.**

## 8. Platform-Specific Implementation

Investigate actual target for: threading, sync, filesystems, dynamic libs, processes, networking, memory allocation, native API bindings. **Windows ≠ Linux. Consider CPU architecture and ABI. Don't assume platform abstraction guarantees identical behavior.**

## 9. Source Code Navigation

FPC source tree = primary reference.

| Directory | Purpose |
|---|---|
| `compiler/` | Compiler implementation |
| `rtl/` | Runtime library |
| `packages/` | Additional packages/libraries |
| `packages/fcl-*` | FCL implementations |
| `packages/*/tests/` | Package tests |

**Investigation procedure:** declaration → implementation → inherited → helpers → conditional compilation → platform-specific → version comparison → tests. **Don't stop at public declaration for implementation questions.**

## 10. Compiler Diagnostics

Preserve complete diagnostic, identify source location, inspect surrounding declarations, check mode/switches, consider overload resolution/implicit conversions/conditional compilation. **Reported error may be consequence of earlier declaration.** Create minimal test case when needed.

## 11. Build and Link Investigation

Distinguish: compilation errors, unit loading errors, PPU incompatibility, object file incompatibility, linker errors, missing libs, runtime loading errors. Inspect: invocation, search paths, include paths, library paths, target arch, linker config, native deps. **Successful compile ≠ app starts on target.**

## 12. Verification

Strongest practical verification: (1) inspect source, (2) compile minimal example, (3) run focused test, (4) compare platforms, (5) compare versions, (6) inspect assembly. Clearly distinguish: confirmed source behavior, confirmed compiler behavior, experimental observation, reasoned assumptions, unverified hypotheses. **Never report hypothesis as confirmed characteristic.**

## 13. Resources

- Docs: https://www.freepascal.org/docs/
- Source: https://www.freepascal.org/docs/download/source/
- Repository: https://gitlab.com/freepascal.org/fpc/source
- FAQ: https://www.freepascal.org/docs/faq/
- Prog Guide: https://www.freepascal.org/docs-html/prog/prog.html
- RTL ref: https://www.freepascal.org/docs-html/rtl/
- FCL ref: https://www.freepascal.org/docs-html/fcl/

**Select docs matching investigated compiler version.**

## 14. Final Rule

Prioritize **actual implementation** over assumptions from language familiarity. Method name, docs, or Delphi equivalent ≠ sufficient evidence of behavior. Goal: understand what specific compiler/runtime actually do on specified target platform.
