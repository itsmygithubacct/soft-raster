# soft-raster API reference

The C API of `soft-raster`, moved here from the README together with its original introduction. The declarations are in [`include/soft_raster.h`](../include/soft_raster.h); [CHANGELOG.md](../CHANGELOG.md) records what each version added.

`soft-raster` is a small C11 software rasterizer for 32-bit framebuffers:
anti-aliased primitives, two embedded bitmap fonts, sprite blits with
per-pixel alpha, P6 PPM loading, and an aspect-preserving letterbox scaler.

The code was extracted from the software renderer shared by the
terminal-lander family of terminal games (`terminal_lander`,
`kitty-brokeout`, `kilix-fishtank`, and friends), where the same block was
duplicated at the top of every game's renderer. The blending math is kept
identical, so frames drawn through this library match the original games
byte for byte on an opaque canvas.

The library is pure ISO C11 with no operating-system dependencies. Shapes and pixels
respect the drawing clip. Blits always respect canvas bounds. The region
and additive blits also respect the destination clip. Canvas creation allocates its pixel
buffer, and polygons above 64 vertices allocate a temporary crossing array;
ordinary drawing uses only canvas and stack memory.

> This paragraph was written before poly-lines and anti-aliased fills grew their own
> scratch buffers. Poly-lines above 128 points and anti-aliased fills or poly-lines
> wider than 4096 pixels also allocate; the [README](../README.md) has the current list.

## Quick start

```c
#include "soft_raster.h"

sr_canvas frame;
if (!sr_canvas_init(&frame, 640, 360)) {
    /* allocation failed or dimensions were invalid */
}

sr_clear(&frame, 0x101018);
sr_fill_circle(&frame, 320.0f, 180.0f, 48.0f, 0xffd166, 1.0f);
sr_ring(&frame, 320.0f, 180.0f, 64.0f, 2.0f, 0x38bdf8, 0.6f);
sr_line(&frame, 20.0f, 20.0f, 620.0f, 340.0f, 2.0f, 0xf8fafc, 0.8f, 6, 4);
sr_text_center(&frame, 320.0f, 24.0f, "HELLO", 0xf8fafc, 1.0f, 2);

sr_write_ppm(&frame, "frame.ppm");
sr_canvas_free(&frame);
```

An application that already owns a pixel buffer can draw into it without
any allocation:

```c
sr_canvas view;
sr_canvas_wrap(&view, my_pixels, my_width, my_height);
/* draw... */
sr_canvas_free(&view);   /* never frees wrapped memory */
```

## Pixel format

A canvas is a row-major array of `uint32_t` pixels laid out as
`0xAARRGGBB`:

- Colors passed to drawing calls are `0x00RRGGBB`; the high byte of a color
  argument is ignored. This is the same convention the games use, where
  `0xRRGGBB` literals carry implicit opacity.
- `sr_clear()` and `sr_px()` store the color with alpha `0xFF`.
- `sr_blend()` and every primitive built on it quantize coverage to 1/256
  steps, move each RGB channel toward the color by that coverage, and
  saturate the alpha byte toward `0xFF` by the same coverage.
- On a canvas that starts fully transparent (`sr_canvas_init()` zeroes its
  pixels), drawing therefore builds a premultiplied-alpha sprite: RGB
  carries color scaled by coverage and the high byte carries coverage.
  `sr_blit_alpha()`, `sr_blit_tint()`, `sr_blit_scaled()`, and
  `sr_blit_transformed()` composite such sprites over another canvas using
  that per-pixel alpha, optionally multiplied by a uniform alpha.

## Canvas

`sr_canvas_init()` allocates and zeroes a `w*h` canvas, rejecting
non-positive dimensions and pixel counts that would overflow.
`sr_canvas_wrap()` points a canvas at caller-owned memory without copying.
`sr_canvas_free()` releases memory obtained from `sr_canvas_init()` and
never frees wrapped memory. `sr_canvas_set_clip()` limits subsequent pixel and
primitive drawing to a rectangle; `sr_canvas_reset_clip()` restores the full
canvas. Initialize or wrap only an empty canvas, and free it before reusing the
struct. `sr_pack_rgba()` and `sr_pack_rgb()` convert native pixels into
presenter-friendly channel order.

## Drawing

All primitive coordinates are floats measured in pixels; edges falling
between pixel centers receive fractional-coverage anti-aliasing.

- `sr_fill_span(c, left, right, row, rgb, alpha)` covers a single horizontal
  interval including the left endpoint and excluding the right one. Alpha
  clamps to [0, 1] before it is weighted by fractional pixel coverage. The
  row respects the canvas clip. A transparent target retains partial alpha.
- `sr_blend_add` adds one RGB color to the pixel at integer coordinates.
  `sr_glow_add` adds a radial light with weight `(1 - d² / r²)²` inside the
  circle. Both preserve destination alpha and saturate each color channel.
  Intensity clamps to [0, 1] and the effective weight rounds down to 1/256
  steps. Use an opaque target if the result will be a premultiplied sprite.
- `sr_fill_rect` — axis-aligned rectangle with anti-aliased edges.
- `sr_stroke_rect` — rectangle outline built from four bars.
- `sr_fill_circle` — filled disc with an anti-aliased rim.
- `sr_fill_ellipse` — filled ellipse with an anti-aliased rim.
- `sr_ring` — circle outline of a given stroke width.
- `sr_line` — stroked segment with round caps and coverage from the
  distance to the segment; `dash_on`/`dash_off` give a dash pattern in
  pixels (`0, 0` for solid).
- `sr_fill_triangle` — filled triangle via edge functions, either winding.
- `sr_fill_convex` — filled convex polygon from parallel coordinate arrays.
  A pixel is inside when its center lies on one side of every edge. Each row
  is filled as runs between the edges' crossings, and only the pixels within
  two pixels of a crossing are tested against every edge, so a large polygon
  costs about what `sr_fill_polygon` does. The output is the same as testing
  every pixel. A row whose float rounding the bound cannot cover, from an edge
  a hair off horizontal or from a coordinate beyond ±1e6, is tested pixel by
  pixel; so is a polygon of more than 64 vertices.
- `sr_fill_polygon` — filled polygon, concave permitted, via even-odd
  scanlines. Winding-independent, and half-open spans so adjacent polygons
  tile without a seam.

### Graph primitives

Four additions for drawing graphs, diagrams and charts, where a shape is a
*chain* of segments rather than one, and where hard polygon edges sit next to
anti-aliased circles.

- `sr_polyline` — strokes a whole chain as one shape. Stroking a chain with
  one `sr_line` per segment is wrong twice over: each call blends
  independently, so a shared vertex is blended twice (at alpha 0.5 a plain
  pixel lands on 127 and the joint on 191, a dark bead at every bend), and the
  dash phase restarts at every vertex. `sr_polyline` takes coverage as the
  maximum over the segments, so every pixel blends once and interior vertices
  become round joins, and it measures the dash phase along the whole path plus
  a `dash_offset`. Two points with `SR_CAP_ROUND` and no dash draw exactly what
  `sr_line` draws. Caps (`SR_CAP_ROUND`, `SR_CAP_BUTT`, `SR_CAP_SQUARE`) apply
  only to the two free ends.
- `sr_fill_polygon_aa` — the anti-aliased sibling of `sr_fill_polygon`. The
  center-sampling fills produce coverage of 0 or 255 and nothing between, which
  reads as a defect beside `sr_fill_circle`'s smooth rim — exactly the pairing
  an arrowhead on an edge into a round node makes. Four sub-scanlines per row
  with exact horizontal span overlap, at about four times the cost.
- `sr_fill_round_rect` / `sr_stroke_round_rect` — the default node shape of
  every modern diagram, and the one shape that cannot be assembled from the
  existing primitives without seams where the bars meet the corner arcs.
  Coverage comes from the exact signed distance, so both edges are
  anti-aliased. The stroke is centered on the outline, like `sr_ring`.
- `sr_flatten_cubic` — adaptive subdivision of a cubic Bézier into points for
  `sr_polyline`, so a routed edge can be a curve. Call it with capacity 0 to
  size a buffer; the result is bounded by 1025 points.

## Text

`sr_text`, `sr_text_center`, `sr_text_outlined`, and `sr_text_shadow` retain
the original fixed 8x16 console font at an integer scale factor (clamped to at
least 1). The `sr_*_in()` variants select either that face or the compact 7x14
face per call. Characters outside ASCII 32..126 render as `?`. Font metrics,
string widths, and bitmap rows are available through `sr_font_advance()`,
`sr_font_height()`, `sr_text_width_in()`, and `sr_font_glyph_in()`.

## Blits and scaling

- `sr_blit` — verbatim clipped copy, alpha byte included.
- `sr_blit_alpha` — composites the source over the destination using each
  pixel's alpha byte times a uniform alpha.
- `sr_blit_alpha_region(dst, src, x, y, sx, sy, w, h, alpha)` composites
  a rectangle from an atlas. Its upper left maps to `(x, y)` even if
  part of the requested rectangle lies outside the source.
- `sr_blit_add` adds source RGB to the destination with the same intensity
  and saturation as `sr_blend_add`. Source alpha is ignored. Black contributes
  no light. Bright pixels in an opaque, black-backed sprite add highlights.
- `sr_blit_tint` — like `sr_blit_alpha` but replaces the source color,
  using source alpha purely as a mask.
- `sr_blit_scaled` — nearest-neighbor resample into a destination
  rectangle, composited like `sr_blit_alpha`.
- `sr_blit_transformed` — whole-source alpha composite with any combination
  of horizontal, vertical, and diagonal-exchange flags. Diagonal exchange
  runs first and swaps the output dimensions; optional tint uses source alpha
  as a mask. The flag values match Tiled's compact transform order.
- `sr_scale_canvas` — scales the whole source onto the destination with
  nearest-neighbor sampling, preserving aspect ratio, centered, with
  opaque black letterbox bars.

`sr_blit_alpha_region` and `sr_blit_add` clip writes to the destination clip
rectangle and read within the source bounds, regardless of its drawing clip.
Supply distinct, non-overlapping buffers. An identical pixel pointer, empty
rectangle or nonpositive gain leaves the destination unchanged.

The unscaled `sr_blit`, `sr_blit_alpha`, and `sr_blit_tint` calls support
overlap within the same canvas. Scaled, transformed, and letterbox operations
require non-overlapping source and destination storage.

## PPM images

`sr_load_ppm()` reads a binary P6 PPM into an owned canvas, including files
whose headers contain comments. `sr_write_ppm()` writes the canvas with the
alpha byte dropped. These are handy for small sprite assets, debugging, and
golden-image tests; they are the only routines that touch the file system.
