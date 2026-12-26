# Pascal Coding Standards (Borland Style)

**Version:** 1.0
**Scope:** Free Pascal, Delphi, Lazarus — Borland Style naming, formatting, code structure, and anti-patterns.

## 1. Purpose

This document defines the **Borland Style** coding standards for Free Pascal / Delphi / Lazarus projects.

It covers:

- Naming conventions with explicit prefixes (T, F, A, L, I, E, P, rs).
- Borland Style formatting (uses block, variables, keywords).
- Method design (verb-first, const params, 6-10 lines max).
- Event handler patterns (OnX, DoX dispatcher).
- Module structure and sorting.
- Anti-patterns and anti-rationalizations.

**Rule:** Always follow the existing project conventions. This document provides the baseline for projects that use Borland Style.

---

## 2. Formatting

### 2.1. Auto-formatting

- Run hooks before commit: `utils/configure_git_hooks.ps1`
- Use **Borland Style** — classic Delphi/Free Pascal standard.
- VS Code: Use Pascal formatter extension (manual trigger, not automatic).

### 2.2. Uses Block

One module per line:

```pascal
uses
  SysUtils,
  Windows,
  Messages,
  Classes;
```

- **Avoid** explicit module references (except `SysUtils`, `Types`).

### 2.3. Variable Declarations

One variable per line:

```pascal
var
  I: Integer;
  LLine: string;
  LKey: string;
```

### 2.4. Indentation and Line Length

- **Indentation:** 2 spaces (never tabs).
- **Line length:** Maximum 120 characters.

### 2.5. Compiler Directives

- Use **UPPERCASE**: `{$IFDEF DEBUG}`
- Use inline directives (except at line start).
- Use `{$IFDEF}` with `{$ELSE}` (invert condition if needed).

---

## 3. Naming Conventions

### 3.1. Prefixes

| Prefix | Entity | Example |
|---|---|---|
| `T` | Types, classes | `TUserManager`, `TDatabaseConnection` |
| `F` | Class fields | `FUserName`, `FDragPos` |
| `A` | Method parameters | `AColor`, `AUserName` |
| `L` | Local variables | `LUserName`, `LCounter` |
| `I, J, K` | Loop iterators (capital, no prefix) | `I`, `J` |
| `I` | Interfaces | `IQuickSortItem` |
| `E` | Exceptions | `EInvalidOperation` |
| `P` | Pointers | `PByte` |
| `rs` | ResourceStrings | `rsErrorFileNotFound` |

### 3.2. General Rules

- **PascalCase**: Variables, methods, classes, types.
- **lowercase**: Reserved words (`procedure`, `function`, `var`, `uses`).
- **UPPERCASE**: Compiler directives (`{$IFDEF DEBUG}`).
- **UPPER_CASE_WITH_UNDERSCORES**: Regular constants.
- **AVOID**: Names matching reserved words.
- **NEVER use Hungarian notation** (e.g., `strName`, `nCount`). Pascal types already convey type information.

### 3.3. Constants

```pascal
const
  MY_MAGIC_VALUE = 3.14;
  MAX_RETRIES = 3;
```

- Use constants when value is used in multiple places, may change over time, is part of a protocol/format, or improves self-documentation.
- Avoid constants when value is self-evident (`1000` for 1 second), used once, or less clear than literal.

### 3.4. ResourceStrings

```pascal
resourcestring
  rsErrorFileNotFound = 'File Not Found';
  rsAppTitle = 'My Application';
```

- `rs` prefix + `lowerCamelCase`.

---

## 4. Event Handler Patterns

### 4.1. Naming Rules

**Event property names** — always `On` + PascalCase action:

| Role | Convention | Example |
|---|---|---|
| Event property (external) | `On` + PascalCase | `OnButtonClick`, `OnBasketLoaded` |
| Event field (internal) | `FOn` + PascalCase | `FOnButtonClick`, `FOnBasketLoaded` |
| Event type | `TOn` + PascalCase + `Event` (without `On`!) | `TButtonClickEvent`, `TBasketLoadedEvent` |
| Dispatcher | `Do` + PascalCase | `DoButtonClick`, `DoBasketLoaded` |

**Dispatcher names** — always start with `Do` followed by PascalCase action.
**Event property names** — always start with `On` followed by PascalCase action.

### 4.2. Getter/Setter Rule for Events

**Event properties are NOT allowed to have explicit getters or setters.**

Event properties must use the default accessor (no `read`/`write` in the property declaration). The internal state is managed exclusively through:

- Private event field (`FOnX`) — stores the event handler reference.
- Dispatcher method (`DoX`) — invokes the event handler.

```pascal
type
  TMyComponent = class
  private
    FOnButtonClick: TButtonClickEvent;
    // NO FOnButtonClick setter — do NOT write:
    // property OnButtonClick: TButtonClickEvent read FOnButtonClick write FOnButtonClick;
    // The default accessor is used automatically.

  public
    // Event property — NO explicit getter/setter
    property OnButtonClick;

    // Dispatcher — the ONLY way to trigger the event
    procedure DoButtonClick;
  end;

procedure TMyComponent.DoButtonClick;
begin
  if Assigned(FOnButtonClick) then
    FOnButtonClick(Self);
end;
```

**Why:** Explicit getters/setters on event properties allow external code to replace the event handler directly, bypassing the dispatcher. This breaks the event invocation pattern and can cause issues with multiple subscribers.

### 4.3. Dispatcher Pattern

```pascal
procedure TComponentName.DoButtonClick(const AParameter1, AParameter2: string);
begin
  if Assigned(FOnButtonClick) then
    FOnButtonClick(Self, AParameter1, AParameter2);
end;
```

- Use dispatcher (`DoX`) for events that may have multiple subscribers.
- Connect event handlers via properties, not in constructor.

---

## 5. Methods

### 5.1. Declaration

- **Verb first**: `LoadSettings`, `CalculateTotalPrice`.
- **AVOID** `Get`/`Set` prefixes (reserved for property accessors).
- **All parameters**: `const` (except standard event handlers).
- **AVOID** default parameter values.
- **Single return**: Function returns only one value.

### 5.2. Best Practices

- **Size**: Prefer methods under 20 lines. Split if scrolling is needed. This is a guideline, not a strict limit — complex algorithms may legitimately be longer.
- **Nesting**: 2-3 levels max. Use `Exit`, `Break`, `Continue`, `raise` to reduce nesting.
- **Pure functions**: Same arguments = same result, no side effects.
- **Inline**: For performance-critical methods.

```pascal
function Add(a, b: Integer): Integer; inline;
begin
  Result := a + b;
end;
```

- **AVOID** class methods (`class procedure`, `class function`) for utility functions.

---

## 6. Code Principles

### 6.1. DO

- Use `Exit`, `Break`, `Continue`, `raise` to reduce nesting.
- Use `FreeAndNil` only when niling is justified.
- Use `with..do` **NEVER**.
- Use `Format` for concatenation with type conversion.
- Use properties for public field access (private fields accessed directly).
- Use `resourcestring` for localized messages.
- Wrap custom changes in external code:

```pascal
//=== CUSTOM CHANGES ===========================================================
// {$IFDEF FPC}
//   {$DEFINE class_helper_present}
// {$ENDIF}
//==============================================================================
```

### 6.2. AVOID

- Explicit module references (except `SysUtils`, `Types`).
- `Assert` in Release (use `raise Exception.Create`).
- Direct interface casting (use `as` operator).
- Class methods for utility functions.
- Public fields (use properties).

### 6.3. Anti-Rationalizations

The following thoughts are **incorrect** and must be ignored:

- "I'll improve the adjacent code or formatting while I'm here" — Match existing style, even if you'd do it differently.
- "I can use `with..do` to make the code shorter" — `with..do` is forbidden.
- "I'll add `Assert` for validation even in Release builds" — Use `raise Exception.Create`.

---

## 7. Loops

### 7.1. Array Iteration

```pascal
for I := 0 to High(Array) do
```

### 7.2. String Iteration

```pascal
for I := 1 to Length(String) do
```

### 7.3. List/Collection Iteration

```pascal
for I := 0 to Pred(Collection.Count) do
```

### 7.4. For-In (read-only)

```pascal
for LItem in LCollection do
```

---

## 8. Strings

- **USE** `string.Empty` instead of `''`.
- **USE** `.IsEmpty` helper for checks.

```pascal
LExampleString := string.Empty;
if LExampleString.IsEmpty then
  WriteLn('String is empty');
```

---

## 9. Compound Assignment

- **AVOID** `x += 5` (breaks after auto-format to `x + = 5`).
- **USE** `x := x + 5`.

---

## 10. Type Casting

### 10.1. Classes and Interfaces

- **USE** `as` operator.

```pascal
LTest1 := LTest2 as ITestItem1;
LBase := LTest1 as ITestBase;
```

### 10.2. Interface Checks

- **USE** `Supports`.

```pascal
if Supports(SomeObject, ISCSObject, InterfaceVar) then
  Result := InterfaceVar as ISCSObject;
```

### 10.3. Class Checks

- **USE** `is`.

```pascal
if Owner is TCustomPage then
  FormOnCreate := (Owner as TCustomPage).OnCreate;
```

### 10.4. Pointers and Records

- **USE** direct cast only for pointers/records/simple types.

```pascal
Result := PByte(APointer)^;
```

---

## 11. Conditions

### 11.1. Single Condition

No parentheses:

```pascal
if Value = 123 then
  Exit;
```

### 11.2. Boolean Expressions

No `= True`/`= False`:

```pascal
if Active and (Value = 123) then
  Exit;
if not Assigned(tvLayers.Selected) then
  Exit;
```

---

## 12. Paths

- Store paths **without** trailing separators.
- Never store empty paths (resolve to app directory).
- Use `Directory` in names: `SomeDirectoryPath`, `SomeFilePath`.
- Use forward slash `/` or `ConcatPaths`.
- **AVOID** `ExtractFilePath` (relies on trailing separator).

---

## 13. Interface GUIDs

Always add GUID for interfaces (Ctrl+Alt+G):

```pascal
IQuickSortItem = interface(IInterface)
  ['{FA99B0F3-34BE-4060-AB9A-75DD305786C8}']
  function GetName: string;
end;
```

---

## 14. Module Sorting

### 14.1. Interface Block

1. `uses` — one per line
2. `const` — alphabetical
3. `types` — alphabetical
4. `classes` — with published properties last
5. `non-class methods` — alphabetical
6. `global variables` — alphabetical (avoid)

### 14.2. Implementation Block

1. `uses` — one per line
2. `const` — alphabetical
3. `resourcestring`
4. `types` — alphabetical
5. `internal classes`
6. `variables` — alphabetical
7. `non-class methods` — alphabetical
8. `interface class implementations`
9. `implementation class implementations`

---

## 15. Comments

### 15.1. Policy

- Code should speak for itself.
- Comments explain **why**, not **what**.
- Delete outdated comments.
- Delete commented-out code (Git remembers).
- Use `// TODO:` for tech debt (but prefer Kaiten cards).
- **English only** for comments.

### 15.2. Format

```pascal
// Single line comment
param()  // Inline (avoid)
```

- **AVOID**: `<# Multi-line #>`

---

## 16. Anti-Patterns

### 16.1. Forbidden Patterns

| Anti-Pattern | Why | Correct Approach |
|---|---|---|
| `with..do` | Obscures variable scope, breaks Borland Style | Use explicit qualified names |
| `Assert` in Release | Crashes production code | Use `raise Exception.Create` |
| `x += 5` | Breaks after auto-format | `x := x + 5` |
| `= True`/`= False` in conditions | Redundant | `if Condition then` |
| Direct interface cast | Unsafe | Use `as` or `Supports` |
| Class methods for utilities | Unnecessary abstraction | Regular functions |
| Public fields | Breaks encapsulation | Use properties |
| Default parameter values | Inconsistent across compilers | Avoid entirely |
| Event property with getter/setter | Bypasses dispatcher, breaks event pattern | Use default accessor only |

### 16.2. Managed Type Operations

| Anti-Pattern | Why | Correct Approach |
|---|---|---|
| `FillChar` on managed records | Bypasses reference counting | Use ordinary assignment or `FillObject` |
| `Move` on records with managed fields | Bypasses initialization/finalization | Use ordinary assignment |

---

## 17. Quick Reference Table

| Concept | Rule | Example |
|---|---|---|
| Class/Type | `T` + PascalCase | `TUserManager` |
| Interface | `I` + PascalCase | `IQuickSortItem` |
| Exception | `E` + PascalCase | `EInvalidOperation` |
| Pointer | `P` + PascalCase | `PByte` |
| Class field | `F` + PascalCase | `FUserName` |
| Method parameter | `A` + PascalCase | `AColor` |
| Local variable | `L` + PascalCase | `LUserName` |
| Loop iterator | Capital `I, J, K` | `I`, `J` |
| Constant | UPPER_CASE_WITH_UNDERSCORES | `MAX_RETRIES` |
| ResourceString | `rs` + lowerCamelCase | `rsErrorFileNotFound` |
| Event property | `On` + PascalCase | `OnButtonClick` |
| Event field | `FOn` + PascalCase | `FOnButtonClick` |
| Event type | `TOn` + PascalCase + `Event` | `TButtonClickEvent` |
| Event dispatcher | `Do` + PascalCase | `DoButtonClick` |
| Event getter/setter | **FORBIDDEN** | Use default accessor only |
| Method name | Verb + noun | `LoadSettings` |
| Unit name | PascalCase | `DataProcessor` |
| Indentation | 2 spaces | (not tabs) |
| Comments | English only | `// Single line` |

---

## 18. Verification / Exit Criteria

- Naming conventions match project patterns (prefixes, PascalCase).
- Uses block formatting applied (one module per line).
- Variable declarations match style (one per line).
- Borland Style formatting applied.
- Forbidden patterns avoided (`with..do`, `Assert` in Release).
- Interface GUIDs are present.
- Constant usage is self-documenting and appropriate.

---

## 19. Final Rule

**Follow the existing project conventions.** This document provides the baseline for projects that use Borland Style.

When a project has established style rules, they override this document. The goal is consistency within a project, not adherence to a universal standard.

The agent must:
1. Inspect existing code in the project before applying any style rule.
2. Match the existing project's naming, formatting, and structure patterns.
3. Only use this document as a reference when the project style is unclear or absent.
