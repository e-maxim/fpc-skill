# Lazarus IDE and LCL Reference

**Version:** 1.0 | **Scope:** Lazarus IDE, LCL architecture, widgetsets, component design, form lifecycle, design-time integration, DPI scaling.

## 1. Purpose

Guidelines for Lazarus IDE and LCL development. Covers: LCL architecture/widgetset abstraction, component design/registration, form design/component streaming, event handling/message processing, widgetset-specific behavior, cross-platform GUI, DPI scaling, design-time/runtime integration.

Distinguish: LCL concepts, widgetset-specific behavior, IDE-specific features.

## 2. LCL Architecture

### 2.1 Widgetset Abstraction

LCL = unified API across platforms/toolkits. Widgetset = abstraction layer mapping LCL calls to native toolkit calls.

| Widgetset | Target |
|---|---|
| gtk2 | Linux/BSD (GTK 2.x) |
| gtk3 | Linux/BSD (GTK 3.x) |
| qt5 | Cross-platform (Qt 5) |
| qt6 | Cross-platform (Qt 6) |
| win32 | Windows (native Win32) |
| win64 | Windows (native Win64) |
| cocoa | macOS (Cocoa) |
| lclnone | Headless/console |

**Same LCL code may behave differently per widgetset. Don't assume identical behavior.**

### 2.2 Component Model

`TComponent` ownership model. Key concepts:

- **Owner** — controls lifetime.
- **Parent** — controls visual containment/rendering.
- **Published properties** — design-time visible, serialized by streaming.
- **Events** — callback properties.

**Owner ≠ Parent. Owner = lifetime, Parent = visual containment.**

### 2.3 Component Streaming

Published properties serialized automatically. `DefineProperties` customizes non-published serialization. `ReadComponent`/`WriteComponent` control component-level streaming. Form files (`.lfm`) store serialized data.

**Changing published property affects existing form files. Treat serialized data as compatibility contract.**

## 3. Form Design

### 3.1 Lifecycle

1. Creation — constructor, component streaming loads state.
2. Initialization — `OnCreate`.
3. Display — `OnShow`, `OnActivate`, `OnPaint`.
4. Interaction — user events, `On*` handlers.
5. Hiding — `OnHide`, `OnDeactivate`.
6. Destruction — `OnDestroy`, destructor.

Place init in `OnCreate`, cleanup in `OnDestroy`. **Don't put substantial logic in `OnPaint` — called frequently.**

### 3.2 Creation Patterns

- **Auto-created** — created by project, owned by project.
- **Visible** — created/shown on demand, owned by caller.
- **Modal** — created, shown modally, destroyed after closing.

### 3.3 Key Form Events

| Event | Timing |
|---|---|
| `OnCreate` | After streaming, before display |
| `OnDestroy` | Before destruction, after hiding |
| `OnShow` | Before form visible |
| `OnHide` | After form hidden |
| `OnActivate` | Form receives focus |
| `OnDeactivate` | Form loses focus |
| `OnPaint` | Form needs redraw |
| `OnClose` | Before form closed |
| `OnCloseQuery` | Before `OnClose`, allows cancel |

## 4. Component Design

### 4.1 Structure

Custom LCL component: published properties, override methods for paint/behavior, events, resource mgmt, design-time registration.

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

### 4.2 Published Properties

Design-time visible, serialized, RTTI available, Object Inspector editable. Should be: stable/well-defined, appropriate defaults, stored directives where needed, property editors where needed.

### 4.3 Properties with Side Effects

Avoid infinite recursion (check value changed), avoid design-time side effects, use `Designing`/`csDesigning`:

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

### 4.4 Painting

Override `Paint`, call `inherited` when appropriate, use Canvas, avoid expensive ops in Paint, use `Invalidate` to request, `Repaint` for immediate. Paints in client area unless overridden.

### 4.5 Events

Procedural type fields, assigned in form files or code, invoked by component, may be `nil`. **Always check Assigned before invoking:**

```pascal
if Assigned(OnItemClick) then
  OnItemClick(Self, Index);
```

## 5. Design-Time Integration

### 5.1 Registration

```pascal
procedure Register;
begin
  RegisterComponents('MyComponents', [TMyComponent]);
end;
```

In package unit.

### 5.2 Property/Component Editors

Property editors: `RegisterPropertyEditor(TypeInfo(TMySpecialType), nil, '', TMyPropertyEditor);`
Component editors: double-click action, design-time mouse handling, context menu.

### 5.3 Package Architecture

Runtime packages = component implementations. Design-time packages = registration/design-time code. Design-time depends on runtime. **Runtime should NOT depend on IDE-specific units.**

## 6. Widgetset-Specific Behavior

### 6.1 GTK2

Native GTK 2.x rendering, theme-dependent, DPI may differ from Win32, threading follows GTK rules.

### 6.2 GTK3

Native GTK 3.x, modern theming/CSS, improved HiDPI, different event model from GTK2.

### 6.3 Win32/Win64

Native Windows controls, consistent across themes, well-documented, direct API access.

### 6.4 Qt5/Qt6

Cross-platform Qt rendering, consistent appearance, Qt theming, Qt threading.

### 6.5 Cross-Widgetset Differences

| Aspect | Win32 | GTK2 | Qt5 |
|---|---|---|---|
| Threading | Windows threads | GTK main thread | Qt main thread |
| DPI | Per-monitor (newer Win) | Screen DPI | Screen DPI |
| Fonts | GDI fonts | Pango fonts | Qt fonts |
| Rendering | GDI/Direct2D | Cairo | QPainter |

**Don't assume identical behavior across widgetsets.**

## 7. Threading in LCL

### 7.1 Main Thread Ownership

LCL controls = main thread. **Don't access from workers directly.** Use: `TThread.Synchronize` (execute, wait), `TThread.Queue` (execute, don't wait), `TThread.Queue(nil, ...)` (queue without TThread ref).

### 7.2 Worker Thread Safety

Workers should: communicate via Synchronize/Queue, not access LCL directly, not hold locks while calling Synchronize (deadlock risk), check termination before UI access.

### 7.3 Deadlock Prevention

Deadlocks when: thread holds lock + calls Synchronize, main thread waits for lock, main thread calls Synchronize while holding lock worker needs. **Avoid nested locks and Synchronize within locked sections.**

## 8. DPI Scaling

### 8.1 Awareness

Varies by widgetset/platform: Win32/Win64 = per-monitor (Win 8.1+), GTK3 = built-in HiDPI, Qt5/6 = built-in HiDPI, GTK2 = limited HiDPI.

### 8.2 Custom Drawing

Account for DPI: `Canvas.PixelsPerInch` or `Screen.PixelsPerInch`, scale dims by DPI factor, vector graphics where possible.

### 8.3 Images

Multiple resolutions: 1x standard, 2x HiDPI. Load appropriate resolution per current DPI.

## 9. LCL and Cross-Platform

### 9.1 Platform-Specific Code

```pascal
{$IFDEF WINDOWS}
  // Windows-specific.
{$ENDIF}
{$IFDEF LINUX}
  // Linux-specific.
{$ENDIF}
```

Avoid unless necessary.

### 9.2 File Paths

Windows: backslash, drive letters. Linux: forward slash, no drive letters. LCL: `FilePathSeparator`, `IncludeTrailingPathSeparator`. **Use LCL path utilities.**

### 9.3 Line Endings

Windows: CRLF, Linux: LF, macOS: CR (legacy) / LF (modern). Use `LineEnding`.

## 10. Checklist

**Component design:** published properties stable/well-defined, setters avoid infinite recursion, design-time/runtime separated, resource mgmt correct, painting efficient/correct.

**Form design:** lifecycle events correct, auto-created/visible distinguished, modal handled correctly, streaming compatibility considered.

**Threading:** LCL controls only from main thread, Synchronize/Queue correct, deadlock scenarios avoided.

**Cross-platform:** widgetset behavior considered, platform code isolated, DPI scaling handled.

## 11. Final Standard

LCL development suitable when: (1) components follow LCL conventions, (2) ownership/lifetime correct, (3) threading rules respected, (4) cross-platform behavior considered, (5) design-time/runtime separated, (6) streaming compatibility preserved.

Objective: maintainable, cross-platform, reliable GUI components for industrial use — not just working GUI code.
