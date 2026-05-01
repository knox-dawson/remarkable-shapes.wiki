[Home](Home) => [YAML Objects](YAML-Objects) => [YAML Object Inventory](YAML-Object-Inventory)

# YAML Object Inventory

This page is a guide to the current YAML object system.

It is meant to help you understand:

- what each object does
- what options it accepts
- when to use one object instead of another
- how the canvas and object boxes work together

## Big picture

The YAML model is direct:

- a page has one `canvas`
- the `canvas` defines the working coordinate system
- each object is placed inside that canvas
- most objects use either:
  - a box: `x`, `y`, `width`, `height`
  - points: `x1`, `y1`, `x2`, `y2`, and so on
  - or a point list: `points`

That makes the format predictable. You usually know exactly where an object will land.

## Canvas

The `canvas` section is not itself an object, but it defines the coordinate system for every object.

Current keys:

- `tablet`
- `width`
- `height`
- `margin`
- `placement`
- `grid`

Current `tablet` values:

- `rm2`
- `rmpro`

Current `placement` values:

- `center`
- `top`
- `bottom`
- `left`
- `right`
- `top-left`
- `top-right`
- `bottom-left`
- `bottom-right`

Tips:

- If you omit `width` and `height`, the canvas defaults to the full tablet size.
- If you want a full-page design, keep the canvas equal to the tablet.
- If you want a smaller design region, shrink the canvas and use `placement`.
- `margin` is a simpler way to create equal space around the working area.

### Grid

The canvas can also define a grid.

Current grid keys:

- `size`
- `rows`
- `cols`
- `row_sizes`
- `column_sizes`
- `cell_padding`
- `gutter`
- `border`
- `annotations`

The simplest form is:

```yaml
canvas:
  grid: 2x2
```

Or:

```yaml
canvas:
  grid:
    size: 2x2
    cell_padding: 12
    gutter: 20
```

You can also give relative row heights and column widths:

```yaml
canvas:
  grid:
    size: 2x3
    row_sizes: 30% 70%
    column_sizes: 20% 35% 45%
```

You can turn on cell annotations:

```yaml
canvas:
  grid:
    size: 2x2
    annotations:
      show: true
```

Tips:

- `margin` reduces the overall working area before the grid is calculated.
- `gutter` adds spacing between cells.
- `cell_padding` reduces the usable area inside each cell.
- `row_sizes` can define relative row heights.
- `column_sizes` can define relative column widths.
- `border` draws an outline around every cell.
- `annotations` can draw borders and text labels for each cell.
- `annotations.show` lets you keep annotation settings in place while turning the overlay on or off.

## Common object ideas

Many objects share these ideas:

- `color` for a built-in tablet color
- `rgba` for an explicit 8-digit ARGB value
- `brush` for pen choice
- `stroke_width` for outlines or line work

Dual-style objects also support prefixed style keys:

- `fill_color`
- `fill_rgba`
- `outline_color`
- `outline_rgba`

Tips:

- Use `color` when you want tablet-native colors.
- Use `rgba` when you want exact custom color control.
- Use `brush` when you want a different pen feel, such as highlighter or ballpoint.

## Reusable objects and loops

Objects can be named with `id` and reused later with `use`.

Use `define: true` or `render: false` when you want to define an object without drawing it immediately.

```yaml
objects:
  - id: dot
    define: true
    type: circle_fill
    radius: 8
    color: black

  - use: dot
    center_x: 100
    center_y: 100
```

YAML pages can also define top-level `vars`. Strings like `${...}` are evaluated before rendering.

```yaml
vars:
  start_x: 100
  dx: 40
```

`loop` repeats one object. Loop variables and their zero-based index values are available in interpolation.

```yaml
objects:
  - use: dot
    loop:
      col:
        count: 3
    center_x: ${start_x + col * dx}
    center_y: 100
```

For a fuller guide, see [YAML Reuse and Loops](YAML-Reuse-and-Loops).

## `line`

Purpose:

- Draw one straight line segment.

Keys:

- `type`
- `x1`
- `y1`
- `x2`
- `y2`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Good for separators, borders, underlines, and construction guides.
- This object currently does not use cell placement by itself. It still expects explicit endpoints.

## `semicircle_fill`

Purpose:

- Draw a filled semicircle.

Keys:

- `type`
- either:
  - `x`, `y`, `width`, `height`
  - or `center_x`, `center_y`, `radius`
- `direction`
- `rotation`
- `color` or `rgba`
- `brush`

Current `direction` values:

- `up`
- `down`
- `left`
- `right`

Tips:

- Use `direction` when you want a simple named orientation.
- Use `rotation` when you want direct angle control.
- This object can be placed in a grid cell.

## `circle_fill`

Purpose:

- Draw a filled circle.

Keys:

- `type`
- either:
  - `x`, `y`, `width`, `height`
  - or `center_x`, `center_y`, `radius`
- `color` or `rgba`
- `brush`

Tips:

- If you use box geometry and `width` and `height` differ, the smaller dimension wins.
- This object can be placed in a grid cell.

## `circle_outline`

Purpose:

- Draw a stroked circle.

Keys:

- `type`
- either:
  - `x`, `y`, `width`, `height`
  - or `center_x`, `center_y`, `radius`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Keep `stroke_width` modest relative to the radius.
- This object can be placed in a grid cell.

## `circle_outline_fill`

Purpose:

- Draw a circle with separate fill and outline styling.

Keys:

- `type`
- either:
  - `x`, `y`, `width`, `height`
  - or `center_x`, `center_y`, `radius`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- This is a good choice when you want a badge, token, or framed dot.
- This object can be placed in a grid cell.

## `circle_png_fill`

Purpose:

- Draw a circle by rasterizing an RGBA pixel grid and then rendering it through the image-grid path.

Keys:

- `type`
- `x`, `y`, `width`, `height`
- `pixel_size`
- `antialias_samples`
- `color` or `rgba`
- `brush`

Tips:

- This is useful when you want to explore bounds behavior with image-style rendering instead of a wide stroke.
- `pixel_size` controls the generated raster resolution in page units.
- The circle is fit to the smaller box dimension, like the vector `circle_fill`.

## `circle_png_outline_fill`

Purpose:

- Draw a rasterized circle fill with a standard vector outline.

Keys:

- `type`
- `x`, `y`, `width`, `height`
- `pixel_size`
- `antialias_samples`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- The fill is rasterized, but the outline is drawn with the normal line-based circle outline path.
- This is a good comparison object against `circle_outline_fill` when testing bounds.

## `isosceles_triangle_fill`

Purpose:

- Draw a filled isosceles triangle.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `triangle_width`
  - or `x`, `y`, `width`, `height`
- `direction`
- `rotation`
- `color` or `rgba`
- `brush`

Tips:

- Use the point-based form when you want exact control.
- Use the box-based form when you want easier page layout.
- For box-based triangles, `direction` is often simpler than `rotation`.
- This object can be placed in a grid cell.

## `isosceles_triangle_outline`

Purpose:

- Draw an outlined isosceles triangle.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `triangle_width`
  - or `x`, `y`, `width`, `height`
- `direction`
- `rotation`
- `stroke_width`
- `color` or `rgba`
- `brush`

## `isosceles_triangle_outline_fill`

Purpose:

- Draw an isosceles triangle with separate fill and outline styles.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `triangle_width`
  - or `x`, `y`, `width`, `height`
- `direction`
- `rotation`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

## `right_triangle_fill`

Purpose:

- Draw a filled right triangle.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `x3`, `y3`
  - or `x`, `y`, `width`, `height`
- `direction`
- `rotation`
- `color` or `rgba`
- `brush`

Current `direction` values:

- `upper-left`
- `upper-right`
- `lower-left`
- `lower-right`

Tips:

- Use the point-based form for exact geometry.
- Use the box-based form when you want a simple corner triangle.
- Use `direction` when you want to say which corner should hold the 90-degree angle.
- This object can be placed in a grid cell.

## `right_triangle_outline`

Purpose:

- Draw an outlined right triangle.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `x3`, `y3`
  - or `x`, `y`, `width`, `height`
- `direction`
- `rotation`
- `stroke_width`
- `color` or `rgba`
- `brush`

## `right_triangle_outline_fill`

Purpose:

- Draw a right triangle with separate fill and outline styles.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `x3`, `y3`
  - or `x`, `y`, `width`, `height`
- `direction`
- `rotation`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

## `rectangle_fill`

Purpose:

- Draw a filled rectangle.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `rotation`
- `color` or `rgba`
- `brush`

Tips:

- This is one of the most useful layout objects for panels, blocks, and backgrounds.
- This object can be placed in a grid cell.

## `rectangle_outline`

Purpose:

- Draw a stroked rectangle.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `rotation`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Useful for frames, borders, and layout debugging.
- This object can be placed in a grid cell.

## `rectangle_outline_fill`

Purpose:

- Draw a rectangle with separate fill and outline styles.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `rotation`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- This is a good default object when you want both a background area and a visible border.
- This object can be placed in a grid cell.

## `rectangle_png_fill`

Purpose:

- Draw a rectangle by rasterizing an RGBA pixel grid and then rendering it through the image-grid path.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `pixel_size`
- `antialias_samples`
- `color` or `rgba`
- `brush`

Tips:

- This is useful when you want image-style rendering without needing an external PNG file.
- `pixel_size` trades off smoothness against output complexity.

## `rectangle_png_outline_fill`

Purpose:

- Draw a rasterized rectangle fill with a standard vector outline.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `pixel_size`
- `antialias_samples`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- The fill is rasterized, but the outline is drawn with the normal line-based rectangle outline path.
- It can be useful for experimenting with whether raster-like fills behave differently on-device.

## `star`

Purpose:

- Draw a star fitted into a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `point_count`
- `wide_point_percent`
- `star_width`
- `rotation`
- `color` or `rgba`
- `colors`
- `brush`

Tips:

- Use `color` or `rgba` for a uniform star.
- Use `colors` for cycled multicolor stars.
- `point_count` controls how many arms the star has.
- This object can be placed in a grid cell.

## `polygon_outline`

Purpose:

- Draw an outline polygon from an explicit point list.

Keys:

- `type`
- `points`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Use this when you already know the exact vertices you want.

## `regular_polygon_outline`

Purpose:

- Draw a regular polygon outline fitted into a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `sides`
- `rotation`
- `direction`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Keep the box square for the most predictable result.
- For even-sided polygons, `direction` can be `horizontal` or `vertical`.
- For odd-sided polygons, `direction` can be `up` or `down`.
- This object can be placed in a grid cell.

## `regular_polygon_fill`

Purpose:

- Draw a filled regular polygon fitted into a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `sides`
- `rotation`
- `direction`
- `color` or `rgba`
- `colors`
- `brush`

Tips:

- `colors` gives alternating fill colors.
- `color` or `rgba` gives a single fill color.
- This object can be placed in a grid cell.

## `regular_polygon_outline_fill`

Purpose:

- Draw a regular polygon with separate fill and outline styles.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `sides`
- `rotation`
- `direction`
- `stroke_width`
- either:
  - `fill_color` or `fill_rgba`
  - or `colors`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- This is useful when you want a visible border and an alternating fill pattern.
- This object can be placed in a grid cell.

## `parallelogram`

Purpose:

- Draw a filled parallelogram from four explicit points.

Keys:

- `type`
- `points`
- `color` or `rgba`
- `brush`

Requirements:

- `points` must contain exactly four points

Tips:

- This is best when you want exact geometry rather than a simple boxed shape.
- This object currently does not use cell placement by itself. It still expects explicit points.

## `text`

Purpose:

- Draw line-font text inside a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `text`
- `size`
- `stroke_width`
- `line_spacing`
- `font`
- `wrap`
- `align`
- `valign`
- `color` or `rgba`
- `brush`

Current `align` values:

- `left`
- `center`
- `middle`
- `right`

Current `valign` values:

- `top`
- `center`
- `middle`
- `bottom`

Tips:

- Use `wrap: true` when you want text to stay inside a box width.
- Use `align` and `valign` to place the text within the box.
- When text is placed in a grid cell, wrapping defaults to `true`.
- Use `font` to select a font family. See [Fonts](Fonts).

## `shadow_text`

Purpose:

- Draw line-font text twice: once as a shadow offset by `shadow_dx` / `shadow_dy`, then again as the main text.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `text`
- `size`
- `stroke_width`
- `line_spacing`
- `font`
- `wrap`
- `align`
- `valign`
- `color` or `rgba`
- `brush`
- `shadow_dx`
- `shadow_dy`
- `shadow_color` or `shadow_rgba`
- `shadow_brush`

Tips:

- Alignment and wrapping use the combined main-plus-shadow footprint, so negative shadow offsets still stay inside the box.
- When shadow text is placed in a grid cell, wrapping defaults to `true`.
- Use `font` to select a font family. See [Fonts](Fonts).

## `image`

Purpose:

- Render a PNG image into a box as stroke content.

Keys:

- `type`
- `path`
- `x`
- `y`
- `width`
- `height`
- `pixel_gap`
- `downsample`
- `brush`

Tips:

- The image is scaled to fit inside the target box while preserving aspect ratio.
- When the fitted image does not fill the box in one dimension, `placement` controls where it sits in the leftover space.
- `pixel_gap` controls spacing or overlap of the rendered pixel grid.
- Negative `pixel_gap` can make the image look tighter.
- `downsample` averages each `N x N` block of source pixels before rendering. Use `2` for 4-pixel blocks, `3` for 9-pixel blocks, and so on.
- This object can be placed in a grid cell.

## `native_image`

Purpose:

- Embed a PNG or JPEG image into a box as a native tablet image item.
- Requires reMarkable tablet software 3.27 or later.

Keys:

- `type`
- `path`
- `x`
- `y`
- `width`
- `height`
- `placement`
- `stretch`
- `file_name`
- `uuid`

Tips:

- The image is scaled to fit inside the target box while preserving aspect ratio.
- When the fitted image does not fill the box in one dimension, `placement` controls where it sits in the leftover space.
- Use `stretch: true` only when you want the image to fill the exact box even if that changes the aspect ratio.
- `file_name` and `uuid` are optional. If omitted, the generator creates a UUID-backed image filename using the source file extension.
- This object can be placed in a grid cell.

## `yaml`

Purpose:

- Render another YAML file as a nested object fitted into a box.

Keys:

- `type`
- `path`
- `x`
- `y`
- `width`
- `height`

Tips:

- This is the main composition object.
- Use it when you want to treat one YAML file as a reusable component inside another page.
- It is also a good way to group several objects into one placed area.
- When the nested canvas is scaled to fit and leaves extra space, `placement` controls where it sits inside the target box.
- This object can be placed in a grid cell.

## Current object families

The current objects naturally group into a few families:

- Primitive geometry:
  `line`, `circle_fill`, `circle_outline`, `rectangle_fill`, `rectangle_outline`
- Dual-style geometry:
  `circle_outline_fill`, `rectangle_outline_fill`, triangle outline-fill variants, `regular_polygon_outline_fill`
- Polygon and triangle geometry:
  `isosceles_triangle_fill`, `isosceles_triangle_outline`, `isosceles_triangle_outline_fill`, `right_triangle_fill`, `right_triangle_outline`, `right_triangle_outline_fill`, `polygon_outline`, `regular_polygon_outline`, `regular_polygon_fill`, `regular_polygon_outline_fill`, `parallelogram`, `star`
- Content objects:
  `text`, `image`, `native_image`
- Composition objects:
  `yaml`

## Bottom line

If you are learning the system, the best starting objects are:

- `rectangle_fill`
- `rectangle_outline`
- `text`
- `image`
- `native_image`
- `yaml`

Those objects give you a good feel for how the canvas, boxes, colors, and nested layouts work.
