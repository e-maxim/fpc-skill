# Cross-Platform Development

**Version:** 1.0  
**Scope:** Free Pascal, Windows, Linux, Lazarus, RTL/FCL, native libraries and platform-specific APIs.

## 1. Purpose

This document defines engineering practices for developing and maintaining cross-platform applications using Free Pascal.

The primary goals are:

- Maintain consistent application behavior across operating systems.
- Minimize platform-dependent code.
- Isolate operating-system-specific functionality.
- Ensure reproducible builds for different targets.
- Avoid assumptions about filesystem, encoding, process, and threading behavior.
- Verify runtime compatibility rather than relying exclusively on successful compilation.

The engineering agent must distinguish between source compatibility, binary compatibility, and behavioral compatibility.

## 2. Core Principles

### 2.1. Portability by design

Prefer portable RTL/FCL functionality when it provides the required behavior.

Use platform-specific APIs only when:

- The functionality is unavailable through portable interfaces.
- Native APIs provide a necessary capability.
- Performance requirements justify platform-specific implementation.
- Integration with the operating system requires native functionality.

Keep platform-specific code isolated behind narrow interfaces.

### 2.2. Explicit platform assumptions

Never assume that Windows and Linux behave identically.

Consider differences in:

- Filesystem semantics.
- File permissions.
- Path separators.
- Filename case sensitivity.
- Shared libraries.
- Process creation.
- Signals and termination.
- Threading.
- Time and locale.
- Character encoding.
- GUI backends.
- Dynamic linking.
- Environment variables.

A successful compilation does not prove runtime compatibility.

### 2.3. Target-aware implementation

Always distinguish between:

- Host operating system — where the compiler or build process runs.
- Target operating system — where the resulting executable runs.
- Target CPU architecture.
- Target ABI.
- Available runtime libraries.

Do not infer the target platform solely from the machine performing the build.

## 3. Conditional Compilation

### 3.1. Platform directives

Free Pascal supports conditional compilation using predefined symbols and compiler directives.

Typical platform symbols include:

```pascal
{$IFDEF MSWINDOWS}
  // Windows implementation.
{$ENDIF}

{$IFDEF UNIX}
  // Unix-like implementation.
{$ENDIF}

{$IFDEF LINUX}
  // Linux implementation.
{$ENDIF}
```

Other useful conditions include:

```pascal
{$IFDEF CPUX86_64}
  // x86-64 implementation.
{$ENDIF}

{$IFDEF CPUAARCH64}
  // ARM64 implementation.
{$ENDIF}
```

Verify the exact predefined symbols for the target compiler version.

Do not confuse operating-system symbols with CPU architecture symbols.

### 3.2. Keep conditional compilation localized

Avoid scattering platform checks throughout business logic.

Prefer:

```pascal
type
  TPlatformService = class
  public
    procedure Initialize;
    procedure Execute;
  end;
```

with platform-specific implementations selected in a limited number of units.

For example:

```text
Platform/
    PlatformService.pas
    PlatformService.Windows.pas
    PlatformService.Linux.pas
```

The exact organization depends on the project's build system.

### 3.3. Avoid excessive conditional branches

A unit containing many nested `IFDEF` blocks becomes difficult to understand and maintain.

When platform implementations differ significantly, separate them into different units or classes.

Keep shared algorithms independent of platform-specific details.

### 3.4. Compiler-version conditions

Operating-system conditions and compiler-version conditions solve different problems.

Use compiler-version checks only when a genuine compatibility difference exists.

Document why a version-specific branch is required and when it can be removed.

Avoid accumulating obsolete compatibility branches without verification.

## 4. Filesystem and Paths

### 4.1. Path construction

Never assume that a path separator is always `/` or `\`.

Use RTL path utilities where possible:

- `IncludeTrailingPathDelimiter`
- `ExcludeTrailingPathDelimiter`
- `ExtractFilePath`
- `ExtractFileName`
- `ExpandFileName`
- `ExtractFileDir`
- `GetCurrentDir`
- `SetCurrentDir`

Use `PathDelim` when direct separator handling is genuinely necessary.

Prefer constructing paths from components rather than concatenating hardcoded separators.

### 4.2. Case sensitivity

Windows filesystems are commonly case-insensitive, while Linux filesystems are commonly case-sensitive.

These paths may refer to different files on Linux:

```text
Data/Config.ini
data/config.ini
```

Check:

- Unit filenames.
- Resource filenames.
- Configuration references.
- Dynamically loaded libraries.
- Asset directories.
- Generated files.

Use consistent casing throughout the project.

### 4.3. File permissions

Do not assume that a successfully created file is executable or accessible to every user.

Linux distinguishes file permissions and ownership.

Consider:

- Read, write, and execute permissions.
- Directory traversal permissions.
- User and group ownership.
- Application execution under restricted accounts.
- Read-only installation directories.

Avoid assuming that the application can write configuration files beside its executable.

### 4.4. Symbolic links

Linux supports symbolic links and filesystem paths that may resolve to different locations than their textual representation suggests.

When application behavior depends on the actual executable location, distinguish between:

- The path used to launch the executable.
- The resolved executable path.
- The current working directory.

Do not use the current working directory as a substitute for the executable directory.

## 5. Strings and Character Encoding

### 5.1. Encoding must be explicit

Cross-platform code must not depend on implicit system codepages.

Free Pascal string behavior depends on the string type, compiler configuration, and relevant RTL operations.

Important types include:

- `ShortString`
- `AnsiString`
- `UTF8String`
- `UnicodeString`
- `WideString`
- `RawByteString`

Do not treat all string types as interchangeable.

### 5.2. UTF-8

UTF-8 is a practical encoding for cross-platform text storage and communication.

However, `string` is not automatically equivalent to UTF-8 in every FPC configuration and API context.

For each external boundary, define the expected encoding:

- Configuration files.
- Network protocols.
- Database interfaces.
- Filesystem APIs.
- GUI libraries.
- External process arguments.
- Logs.

Convert explicitly when crossing encoding boundaries.

### 5.3. Character count versus byte count

For UTF-8 strings, byte length and character count are different.

Do not assume:

```pascal
Length(S)
```

returns the number of Unicode characters.

It returns the string length according to the underlying string representation.

Be especially careful when passing string lengths to APIs expecting byte counts or character counts.

### 5.4. PChar and external APIs

`PChar` is not a universal encoding contract.

When calling external libraries, verify:

- Expected character encoding.
- Expected pointer type.
- Whether strings are null-terminated.
- Whether the API retains the pointer after returning.
- Whether the API modifies the supplied buffer.
- Whether the API expects byte length or character length.

Use the appropriate conversion and pointer type.

Do not pass a temporary converted string to an API that retains the pointer beyond the call.

### 5.5. Files and text streams

Text files may differ in:

- Encoding.
- Byte order mark.
- Line endings.
- Locale-dependent formatting.

Use explicit encoding and formatting rules for persistent data and network protocols.

Do not rely on the current locale for machine-readable numeric formats.

## 6. Operating-System APIs

### 6.1. Separate native APIs from business logic

Windows and Linux expose different native interfaces.

Examples:

- Windows API.
- POSIX APIs.
- Linux-specific system calls.
- Process and service management.
- System information.
- Device access.

Wrap these operations in platform-specific service implementations.

Business logic should depend on the required behavior, not on the native API used to implement it.

### 6.2. Native type compatibility

When using external APIs, verify:

- Integer widths.
- Pointer widths.
- Structure alignment.
- Calling conventions.
- Record packing.
- Boolean representation.
- Signedness.
- Handle types.

Do not assume that a Pascal declaration copied from another platform is binary-compatible.

For external records, use the exact ABI layout required by the API.

### 6.3. Calling conventions

External functions may use different calling conventions.

Verify declarations against the actual library headers or official API documentation.

Incorrect calling conventions can cause stack corruption or crashes, even when the code compiles.

### 6.4. External library bindings

When importing functions from shared libraries, verify:

- Library name on each platform.
- Symbol availability.
- Function signature.
- Calling convention.
- Required library version.
- Runtime search paths.
- Dependency chain.

Keep platform-specific library declarations separate where necessary.

## 7. Dynamic Libraries and Linking

### 7.1. Library naming

Dynamic library naming differs across platforms.

Typical examples:

| Platform | Library format |
|---|---|
| Windows | `.dll` |
| Linux | `.so` |
| macOS | `.dylib` |

Do not hardcode a library filename in shared application logic.

Use platform-specific configuration or a platform service.

### 7.2. Runtime loading

When using `Dynlibs` or native loading APIs, handle failures explicitly.

Consider:

- Library not found.
- Missing exported symbol.
- Incompatible library version.
- Missing transitive dependency.
- Incorrect architecture.
- Incorrect search path.
- Insufficient permissions.

A library may exist but still fail to load because one of its dependencies is unavailable.

Log the actual loading error when the platform API provides it.

### 7.3. ABI compatibility

A shared library interface is a binary contract.

Verify:

- Exported symbol names.
- Calling conventions.
- Parameter sizes.
- Structure layout.
- Memory ownership.
- Allocation and deallocation rules.
- Exception boundaries.

Avoid passing complex managed Pascal types across a binary interface unless both sides explicitly support the same ABI and ownership semantics.

Prefer stable C-compatible interfaces for interoperability.

### 7.4. Deployment dependencies

A successful build does not guarantee that the target machine contains all required runtime libraries.

Check:

- FPC runtime dependencies.
- External shared libraries.
- GUI toolkit dependencies.
- C runtime dependencies.
- Required library versions.
- Runtime search paths.

On Linux, tools such as `ldd` can help inspect dynamic dependencies. Do not treat its output as a complete security or deployment validation.

On Windows, use an appropriate dependency inspection tool.

## 8. Process Management

### 8.1. Executable invocation

Process creation differs between operating systems.

Use portable process APIs when possible, but verify their behavior for the selected FPC version.

Consider:

- Executable lookup.
- Argument quoting.
- Working directory.
- Environment variables.
- Standard input/output/error.
- Exit codes.
- Process termination.
- Child process lifetime.

### 8.2. Argument quoting

Do not build command lines by blindly concatenating strings.

Windows and Unix-like systems use different argument parsing rules.

Prefer APIs that accept executable names and argument lists separately.

If a raw command line is required, implement quoting according to the target platform's actual process creation rules.

### 8.3. Environment variables

Environment variable names and conventions may differ.

Examples include:

- `PATH`
- `HOME`
- `USERPROFILE`
- `TEMP`
- `TMP`

Do not assume that every variable exists.

Use platform-appropriate directory discovery functions when possible.

### 8.4. Process termination

Do not assume that terminating a process has identical consequences across platforms.

Consider:

- Child processes.
- Open file descriptors and handles.
- Temporary files.
- Buffered output.
- External resources.
- Graceful shutdown behavior.

Prefer cooperative shutdown when the application controls the child process.

## 9. Time, Locale, and Numeric Formatting

### 9.1. Time zones

Do not assume that system time is UTC or that the system timezone is fixed.

Distinguish between:

- UTC.
- Local time.
- Monotonic time.
- Timezone-aware timestamps.

Use UTC for interoperable timestamps and persistent event records where appropriate.

Use monotonic clocks for measuring elapsed time.

Do not calculate durations by subtracting local wall-clock timestamps when clock adjustments can occur.

### 9.2. Locale

Formatting can differ based on locale.

Examples:

```text
1.25
1,25
```

Do not use locale-dependent formatting for machine-readable protocols or configuration values unless the format explicitly requires it.

Define invariant formatting for:

- Floating-point values.
- Dates.
- Decimal separators.
- Thousands separators.
- Boolean values.

### 9.3. Daylight saving time

Local time can be ambiguous or nonexistent around daylight-saving transitions.

Do not use local timestamps as unique event identifiers.

When scheduling or logging time-sensitive operations, define the intended timezone and ambiguity policy.

## 10. Threading and Synchronization

### 10.1. Portable synchronization

Prefer FPC synchronization abstractions when their behavior meets the requirements.

Avoid introducing native synchronization APIs into shared code unnecessarily.

Verify platform-specific implementation details when correctness depends on them.

### 10.2. Memory and atomic operations

Do not assume that hardware or compiler behavior is identical across architectures.

For atomic operations, verify the supported types, alignment requirements, and memory-ordering guarantees.

Avoid relying on unsynchronized reads and writes simply because they appear to work on one CPU architecture.

### 10.3. Thread lifecycle

Thread shutdown must work consistently across platforms.

Test:

- Worker startup.
- Cancellation.
- Blocking operations.
- Event signaling.
- Waiting for completion.
- Resource destruction.

Never assume that thread scheduling or timing will be the same on Windows and Linux.

## 11. GUI and Graphics Backends

### 11.1. Separate rendering logic from backend implementation

Cross-platform graphics applications should distinguish:

- Rendering algorithms.
- Coordinate transformations.
- Text layout.
- Rasterization.
- Window-system integration.
- Native resource management.

Avoid embedding assumptions about a specific GUI backend into general rendering code.

### 11.2. Lazarus widgetsets

Lazarus LCL supports multiple widgetsets, including:

- GTK2.
- GTK3.
- Qt.
- Win32/Win64.
- Other supported platform backends.

Widgetset behavior is not necessarily identical.

Differences may include:

- Control geometry.
- Z-order.
- Focus handling.
- DPI scaling.
- Event delivery.
- Native painting.
- Font rendering.
- Window management.

Test the actual widgetset used in production.

Do not assume that a fix verified under Win32 automatically solves the equivalent GTK2 or GTK3 problem.

### 11.3. DPI and scaling

DPI behavior can differ between operating systems and widgetsets.

Distinguish between:

- Logical coordinates.
- Physical pixels.
- Device-independent units.
- Application scaling.
- Operating-system scaling.

Do not hardcode 96 DPI as a universal runtime assumption.

Ensure that coordinate transformations and bitmap dimensions use a consistent scaling model.

### 11.4. Native graphics libraries

When using Cairo, Pango, OpenGL, or other native libraries, verify:

- Library version.
- API availability.
- Data structure layout.
- Coordinate conventions.
- Resource lifetime.
- Thread-safety requirements.
- Rendering behavior.

Rendering output may differ even when the same high-level algorithm is used.

For pixel-sensitive applications, compare actual output on every supported backend.

## 12. Build Systems and Cross-Compilation

### 12.1. Reproducible builds

A cross-platform build should explicitly define:

- Compiler version.
- Target CPU.
- Target operating system.
- Compiler mode.
- Build mode.
- Optimization settings.
- Required packages.
- External library dependencies.
- Output directories.

Avoid relying on undocumented compiler defaults or local machine configuration.

### 12.2. Cross-compilation

Cross-compilation requires a compatible toolchain and target dependencies.

Verify:

- Compiler target support.
- Target assembler.
- Target linker.
- Resource compiler.
- Target libraries.
- Target headers where applicable.
- Package and unit compatibility.

A compiler executable capable of generating target code does not necessarily mean that the entire build environment is configured correctly.

### 12.3. Isolate build outputs

Do not mix outputs from different targets or configurations.

Prefer a directory layout such as:

```text
build/
    debug/
        win64/
        linux64/
    release/
        win64/
        linux64/
    memorycheck/
        win64/
        linux64/
```

Separate unit output directories are important because PPU files and compiled objects depend on compiler version, target, and relevant compilation options.

### 12.4. Build configuration

Keep target-specific compiler options explicit.

Examples include:

- `-T` target operating system.
- `-P` target processor.
- `-Fu` unit search paths.
- `-Fi` include search paths.
- `-FE` executable output directory.
- `-FU` unit output directory.

Verify the exact option behavior for the installed FPC version.

Do not assume that Lazarus IDE configuration and direct `fpc` command-line builds use identical settings.

### 12.5. Resource compilation

Resource compilation may require different tools on different platforms.

For Windows cross-compilation, verify the correct resource compiler and target architecture.

Do not assume that a host resource compiler produces resources compatible with the target executable.

## 13. Testing Strategy

### 13.1. Test on actual targets

Compilation for multiple platforms is necessary but insufficient.

Run tests on actual target environments whenever possible.

At minimum, test:

- Application startup.
- Configuration loading.
- File operations.
- External library loading.
- Process execution.
- Threading.
- GUI behavior.
- Shutdown and cleanup.

### 13.2. Platform-specific regression tests

Maintain tests for known platform differences.

Examples:

- Case-sensitive filename handling.
- Unicode paths.
- Permissions.
- Dynamic library lookup.
- Process argument quoting.
- DPI scaling.
- Widgetset-specific control behavior.
- Filesystem access restrictions.

### 13.3. Environment diversity

Test in more than one environment when the application supports multiple distributions or runtime configurations.

Consider:

- Different Linux distributions.
- Different glibc versions.
- Different GUI library versions.
- Different desktop environments.
- Different Windows versions.
- Different user privilege levels.

A successful test on one Linux distribution does not prove compatibility with every Linux distribution.

## 14. Platform Compatibility Checklist

### Source code

- [ ] Platform-specific code is isolated.
- [ ] Conditional compilation is limited and documented.
- [ ] Filesystem paths are constructed portably.
- [ ] Filename casing is consistent.
- [ ] String encodings are explicit.
- [ ] External APIs use correct ABI declarations.
- [ ] Locale-dependent behavior is controlled.

### Runtime

- [ ] File permissions are handled correctly.
- [ ] External libraries are available.
- [ ] Runtime search paths are valid.
- [ ] Process creation and quoting are correct.
- [ ] Threading behavior is verified.
- [ ] Time handling is timezone-aware where required.
- [ ] Resource cleanup works on every target.

### GUI and graphics

- [ ] Actual widgetsets are tested.
- [ ] DPI behavior is verified.
- [ ] Native library versions are checked.
- [ ] Rendering output is compared where necessary.
- [ ] Main-thread requirements are respected.

### Build and deployment

- [ ] Compiler and target versions are recorded.
- [ ] Output directories are isolated.
- [ ] Cross-compilation tools are verified.
- [ ] Runtime dependencies are documented.
- [ ] Deployment is tested on a clean target environment.

## 15. Source-Based Verification

When investigating platform-dependent behavior, use the following evidence hierarchy:

1. FPC RTL/FCL source for the actual compiler version.
2. Lazarus/LCL source for the actual Lazarus version.
3. Official operating-system API documentation.
4. Native library headers and documentation.
5. Official changelogs and issue trackers.
6. Reproducible tests on the target environment.

For FPC-specific behavior, inspect the relevant platform-specific implementation rather than assuming that a shared interface has identical semantics on every operating system.

For native libraries, verify both compile-time declarations and runtime library versions.

Distinguish documented API guarantees from implementation details that may change between releases.

## 16. Final Engineering Standard

A cross-platform implementation is considered reliable when:

1. Shared application logic is independent of unnecessary OS-specific details.
2. Platform-dependent functionality is isolated behind clear interfaces.
3. Filesystem, encoding, locale, and time assumptions are explicit.
4. Native API bindings match the target ABI.
5. Build configurations are reproducible.
6. Runtime dependencies are known and deployable.
7. Actual target environments have been tested.
8. Differences in GUI and graphics backends are understood.
9. Compatibility changes are verified against the relevant compiler and library versions.

**The central rule: cross-platform compatibility is a property of the complete application and its runtime environment, not merely of its source code.**
