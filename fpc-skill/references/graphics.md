# Graphics and Rendering Reference

**Version:** 1.0
**Scope:** LCL Canvas, Cairo, Pango, BGRABitmap, image formats, custom drawing, DPI-aware rendering, graphics performance.

## 1. Purpose

This document defines engineering guidelines for graphics and rendering in Free Pascal applications using the LCL and related graphics libraries.

It covers:

- LCL Canvas API.
- Cairo rendering.
- Pango text rendering.
- BGRABitmap.
- Image formats and manipulation.
- Custom drawing and painting.
- DPI-aware rendering.
- Performance considerations for graphics.

The agent must distinguish between LCL Canvas operations, Cairo operations, and widgetset-specific rendering behavior.

## 2. LCL Canvas API

### 2.1. Canvas basics

The LCL Canvas provides a device-independent drawing surface.

Key operations:

- Drawing lines, rectangles, ellipses, and polygons.
- Filling shapes with colors or brushes.
- Drawing text.
- Drawing images and bitmaps.
- Coordinate transformation.
- Clipping.

Example:

```pascal
Canvas.Brush.Color := clBlue;
Canvas.Pen.Color := clBlack;
Canvas.Rectangle(10, 10, 100, 100);
Canvas.TextOut(20, 30, 'Hello');
```

### 2.2. Canvas properties

| Property | Purpose |
|---|---|
| `Pen` | Line drawing (color, width, style) |
| `Brush` | Filling (color, style, bitmap) |
| `Font` | Text rendering (family, size, style, color) |
| `PenStyle` | Line style (solid, dash, dot, clear) |
| `BrushStyle` | Fill style (solid, horizontal, cross, diagonal, clear) |
| `ClipRect` | Clipping region |
| `PenMode` | Raster operation mode |
| `PenDx, PenDy` | Pen pattern offset |

### 2.3. Coordinate systems

Canvas coordinates are device-dependent:

- Origin (0, 0) is typically the top-left corner.
- X increases to the right.
- Y increases downward.
- Coordinates are in pixels (unless transformed).

Use `WorldTransform` or `Matrix` for coordinate transformations.

### 2.4. Clipping

Clipping restricts drawing to a specific region:

```pascal
Canvas.ClipRect := Rect(10, 10, 100, 100);
```

Clipping affects all subsequent drawing operations until cleared.

Save and restore the clipping region when using it locally:

```pascal
OldClip := Canvas.ClipRect;
try
  Canvas.ClipRect := NewClip;
  // Draw within clip.
finally
  Canvas.ClipRect := OldClip;
end;
```

## 3. Cairo Rendering

### 3.1. Cairo overview

Cairo is a 2D graphics library used by GTK2 and GTK3 widgetsets.

Cairo provides:

- Vector-based drawing.
- Anti-aliased rendering.
- PDF, SVG, and PNG surface support.
- Gradient fills.
- Path-based drawing.
- Text rendering with Pango integration.

### 3.2. Cairo and LCL

The LCL uses Cairo internally for GTK widgetset rendering.

Direct Cairo access is available through:

- `LCLCairo` unit (when Cairo backend is enabled).
- Widgetset-specific cairo handles.

Direct Cairo access should be used sparingly and only when LCL Canvas operations are insufficient.

### 3.3. Cairo considerations

When using Cairo directly:

- Manage the cairo context lifecycle.
- Restore cairo state after modifications.
- Account for DPI differences.
- Be aware of widgetset version differences.

## 4. Pango Text Rendering

### 4.1. Pango overview

Pango is a text layout and rendering library used by GTK widgetsets.

Pango provides:

- Complex text layout (RTL, bi-directional).
- Font fallback and selection.
- Font features (kerning, ligatures).
- Line breaking and wrapping.
- Text shaping for complex scripts.

### 4.2. Pango and LCL

The LCL uses Pango for text rendering on GTK widgetsets.

Text rendering may differ between widgetsets:

- Win32/Win64 — GDI or Direct2D text rendering.
- GTK2/GTK3 — Pango text rendering.

Text appearance (font selection, spacing, anti-aliasing) may differ between widgetsets.

Do not assume that text dimensions are identical across widgetsets.

### 4.3. Text measurement

Measure text for layout:

```pascal
Width := Canvas.TextWidth('Text');
Height := Canvas.TextHeight('Text');
```

For more precise measurement:

- Use `GetTextExtent` for full text metrics.
- Use `Canvas.PixelsPerInch` for DPI-aware sizing.

Text metrics vary by font, DPI, and widgetset.

## 5. BGRABitmap

### 5.1. BGRABitmap overview

BGRABitmap is a graphics library built on top of GraphX/LCL Canvas.

BGRABitmap provides:

- In-memory bitmap manipulation.
- Advanced drawing primitives.
- Gradient fills.
- Transparency and alpha blending.
- Image filters.
- Geometric transformations.

### 5.2. BGRABitmap usage

BGRABitmap operates on `TBGRABitmap` objects:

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

### 5.3. BGRABitmap and LCL integration

To display a BGRABitmap in an LCL control:

- Render to `TBGRABitmap` in memory.
- Copy to LCL Canvas using `PutImage` or `Draw`.
- Use `dmDrawWithTransparency` for alpha blending.

Example:

```pascal
procedure TMyControl.Paint;
var
  Bitmap: TBGRABitmap;
begin
  Bitmap := TBGRABitmap.Create(ClientWidth, ClientHeight);
  try
    // Draw on Bitmap.
    Bitmap.Rectangle(10, 10, 100, 100, BGRABlue, dgHorizontal);

    // Copy to Canvas.
    Canvas.Draw(0, 0, Bitmap);
  finally
    Bitmap.Free;
  end;
end;
```

### 5.4. BGRABitmap performance

BGRABitmap is generally fast for:

- In-memory rendering.
- Complex fills and gradients.
- Transparency and alpha blending.

For simple drawing operations, LCL Canvas may be faster due to less overhead.

Do not create and destroy `TBGRABitmap` objects in tight loops. Reuse them.

## 6. Image Formats

### 6.1. Supported formats

LCL supports various image formats through `Graphics` and `ImageEn` (optional):

| Format | Unit | Notes |
|---|---|---|
| BMP | `Graphics` | Native, always available |
| PNG | `PNGImage` | Requires PNG support |
| JPEG | `JPEG` | Requires JPEG support |
| GIF | `GIFImage` | Requires GIF support |
| SVG | `SVGImage` | Requires SVG support |
| ICO | `Graphics` | Windows icons |

### 6.2. Image loading

Load images from files:

```pascal
Bitmap := TBMPImage.Create;
try
  Bitmap.LoadFromFile('image.bmp');
  Canvas.Draw(0, 0, Bitmap);
finally
  Bitmap.Free;
end;
```

For PNG:

```pascal
PNG := TPNGImage.Create;
try
  PNG.LoadFromFile('image.png');
  Canvas.Draw(0, 0, PNG);
finally
  PNG.Free;
end;
```

### 6.3. Image saving

Save images to files:

```pascal
Bitmap := TBMPImage.Create;
try
  Bitmap.SetSize(200, 200);
  Bitmap.Canvas.Rectangle(10, 10, 100, 100);
  Bitmap.SaveToFile('output.bmp');
finally
  Bitmap.Free;
end;
```

### 6.4. Format selection

Choose image formats based on:

- **BMP** — uncompressed, large files, fast I/O.
- **PNG** — lossless, transparency, good for UI elements.
- **JPEG** — lossy, small files, good for photographs.
- **GIF** — limited colors, animation support.
- **SVG** — vector, scalable, good for icons and logos.

## 7. Custom Drawing

### 7.1. Custom controls

Custom controls override `Paint`:

```pascal
type
  TMyControl = class(TCustomControl)
  protected
    procedure Paint; override;
  end;

procedure TMyControl.Paint;
begin
  inherited;
  Canvas.Brush.Color := clBlue;
  Canvas.Rectangle(0, 0, ClientWidth, ClientHeight);
end;
```

### 7.2. Double buffering

Double buffering prevents flicker:

- Draw to an off-screen buffer.
- Copy the buffer to the screen in one operation.

LCL controls support double buffering through:

- `DoubleBuffered` property (form-level).
- `WS_EX_DOUBLEBUFFER` window style (Win32).
- Cairo automatic double buffering (GTK).

For custom controls, implement manual double buffering:

```pascal
procedure TMyControl.Paint;
var
  Buffer: TBGRABitmap;
begin
  Buffer := TBGRABitmap.Create(ClientWidth, ClientHeight);
  try
    // Draw on buffer.
    Buffer.Rectangle(10, 10, 100, 100, BGRABlue);

    // Copy to canvas.
    Buffer.Draw(Canvas, 0, 0, False);
  finally
    Buffer.Free;
  end;
end;
```

### 7.3. Partial repaint

Minimize repaint area:

- Use `InvalidateRect` to invalidate only the changed region.
- Use `ClipRect` to restrict drawing.
- Avoid full repaint when partial repaint is sufficient.

### 7.4. Animation

For smooth animation:

- Use `TTimer` or `TThread` for animation timing.
- Use double buffering to prevent flicker.
- Repaint only the changed region.
- Use `Invalidate` to request repaint.

Do not use `Sleep` in the main thread for animation timing.

## 8. DPI-Aware Rendering

### 8.1. DPI handling

DPI-aware rendering requires:

- Detecting the current DPI.
- Scaling drawing operations by DPI factor.
- Using DPI-aware font sizes.
- Loading appropriate image resolutions.

### 8.2. DPI detection

```pascal
DPI := Canvas.PixelsPerInch;
DPIFactor := DPI / 96.0;
```

Standard DPI is 96 (100%). HiDPI displays are typically 144 (150%) or 192 (200%).

### 8.3. DPI-scaled drawing

Scale drawing operations:

```pascal
ScaledX := Round(X * DPIFactor);
ScaledY := Round(Y * DPIFactor);
ScaledSize := Round(Size * DPIFactor);
```

### 8.4. DPI and fonts

Font sizes should be DPI-aware:

- Point sizes are DPI-independent (1 point = 1/72 inch).
- Pixel sizes are DPI-dependent.
- Use point sizes for consistent appearance.

## 9. Performance Considerations

### 9.1. Drawing frequency

Minimize drawing operations:

- Batch similar operations.
- Avoid redundant drawing.
- Invalidate only changed regions.
- Use double buffering.

### 9.2. Image caching

Cache loaded images:

- Do not reload images on every paint.
- Use a cache for frequently used images.
- Release cached images when no longer needed.

### 9.3. Complex rendering

For complex rendering:

- Use BGRABitmap for in-memory compositing.
- Use Cairo for vector rendering (GTK widgetsets).
- Use hardware acceleration where available (Direct2D, OpenGL).

### 9.4. Text rendering

Text rendering is expensive:

- Cache text dimensions when possible.
- Avoid frequent font changes.
- Use `TextOut` for simple text, Pango for complex text.

## 10. Graphics Reference Checklist

### Canvas operations

- [ ] Canvas operations are used correctly.
- [ ] Pen and brush properties are set before drawing.
- [ ] Clipping is managed correctly.
- [ ] Coordinate transformations are accounted for.

### Custom drawing

- [ ] Double buffering prevents flicker.
- [ ] Partial repaint is used where possible.
- [ ] Animation uses proper timing (not Sleep).

### Image handling

- [ ] Images are loaded from the correct format.
- [ ] Images are cached to avoid reload.
- [ ] Image resources are released properly.

### DPI awareness

- [ ] Drawing operations are DPI-scaled.
- [ ] Font sizes are DPI-aware.
- [ ] Images are available in appropriate resolutions.

### Performance

- [ ] Drawing operations are batched.
- [ ] Images are cached.
- [ ] Complex rendering uses appropriate libraries.

## 11. Final Engineering Standard

Graphics and rendering code is considered suitable when:

1. Drawing is correct and consistent across widgetsets.
2. Double buffering prevents flicker.
3. DPI scaling is handled appropriately.
4. Image resources are managed correctly.
5. Performance is acceptable for the expected usage.
6. Custom controls follow LCL painting conventions.

The objective is not merely to draw on the screen.

The objective is to produce clear, performant, and cross-platform visual output suitable for industrial applications.
