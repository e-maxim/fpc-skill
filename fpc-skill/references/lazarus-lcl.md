# Lazarus IDE and LCL Reference

**Version:** 1.0
**Scope:** Lazarus IDE, LCL architecture, widgetsets, component design, form lifecycle, design-time integration, DPI scaling.

## 1. Purpose

This document defines engineering guidelines for developing applications using the Lazarus IDE and the Lazarus Component Library (LCL).

It covers:

- LCL architecture and widgetset abstraction.
- Component design and registration.
- Form design and component streaming.
- Event handling and message processing.
- Widgetset-specific behavior.
- Cross-platform GUI considerations.
- DPI scaling and rendering.
- Design-time and runtime integration.

The agent must distinguish between LCL concepts, widgetset-specific behavior, and IDE-specific features.

## 2. LCL Architecture

### 2.1. Widgetset abstraction

The LCL provides a unified API across multiple platforms and toolkits.

The widgetset is the abstraction layer that maps LCL calls to native toolkit calls.

Supported widgetsets include:

| Widgetset | Target platform |
|---|---|
| gtk2 | Linux, BSD (GTK 2.x) |
| gtk3 | Linux, BSD (GTK 3.x) |
| qt5 | Cross-platform (Qt 5) |
| qt6 | Cross-platform (Qt 6) |
| win32 | Windows (native Win32) |
| win64 | Windows (native Win64) |
| cocoa | macOS (Cocoa) |
| lclnone | Headless / console |

The same LCL code may behave differently depending on the widgetset.

Do not assume that LCL behavior is identical across widgetsets.

### 2.2. Component model

LCL components follow the `TComponent` ownership model.

Key concepts:

- **Owner** — controls component lifetime.
- **Parent** — controls visual containment and rendering.
- **Published properties** — visible at design time and serialized by streaming.
- **Events** — callback properties for notification.

Understand the difference between `Owner` and `Parent`.

`Owner` controls lifetime. `Parent` controls visual containment.

### 2.3. Component streaming

LCL uses a component streaming system for saving and loading form files.

Key concepts:

- Published properties are serialized automatically.
- `DefineProperties` can customize serialization for non-published fields.
- `ReadComponent` and `WriteComponent` control component-level streaming.
- Form files (`.lfm`) store serialized component data.

Changing a published property can affect existing form files.

Treat serialized component data as a compatibility contract.

## 3. Form Design

### 3.1. Form lifecycle

A form goes through the following lifecycle:

1. **Creation** — constructor call, component streaming loads state.
2. **Initialization** — `OnCreate` event.
3. **Display** — `OnShow`, `OnActivate`, `OnPaint`.
4. **Interaction** — user events, `On*` event handlers.
5. **Hiding** — `OnHide`, `OnDeactivate`.
6. **Destruction** — `OnDestroy`, destructor call.

Understand the lifecycle when placing initialization or cleanup code.

### 3.2. Form creation patterns

Common patterns:

- **Auto-created forms** — created automatically by the project.
- **Visible forms** — created and shown on demand.
- **Modal forms** — created, shown modally, destroyed after closing.

Auto-created forms are owned by the project.

Visible and modal forms are typically owned by the caller.

### 3.3. Form events

Key form events:

| Event | Timing |
|---|---|
| `OnCreate` | After component streaming, before display |
| `OnDestroy` | Before destruction, after hiding |
| `OnShow` | Before the form becomes visible |
| `OnHide` | After the form becomes hidden |
| `OnActivate` | When the form receives focus |
| `OnDeactivate` | When the form loses focus |
| `OnPaint` | When the form needs to be redrawn |
| `OnClose` | Before the form is closed |
| `OnCloseQuery` | Before `OnClose`, allows cancellation |

Place initialization code in `OnCreate`.

Place cleanup code in `OnDestroy`.

Do not place substantial logic in `OnPaint` — it is called frequently.

## 4. Component Design

### 4.1. Custom component structure

A custom LCL component typically includes:

- Published properties.
- Override methods for painting and behavior.
- Event handlers.
- Resource management.
- Design-time registration.

Example:

```pascal
type
  TCustomLabel = class(TCustomLabel)
  private
    FColor: TColor;
    procedure SetColor(AValue: TColor);
  protected
    procedure Paint; override;
  public
    constructor Create(AOwner: TComponent); override;
  published
    property Color: TColor read FColor write SetColor;
  end;
```

### 4.2. Published properties

Published properties are:

- Visible at design time.
- Serialized by component streaming.
- Available through RTTI.
- Editable in the Object Inspector.

Published properties should:

- Be stable and well-defined.
- Have appropriate default values.
- Have stored directives where appropriate.
- Support property editors where appropriate.

### 4.3. Properties with side effects

When a property setter has side effects (e.g., repaints the component):

- Avoid infinite recursion (check if the value actually changed).
- Avoid side effects during design-time loading.
- Use `Designing` or `csDesigning` to detect design-time context.

Example:

```pascal
procedure TMyComponent.SetColor(AValue: TColor);
begin
  if FColor <> AValue then
  begin
    FColor := AValue;
    if not (csDesigning in ComponentState) then
      Invalidate;
  end;
end;
```

### 4.4. Painting

Custom painting overrides `Paint`:

- Always call `inherited` when appropriate.
- Use `Canvas` for drawing operations.
- Avoid expensive operations in `Paint`.
- Use `Invalidate` to request repaint.
- Use `Repaint` to request immediate repaint.

Painting occurs in the client area unless overridden.

### 4.5. Event handling

Events are callback properties:

- Defined as procedural type fields.
- Assigned in form files or code.
- Invoked by the component.
- May be `nil` if not assigned.

Always check if an event handler is assigned before invoking:

```pascal
if Assigned(OnItemClick) then
  OnItemClick(Self, Index);
```

## 5. Design-Time Integration

### 5.1. Component registration

Components are registered at design time using:

```pascal
procedure Register;
begin
  RegisterComponents('MyComponents', [TMyComponent]);
end;
```

Registration is typically in a package unit.

### 5.2. Property editors

Property editors customize how properties are edited in the Object Inspector.

Register property editors:

```pascal
RegisterPropertyEditor(TypeInfo(TMySpecialType), nil, '', TMyPropertyEditor);
```

### 5.3. Component editors

Component editors provide design-time behavior for components:

- Double-click action.
- Design-time mouse handling.
- Design-time context menu.

### 5.4. Package architecture

LCL packages are separated into:

- **Runtime packages** — contain component implementations.
- **Design-time packages** — contain registration and design-time code.

Design-time packages depend on runtime packages.

Runtime packages should not depend on IDE-specific units.

## 6. Widgetset-Specific Behavior

### 6.1. GTK2

GTK2 widgetset characteristics:

- Native GTK 2.x rendering.
- Theme-dependent appearance.
- DPI handling may differ from Win32.
- Threading model follows GTK rules.

### 6.2. GTK3

GTK3 widgetset characteristics:

- Native GTK 3.x rendering.
- Modern theming and CSS support.
- Improved HiDPI support.
- Different event model from GTK2.

### 6.3. Win32/Win64

Win32/Win64 widgetset characteristics:

- Native Windows controls.
- Consistent appearance across themes.
- Well-documented behavior.
- Direct API access when needed.

### 6.4. Qt5/Qt6

Qt5/Qt6 widgetset characteristics:

- Cross-platform Qt rendering.
- Consistent appearance across platforms.
- Qt-specific theming.
- Qt threading model.

### 6.5. Cross-widgetset differences

Important differences between widgetsets:

| Aspect | Win32 | GTK2 | Qt5 |
|---|---|---|---|
| Threading | Windows threads | GTK main thread | Qt main thread |
| DPI | Per-monitor (newer Windows) | Screen DPI | Screen DPI |
| Fonts | GDI fonts | Pango fonts | Qt fonts |
| Rendering | GDI/Direct2D | Cairo | QPainter |

Do not assume identical behavior across widgetsets.

## 7. Threading in LCL Applications

### 7.1. Main thread ownership

LCL controls belong to the main thread.

Do not access LCL controls from worker threads directly.

Use:

- `TThread.Synchronize` — execute on the main thread, wait.
- `TThread.Queue` — execute on the main thread, do not wait.
- `TThread.Queue(nil, ...)` — queue to main thread without TThread reference.

### 7.2. Safe patterns for worker threads

Worker threads should:

- Communicate with the UI through `Synchronize` or `Queue`.
- Not access LCL controls directly.
- Not hold locks while calling `Synchronize` (deadlock risk).
- Check for termination before accessing the UI.

### 7.3. Deadlock prevention

Deadlocks can occur when:

- A thread holds a lock and calls `Synchronize`.
- The main thread is waiting for the lock.
- The main thread calls `Synchronize` while holding a lock the worker needs.

Avoid nested locks and `Synchronize` calls within locked sections.

## 8. DPI Scaling

### 8.1. DPI awareness

DPI handling varies by widgetset and platform:

- Win32/Win64 — per-monitor DPI awareness on Windows 8.1+.
- GTK3 — built-in HiDPI support.
- Qt5/Qt6 — built-in HiDPI support.
- GTK2 — limited HiDPI support.

### 8.2. Custom drawing and DPI

Custom drawing code must account for DPI:

- Use `Canvas.PixelsPerInch` or `Screen.PixelsPerInch`.
- Scale custom dimensions by DPI factor.
- Use vector graphics where possible.

### 8.3. DPI and images

Images should be available in multiple resolutions:

- 1x for standard DPI.
- 2x for HiDPI displays.
- Load the appropriate resolution based on the current DPI.

## 9. LCL and Cross-Platform Development

### 9.1. Platform-specific code

Use conditional compilation for platform-specific code:

```pascal
{$IFDEF WINDOWS}
  // Windows-specific code.
{$ENDIF}

{$IFDEF LINUX}
  // Linux-specific code.
{$ENDIF}
```

Avoid platform-specific code unless necessary.

### 9.2. File paths

File path handling varies by platform:

- Windows — backslash separators, drive letters.
- Linux — forward slash separators, no drive letters.
- LCL provides `FilePathSeparator` and `IncludeTrailingPathSeparator`.

Use LCL path utilities for cross-platform compatibility.

### 9.3. Line endings

Line endings vary by platform:

- Windows — CRLF.
- Linux — LF.
- macOS — CR (legacy) or LF (modern).

Use `LineEnding` for platform-appropriate line endings.

## 10. LCL Reference Checklist

### Component design

- [ ] Published properties are stable and well-defined.
- [ ] Property setters avoid infinite recursion.
- [ ] Design-time and runtime behavior are separated.
- [ ] Resource management is correct.
- [ ] Painting is efficient and correct.

### Form design

- [ ] Lifecycle events are used correctly.
- [ ] Auto-created and visible forms are distinguished.
- [ ] Modal forms are handled correctly.
- [ ] Form streaming compatibility is considered.

### Threading

- [ ] LCL controls are accessed only from the main thread.
- [ ] `Synchronize` and `Queue` are used correctly.
- [ ] Deadlock scenarios are avoided.

### Cross-platform

- [ ] Widgetset-specific behavior is considered.
- [ ] Platform-specific code is isolated.
- [ ] DPI scaling is handled where applicable.

## 11. Final Engineering Standard

LCL development is considered suitable when:

1. Components follow established LCL conventions.
2. Ownership and lifetime are correct.
3. Threading rules are respected.
4. Cross-platform behavior is considered.
5. Design-time and runtime concerns are separated.
6. Streaming compatibility is preserved.

The objective is not merely to create working GUI code.

The objective is to create maintainable, cross-platform, and reliable GUI components suitable for industrial use.
