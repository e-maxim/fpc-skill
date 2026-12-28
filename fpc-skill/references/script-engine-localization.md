# Pascal Script Engine & Localization

**Version:** 1.0
**Scope:** Free Pascal — Pascal Script (TPascalScript/ROPS) registration and GNU GetText/dxgettext localization.

## 1. Pascal Script Engine

### Registration Methods
1. **Plugins**: Not used directly
2. **Separate modules**: `uPSC_*` (compiler), `uPSR_*` (runtime)
3. **Combined modules**: Single method for both (preferred)

### Registration Order
1. Compiler first (`Comp`)
2. Runtime second (`RuntimeImporter`)

### Adding Types
```pascal
LPascalScript.Comp.AddTypeS('TCaption', 'string').ExportName := True;
LPascalScript.Comp.AddTypeS('TControlButtonStyle', '(sText, sFrame, sLowered, sRaised)');
```

### Adding Methods
```pascal
// Direct method
AEngine.AddScriptMethod('function Format(const Format: string): string', @Format);

// Proxy method (access to script engine)
AEngine.AddScriptProxyMethod('function GetObjPropStr(Prop: string): string', @CommonProxyMethod);
```

### Adding Classes
```pascal
// Compiler
with AEngine.Comp.AddClassEx(TEasyControl, 'TObject', ClassInfos.GetClassName(TEasyControl), True) do
begin
  RegisterMethod('function GetUserData(Prop: string): string;');
  RegisterProperty('ID', 'Cardinal', iptrw);
end;

// Runtime
with AEngine.RuntimeImporter.Add(TEasyControl) do
begin
  RegisterMethod(@GetUserData, 'GetUserData');
  RegisterPropertyHelper(@ReadEasyControlID, @WriteEasyControlID, 'ID');
end;
```

## 2. Localization (GNU GetText / dxgettext)

### Files
- `<domain>.po` — Translated file
- `<domain>_template.po` — Template (auto-generated)
- `<domain>_ignore.po` — Ignored strings (auto + manual)
- **Domain name**: Match application name (`easyedit.mo`, `rspdev.mo`)

### Scripts
- `update_locales.ps1` — Generate/update PO files
- `build_locales.ps1` — Compile PO to MO

### Config (`config.json`)
```json
{
  "name": "domain_name",
  "description": "Description",
  "locales": ["ru", "en"],
  "sources": [{"path": "src", "recursive": true}]
}
```

### Translation Module
```pascal
uses
  Shared.Translation,
  Shared.Translation.Forms;

initialization
  InitTranslator(['rspdev', 'core'], [TSCSForm]);

procedure TForm.FormShow(Sender: TObject);
begin
  TranslateActiveForm(['TSCSForm']);
end;
```

### Finding Literals
- **Regex**: `(?<!\\)'(?<txt>.*?)(?<!\\)'`
- **Replace Format**: `Format\((?<!\\)'(?<txt>.*?)(?<!\\)'` → `Format(_('$1')`
- **DFM ampersands**: Search `(?!'&')'(.*?)&(.*)'`, replace `'$1$2'`