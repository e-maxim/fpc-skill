# Graphics and Rendering Reference

**Version:** 1.0 | **Scope:** LCL Canvas, Cairo, Pango, BGRABitmap, image formats, custom drawing, DPI rendering, graphics performance.

## 1. Purpose

Guidelines for graphics/rendering in FPC apps using LCL and related libraries. Covers: LCL Canvas, Cairo, Pango, BGRABitmap, image formats, custom drawing, DPI rendering, graphics performance.

Distinguish: LCL Canvas ops, Cairo ops, widgetset-specific rendering behavior.

## 2. LCL Canvas

### 2.1 Basics

Device-independent drawing surface: lines, rectangles, ellipses, polygons, fills, text, images, coordinate transforms, clipping.

```pascal
Canvas.Brush.Color := clBlue;
Canvas.Pen.Color := clBlack;
Canvas.Rectangle(10, 10, 100, 100);
Canvas.TextOut(20, 30, 'Hello');
```

### 2.2 Properties

| Property | Purpose |
|---|---|
| `Pen` | Line drawing (color, width, style) |
| `Brush` | Filling (color, style, bitmap) |
| `Font` | Text (family, size, style, color) |
| `PenStyle` | Line style (solid, dash, dot, clear) |
| `BrushStyle` | Fill style |
| `ClipRect` | Clipping region |

### 2.3 Coordinates

Origin (0,0) = top-left. X right, Y down. Pixels (unless transformed). Use `WorldTransform`/`Matrix` for transforms.

### 2.4 Clipping

```pascal
OldClip := Canvas.ClipRect;
try
  Canvas.ClipRect := NewClip;
  // Draw.
finally
  Canvas.ClipRect := OldClip;
end;
```

## 3. Cairo

2D graphics library for GTK2/GTK3 widgetsets. Vector drawing, anti-aliasing, PDF/SVG/PNG surfaces, gradients, paths, Pango text.

LCL uses Cairo internally for GTK. Direct access: `LCLCairo` unit (when Cairo backend enabled), widgetset-specific handles. **Use sparingly — only when LCL Canvas insufficient.**

When using directly: manage context lifecycle, restore state after mods, account for DPI, aware of widgetset version diffs.

## 4. Pango

Text layout/rendering for GTK. Complex layout (RTL, bidi), font fallback, kerning/ligatures, line breaking, complex scripts.

**Text appearance differs between widgetsets:** Win32/Win64 = GDI/Direct2D, GTK2/GTK3 = Pango. Font selection, spacing, anti-aliasing may differ. **Don't assume text dimensions identical across widgetsets.**

Measure: `Canvas.TextWidth('Text')`, `Canvas.TextHeight('Text')`. Precise: `GetTextExtent`, `Canvas.PixelsPerInch` for DPI.

## 5. BGRABitmap

In-memory bitmap manipulation, advanced primitives, gradients, transparency/alpha, filters, geometric transforms.

```pascal
Bitmap := TBGRABitmap.Create(Width, Height);
try
  Bitmap.Rectangle(10, 10, 100, 100, BGRABlue, dgHorizontal);
  Bitmap.PutImage(200, 200, SourceBitmap, dmDrawWithTransparency);
  Bitmap.SavePNG('output.png');
finally
  Bitmap.Free;
end;
```

Display in LCL: render to TBGRABitmap in memory, copy to Canvas with `Draw`/`PutImage`, `dmDrawWithTransparency` for alpha.

**Performance:** fast for in-memory rendering, complex fills, gradients, alpha blending. Simple ops: LCL Canvas may be faster (less overhead). **Don't create/destroy TBGRABitmap in tight loops — reuse.**

## 6. Image Formats

| Format | Unit | Notes |
|---|---|---|
| BMP | `Graphics` | Native, always available |
| PNG | `PNGImage` | Requires PNG support |
| JPEG | `JPEG` | Requires JPEG support |
| GIF | `GIFImage` | Requires GIF support |
| SVG | `SVGImage` | Requires SVG support |
| ICO | `Graphics` | Windows icons |

**Selection:** BMP = uncompressed/large/fast I/O, PNG = lossless/transparency/UI elements, JPEG = lossy/small/photographs, GIF = limited colors/animation, SVG = vector/scalable/icons.

Load/save with `try..finally`:

```pascal
PNG := TPNGImage.Create;
try
  PNG.LoadFromFile('image.png');
  Canvas.Draw(0, 0, PNG);
finally
  PNG.Free;
end;
```

## 7. Custom Drawing

### 7.1 Controls

Override `Paint`:

```pascal
procedure TMyControl.Paint;
begin
  inherited;
  Canvas.Brush.Color := clBlue;
  Canvas.Rectangle(0, 0, ClientWidth, ClientHeight);
end;
```

### 7.2 Double Buffering

Prevent flicker: draw to off-screen buffer, copy to screen in one op. LCL: `DoubleBuffered` property (form-level), `WS_EX_DOUBLEBUFFER` (Win32), Cairo auto (GTK). Custom controls: manual.

```pascal
procedure TMyControl.Paint;
var
  Buffer: TBGRABitmap;
begin
  Buffer := TBGRABitmap.Create(ClientWidth, ClientHeight);
  try
    Buffer.Rectangle(10, 10, 100, 100, BGRABlue);
    Buffer.Draw(Canvas, 0, 0, False);
  finally
    Buffer.Free;
  end;
end;
```

### 7.3 Partial Repaint

Invalidate only changed region: `InvalidateRect`, `ClipRect`, avoid full repaint when partial sufficient.

### 7.4 Animation

`TTimer` or `TThread` for timing, double buffering, repaint only changed region, `Invalidate` to request repaint. **Don't use `Sleep` in main thread for animation.**

## 8. DPI-Aware Rendering

### 8.1 Detection

```pascal
DPI := Canvas.PixelsPerInch;
DPIFactor := DPI / 96.0;
```

Standard = 96 (100%). HiDPI = 144 (150%) or 192 (200%).

### 8.2 Scaling

```pascal
ScaledX := Round(X * DPIFactor);
ScaledY := Round(Y * DPIFactor);
```

### 8.3 Fonts

Point sizes DPI-independent (1pt = 1/72 inch). Pixel sizes DPI-dependent. **Use point sizes for consistent appearance.**

## 9. Performance

**Drawing:** batch ops, avoid redundant drawing, invalidate only changed regions, double buffer.

**Images:** cache loaded images, don't reload on every paint, release when no longer needed.

**Complex rendering:** BGRABitmap for in-memory compositing, Cairo for vector (GTK), hardware acceleration where available (Direct2D, OpenGL).

**Text:** expensive — cache dimensions, avoid frequent font changes, `TextOut` for simple, Pango for complex.

## 10. Checklist

**Canvas:** ops correct, pen/brush set before drawing, clipping managed, transforms accounted for.

**Custom drawing:** double buffering prevents flicker, partial repaint used, animation uses proper timing.

**Images:** correct format loaded, images cached, resources released.

**DPI:** drawing DPI-scaled, fonts DPI-aware, images in appropriate resolutions.

**Performance:** ops batched, images cached, complex rendering uses appropriate libs.

## 11. Final Standard

Graphics suitable when: (1) correct/consistent across widgetsets, (2) double buffering prevents flicker, (3) DPI scaling handled, (4) image resources managed, (5) performance acceptable, (6) custom controls follow LCL conventions.

Objective: clear, performant, cross-platform visual output for industrial applications.
