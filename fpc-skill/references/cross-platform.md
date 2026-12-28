# Cross-Platform Development

**Version:** 1.0 | **Scope:** Free Pascal, Windows, Linux, Lazarus, RTL/FCL, native libraries, platform APIs.

## 1. Purpose

Maintain consistent behavior across OSes, minimize platform-dependent code, isolate OS-specific functionality, ensure reproducible builds, avoid assumptions about filesystem/encoding/process/threading, verify runtime compatibility (not just compilation).

Distinguish: source compatibility, binary compatibility, behavioral compatibility.

## 2. Core Principles

### 2.1 Portability by design

Prefer portable RTL/FCL. Use platform APIs only when: unavailable through portable interfaces, native APIs provide necessary capability, performance justifies, OS integration requires. **Isolate platform-specific code behind narrow interfaces.**

### 2.2 Explicit platform assumptions

Never assume Windows = Linux. Differences: filesystem semantics, permissions, path separators, filename case sensitivity, shared libraries, process creation, signals, threading, time/locale, character encoding, GUI backends, dynamic linking, env vars. **Compilation ≠ runtime compatibility.**

### 2.3 Target-aware implementation

Distinguish: host OS (build machine), target OS (executable runs), target CPU arch, target ABI, available runtime libs. **Don't infer target from build machine.**

## 3. Conditional Compilation

### 3.1 Platform Directives

```pascal
{$IFDEF MSWINDOWS}  // Windows
{$ENDIF}
{$IFDEF UNIX}       // Unix-like
{$ENDIF}
{$IFDEF LINUX}      // Linux
{$ENDIF}
{$IFDEF CPUX86_64}  // x86-64
{$ENDIF}
{$IFDEF CPUAARCH64} // ARM64
{$ENDIF}
```

Verify exact predefined symbols for target FPC version. **Don't confuse OS symbols with CPU arch symbols.**

### 3.2 Keep Localized

Avoid scattering platform checks through business logic. Prefer platform service abstraction:

```
Platform/
    PlatformService.pas
    PlatformService.Windows.pas
    PlatformService.Linux.pas
```

### 3.3 Avoid Excessive IFDEF

Many nested IFDEFs = hard to understand/maintain. When implementations differ significantly, separate into different units/classes. Keep shared algorithms independent of platform details.

### 3.4 Compiler-Version Conditions

Use only for genuine compatibility differences. Document why version-specific branch needed and when removable. **Avoid accumulating obsolete branches.**

## 4. Filesystem and Paths

### 4.1 Path Construction

Never assume path separator. Use RTL utilities: `IncludeTrailingPathDelimiter`, `ExcludeTrailingPathDelimiter`, `ExtractFilePath`, `ExtractFileName`, `ExpandFileName`, `ExtractFileDir`, `GetCurrentDir`, `SetCurrentDir`. Use `PathDelim` when direct handling needed. Prefer constructing from components over hardcoded separators.

### 4.2 Case Sensitivity

Windows commonly case-insensitive, Linux commonly case-sensitive. `Data/Config.ini` ≠ `data/config.ini` on Linux. Check: unit filenames, resource filenames, config references, dynamic libs, asset dirs, generated files. **Use consistent casing.**

### 4.3 File Permissions

Don't assume created file is executable/accessible. Linux: read/write/execute permissions, dir traversal, user/group ownership, restricted accounts, read-only install dirs. **Don't assume app can write config beside executable.**

### 4.4 Symbolic Links

Linux: symlinks resolve to different locations than textual representation. When behavior depends on actual executable location: distinguish launch path, resolved path, current working dir. **Don't use cwd as substitute for executable dir.**

## 5. Strings and Encoding

### 5.1 Explicit Encoding

Cross-platform code must not depend on implicit system codepages. Types: `ShortString`, `AnsiString`, `UTF8String`, `UnicodeString`, `WideString`, `RawByteString`. **Don't treat as interchangeable.**

### 5.2 UTF-8

Practical for cross-platform text. But `string` ≠ UTF-8 in every FPC config/API context. Define expected encoding for each external boundary: config files, network, DB, filesystem, GUI, ext process args, logs. Convert explicitly crossing boundaries.

### 5.3 Character vs Byte Count

`Length(S)` on UTF-8 = byte count, not Unicode character count. **Be careful passing lengths to APIs expecting byte or character counts.**

### 5.4 PChar and External APIs

`PChar` ≠ universal encoding contract. Verify: expected encoding, pointer type, null termination, pointer retention by API, buffer modification by API, byte vs character length. **Don't pass temp converted string to API retaining pointer beyond call.**

### 5.5 Text Files

Differences: encoding, BOM, line endings, locale formatting. Use explicit encoding/formatting for persistent data and network protocols. **Don't rely on locale for machine-readable numeric formats.**

## 6. OS APIs

### 6.1 Separate Native from Business Logic

Windows API, POSIX, Linux syscalls, process/service mgmt, system info, device access. Wrap in platform-specific services. Business logic depends on behavior, not native API.

### 6.2 Native Type Compatibility

Verify: integer widths, pointer widths, struct alignment, calling conventions, record packing, boolean representation, signedness, handle types. **Pascal declaration from another platform ≠ binary-compatible.** Use exact ABI layout for external records.

### 6.3 Calling Conventions

Verify against actual library headers or official docs. Incorrect conventions = stack corruption/crashes even when compiles.

### 6.4 External Library Bindings

Verify: library name per platform, symbol availability, function signature, calling convention, required version, runtime search paths, dependency chain. Keep platform-specific declarations separate where needed.

## 7. Dynamic Libraries and Linking

### 7.1 Naming

`.dll` (Windows), `.so` (Linux), `.dylib` (macOS). **Don't hardcode filename in shared logic.** Use platform config or platform service.

### 7.2 Runtime Loading

Handle failures: not found, missing symbol, incompatible version, missing transitive dep, wrong arch, wrong search path, insufficient permissions. Lib may exist but fail due to unavailable dependencies. **Log actual loading error when API provides.**

### 7.3 ABI Compatibility

Binary contract. Verify: exported symbols, calling conventions, param sizes, struct layout, memory ownership, alloc/dealloc rules, exception boundaries. **Don't pass complex managed Pascal types across binary interface unless both sides support same ABI/ownership.** Prefer stable C-compatible interfaces.

### 7.4 Deployment

Successful build ≠ target has runtime libs. Check: FPC runtime deps, ext shared libs, GUI toolkit deps, C runtime deps, required versions, runtime search paths. Linux: `ldd` for dynamic deps (not complete security/deployment validation). Windows: appropriate dependency tool.

## 8. Process Management

### 8.1 Executable Invocation

Portable process APIs when possible, verify for FPC version. Consider: exe lookup, arg quoting, working dir, env vars, stdin/stdout/stderr, exit codes, termination, child lifetime.

### 8.2 Argument Quoting

Windows and Unix use different argument parsing. **Prefer APIs accepting exe name and arg list separately.** If raw command line: implement quoting per target platform rules.

### 8.3 Environment Variables

Names/conventions differ: `PATH`, `HOME`, `USERPROFILE`, `TEMP`, `TMP`. **Don't assume every variable exists.** Use platform-appropriate directory discovery.

### 8.4 Process Termination

Terminating ≠ identical consequences across platforms. Consider: child processes, open fds/handles, temp files, buffered output, ext resources, graceful shutdown. **Prefer cooperative shutdown when controlling child.**

## 9. Time, Locale, Numeric Formatting

### 9.1 Time Zones

Don't assume system time = UTC or fixed timezone. Distinguish: UTC, local time, monotonic time, timezone-aware timestamps. Use UTC for interoperable timestamps. Use monotonic clocks for elapsed time. **Don't calculate durations by subtracting local wall-clock timestamps when clock adjustments possible.**

### 9.2 Locale

Formatting differs: `1.25` vs `1,25`. Don't use locale-dependent formatting for machine-readable protocols/config unless format requires. Define invariant formatting for: floats, dates, decimal separators, thousands separators, booleans.

### 9.3 Daylight Saving Time

Local time can be ambiguous/nonexistent around DST transitions. **Don't use local timestamps as unique event IDs.** Define timezone and ambiguity policy for scheduling/logging.

## 10. Threading and Synchronization

### 10.1 Portable Sync

Prefer FPC sync abstractions when requirements met. Avoid native sync APIs in shared code unnecessarily. Verify platform-specific impl when correctness depends.

### 10.2 Memory and Atomics

Don't assume hardware/compiler behavior identical across archs. For atomics: verify supported types, alignment, memory-ordering guarantees. **Don't rely on unsynced reads/writes just because works on one arch.**

### 10.3 Thread Lifecycle

Test: worker startup, cancellation, blocking ops, event signaling, waiting, resource destruction. **Don't assume thread scheduling/timing same on Windows and Linux.**

## 11. GUI and Graphics

### 11.1 Separate Rendering from Backend

Distinguish: rendering algorithms, coordinate transforms, text layout, rasterization, window-system integration, native resource mgmt. **Don't embed specific GUI backend assumptions in general rendering code.**

### 11.2 Lazarus Widgetsets

GTK2, GTK3, Qt, Win32/Win64, others. **Behavior not necessarily identical.** Differences: control geometry, z-order, focus, DPI scaling, event delivery, native painting, font rendering, window mgmt. **Test actual widgetset used in production. Win32 fix ≠ GTK2/GTK3 fix.**

### 11.3 DPI and Scaling

DPI differs between OS/widgetsets. Distinguish: logical coords, physical pixels, device-independent units, app scaling, OS scaling. **Don't hardcode 96 DPI. Consistent scaling model for coords and bitmaps.**

### 11.4 Native Graphics Libraries

Cairo, Pango, OpenGL, etc. Verify: lib version, API availability, struct layout, coord conventions, resource lifetime, thread safety, rendering behavior. **Rendering output may differ even with same algorithm. For pixel-sensitive apps: compare actual output on every backend.**

## 12. Build Systems and Cross-Compilation

### 12.1 Reproducible Builds

Explicitly define: compiler version, target CPU/OS, mode, build mode, optimization, packages, ext lib deps, output dirs. **Avoid undocumented defaults or local machine config.**

### 12.2 Cross-Compilation

Requires compatible toolchain and target deps. Verify: compiler target support, target assembler/linker/resource compiler, target libs/headers, package/unit compatibility. **Compiler capable of target code ≠ entire build env configured correctly.**

### 12.3 Isolate Build Outputs

```
build/
    debug/    win64/    linux64/
    release/  win64/    linux64/
    memorycheck/ win64/ linux64/
```

Separate unit output dirs important — PPU/object files depend on compiler version, target, compilation options.

### 12.4 Build Configuration

Keep target-specific options explicit: `-T` target OS, `-P` target processor, `-Fu` unit paths, `-Fi` include paths, `-FE` exe output, `-FU` unit output. **Verify for installed FPC version. Lazarus IDE config ≠ direct fpc CLI builds.**

### 12.5 Resource Compilation

Different tools per platform. For Windows cross-compilation: verify correct resource compiler and target arch. **Host resource compiler ≠ target-compatible resources.**

## 13. Testing Strategy

### 13.1 Test on Actual Targets

Compilation ≠ runtime compatibility. Test: startup, config loading, file ops, ext lib loading, process execution, threading, GUI behavior, shutdown/cleanup.

### 13.2 Platform-Specific Regression Tests

Known differences: case-sensitive filenames, Unicode paths, permissions, dynamic lib lookup, process arg quoting, DPI scaling, widgetset control behavior, filesystem access restrictions.

### 13.3 Environment Diversity

Different Linux distros, glibc versions, GUI lib versions, desktop environments, Windows versions, user privilege levels. **One Linux distro ≠ all Linux distros.**

## 14. Compatibility Checklist

**Source:** platform code isolated, conditional compilation limited/documented, paths constructed portably, casing consistent, encodings explicit, ext APIs correct ABI, locale-dependent controlled.

**Runtime:** file permissions handled, ext libs available, search paths valid, process creation/quoting correct, threading verified, timezone-aware time handling, resource cleanup every target.

**GUI/graphics:** actual widgetsets tested, DPI verified, native lib versions checked, rendering output compared where needed, main-thread requirements respected.

**Build/deployment:** compiler/target versions recorded, output dirs isolated, cross-compilation tools verified, runtime deps documented, deployment tested on clean target.

## 15. Source-Based Verification

Evidence hierarchy: (1) FPC RTL/FCL source for actual version → (2) Lazarus/LCL source → (3) OS API docs → (4) native lib headers/docs → (5) changelogs/issues → (6) reproducible tests on target.

For FPC: inspect platform-specific impl, don't assume shared interface = identical semantics. For native libs: verify compile-time declarations AND runtime versions. Distinguish documented guarantees from implementation details that may change.

## 16. Final Rule

Cross-platform reliable when: (1) shared logic independent of unnecessary OS details, (2) platform func isolated behind clear interfaces, (3) filesystem/encoding/locale/time assumptions explicit, (4) native API bindings match target ABI, (5) builds reproducible, (6) runtime deps known/deployable, (7) actual targets tested, (8) GUI/graphics backend diffs understood, (9) compatibility changes verified against relevant compiler/lib versions.

**Central rule: cross-platform compatibility = property of complete application and runtime environment, not merely source code.**
