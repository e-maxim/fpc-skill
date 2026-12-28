# Pascal Coding Standards (Borland Style)

**Version:** 1.0 | **Scope:** Free Pascal, Delphi, Lazarus — naming, formatting, code structure.

## 1. Formatting

- Auto-format before commit: `utils/configure_git_hooks.ps1`
- **Indentation:** 2 spaces (never tabs). **Line length:** max 120 chars.
- **Uses block:** one module per line, avoid explicit module references (except `SysUtils`, `Types`).
- **Variables:** one per line.
- **Compiler directives:** UPPERCASE, inline (except at line start), `{$IFDEF}` with `{$ELSE}`.

```pascal
uses
  SysUtils, Windows, Messages, Classes;

var
  I: Integer;
  LLine: string;
```

## 2. Naming

| Prefix | Entity | Example |
|---|---|---|
| `T` | Types | `TUserManager` |
| `F` | Fields | `FUserName` |
| `A` | Parameters | `AColor` |
| `L` | Locals | `LUserName` |
| `I, J, K` | Loop iterators | `I`, `J` |
| `I` | Interfaces | `IQuickSortItem` |
| `E` | Exceptions | `EInvalidOperation` |
| `P` | Pointers | `PByte` |
| `rs` | ResourceStrings | `rsErrorFileNotFound` |

**Rules:** PascalCase for variables/methods/classes. `lowercase` for reserved words. `UPPERCASE` for directives/constants. `rs` + `lowerCamelCase` for resourcestrings. **NEVER** use Hungarian notation.

**Constants:** use when value appears in multiple places, may change, is part of protocol, or improves self-documentation. Avoid when self-evident (`1000` for 1s) or used once.

```pascal
const
  MY_MAGIC_VALUE = 3.14;
  MAX_RETRIES = 3;

resourcestring
  rsErrorFileNotFound = 'File Not Found';
```

## 3. Event Handler Patterns

| Role | Convention | Example |
|---|---|---|
| Event property | `On` + PascalCase | `OnButtonClick` |
| Event field | `FOn` + PascalCase | `FOnButtonClick` |
| Event type | `TOn` + PascalCase + `Event` | `TButtonClickEvent` |
| Dispatcher | `Do` + PascalCase | `DoButtonClick` |

**Event properties MUST NOT have explicit getters/setters.** Use default accessor only.

```pascal
type
  TMyComponent = class
  private
    FOnButtonClick: TButtonClickEvent;
  public
    property OnButtonClick;          // default accessor only
    procedure DoButtonClick;         // dispatcher
  end;

procedure TMyComponent.DoButtonClick;
begin
  if Assigned(FOnButtonClick) then
    FOnButtonClick(Self);
end;
```

Dispatcher pattern for multi-subscriber events:

```pascal
procedure TComponent.DoButtonClick(const AParameter1, AParameter2: string);
begin
  if Assigned(FOnButtonClick) then
    FOnButtonClick(Self, AParameter1, AParameter2);
end;
```

## 4. Methods

- **Verb first:** `LoadSettings`, `CalculateTotalPrice`. **AVOID** `Get`/`Set` prefixes.
- **All parameters:** `const` (except standard event handlers). **AVOID** default parameter values.
- **Single return.** Prefer methods under 20 lines. Nesting: 2-3 levels max (use `Exit`, `Break`, `Continue`, `raise`).
- **No nested procedures/functions** — forbidden. Declutter enclosing scope, improve readability.
- **Pure functions:** same args = same result, no side effects. Use `inline` for performance-critical methods.
- **AVOID** class methods for utility functions.

```pascal
function Add(a, b: Integer): Integer; inline;
begin
  Result := a + b;
end;
```

## 5. DO / AVOID

**DO:**
- Use `Exit`, `Break`, `Continue`, `raise` to reduce nesting.
- `FreeAndNil` only when niling is justified.
- `Format` for concatenation with type conversion.
- Properties for public field access (private fields accessed directly).
- `resourcestring` for localized messages.
- Wrap custom changes in external code:

```pascal
//=== CUSTOM CHANGES ===========================================================
// {$IFDEF FPC}
//   {$DEFINE class_helper_present}
// {$ENDIF}
//==============================================================================
```

**AVOID:**
- `with..do` — forbidden (obscures scope).
- Nested procedures/functions — forbidden (declutter interface, improve readability).
- `Assert` in Release — use `raise Exception.Create`.
- Direct interface casting — use `as` or `Supports`.
- Class methods for utilities. Public fields — use properties.
- Compound assignment `x += 5` — breaks after auto-format to `x + = 5`. Use `x := x + 5`.
- `= True`/`= False` in conditions.
- Direct getter/setter calls (`GetSome`/`SetSome`) — use properties instead.
- Fields outside `private` section — declare all class fields in `private` only (except fields outside sections).

**Managed type operations:**
- **NEVER** `FillChar`/`Move` on records with managed fields — bypasses reference counting. Use ordinary assignment or `FillObject`.

## 6. Loops

```pascal
for I := 0 to High(Array) do              // arrays
for I := 0 to Pred(Collection.Count) do    // lists
for LItem in LCollection do                // for-in (read-only)
```

## 7. Strings & Casting

- **USE** `string.Empty` and `.IsEmpty` helper.
- **Classes/interfaces:** use `as` operator.
- **Interface checks:** use `Supports`.
- **Class checks:** use `is`.
- **Pointers/records:** direct cast only.

```pascal
LTest1 := LTest2 as ITestItem1;
if Supports(SomeObject, ISCSObject, InterfaceVar) then ...;
if Owner is TCustomPage then ...;
Result := PByte(APointer)^;
```

## 8. Conditions & Paths

- Single condition: no parentheses — `if Value = 123 then Exit;`
- Boolean: no `= True`/`= False` — `if Active and (Value = 123) then Exit;`
- Paths: store **without** trailing separators. Use forward slash `/` or `ConcatPaths`. **AVOID** `ExtractFilePath`.

## 9. Interface GUIDs

Always add GUID (Ctrl+Alt+G):

```pascal
IQuickSortItem = interface(IInterface)
  ['{FA99B0F3-34BE-4060-AB9A-75DD305786C8}']
  function GetName: string;
end;
```

## 10. Module Sorting

**Interface block:** uses → const → types → classes → non-class methods → global variables (alphabetical).
**Implementation block:** uses → const → resourcestring → types → internal classes → variables → non-class methods → interface class impl → implementation class impl (alphabetical).

## 11. Comments

- Comments only when behavior is non-obvious or describing a hack. Brief summary only.
- Code speaks for itself. Comments explain **why**, not **what**.
- Delete outdated comments and commented-out code (Git remembers).
- `// TODO:` for tech debt. **English only.**
- **AVOID** `<# Multi-line #>`. Use `//` single line or `// Inline` (avoid).

## 12. Quick Reference

| Concept | Rule | Example |
|---|---|---|
| Class/Type | `T` + PascalCase | `TUserManager` |
| Interface | `I` + PascalCase | `IQuickSortItem` |
| Exception | `E` + PascalCase | `EInvalidOperation` |
| Field | `F` + PascalCase | `FUserName` |
| Parameter | `A` + PascalCase | `AColor` |
| Local | `L` + PascalCase | `LUserName` |
| Constant | UPPER_CASE | `MAX_RETRIES` |
| ResourceString | `rs` + lowerCamelCase | `rsErrorFileNotFound` |
| Event property | `On` + PascalCase | `OnButtonClick` |
| Event field | `FOn` + PascalCase | `FOnButtonClick` |
| Event type | `TOn` + PascalCase + `Event` | `TButtonClickEvent` |
| Dispatcher | `Do` + PascalCase | `DoButtonClick` |
| Method name | Verb + noun | `LoadSettings` |
| Indentation | 2 spaces | (not tabs) |

## 13. Final Rule

**Follow existing project conventions.** This document is the baseline for Borland Style projects. When a project has established rules, they override this document. Inspect existing code first, match patterns, use this document only when project style is unclear.
