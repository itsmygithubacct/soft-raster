# Changelog

## Unreleased

- Reject packing into a buffer that overlaps the canvas pixels, and scaled,
  transformed or letterbox blits between partially overlapping storage,
  with `BufferError` instead of silently corrupting pixels. Identical
  storage on both sides remains the documented no-op.
- Release a wrapped buffer as soon as the canvas is closed. The explicit
  pointer cast passed to `sr_canvas_wrap` formed a reference cycle that
  kept the caller's buffer exported until cyclic garbage collection ran.
- Return a new memoryview from each `Canvas.buffer` access, so releasing
  one view no longer breaks later views of the open canvas.

- Add `Canvas.fill_polygon()`, binding `sr_fill_polygon()` for concave
  outlines. The symbol is feature-detected, so a 0.3 library still loads and
  only `fill_polygon()` reports the compatibility error.
- Feature-detect the additive native 0.4 API. Use direct `sr_pack_rgb()` for
  `rgb_bytes()`, `pack_rgb_into()`, and `ppm_bytes()` when available while
  retaining the compatible 0.3 RGBA conversion path.
- Add `Font`, selectable-font text drawing, font-aware string metrics, glyph
  access, and face dimensions for the fixed 8x16 and compact 7x14 fonts. The
  fixed face remains available with a 0.3 library; compact selection reports
  an actionable compatibility error when the additive symbols are absent.
- Consolidate packed-output buffer validation and reject non-text filesystem
  paths before native-library discovery.

## 0.1.0 - 2026-07-22

- Add a complete `ctypes` binding for the soft-raster 0.3 API.
- Add Python-owned and caller-owned zero-copy canvas buffers with safe exported
  view lifetimes.
- Add clipped drawing, anti-aliased primitives, embedded-font text, sprite
  blits, Tiled-order transforms, letterbox scaling, and P6 PPM I/O.
- Add packed RGBA and RGB frame output for image and terminal presentation
  libraries.
- Add typed public APIs, automatic native-library discovery, examples, and
  native-backed tests.
