[Home](Home) => [YAML Objects](YAML-Objects) => [YAML Object Inventory](YAML-Object-Inventory)

# YAML Object Inventory

This page is a user-facing guide to the current YAML object system.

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
- `placement`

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
- A smaller centered canvas is a simple way to create margins.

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
- `rotation`
- `color` or `rgba`
- `brush`

Tips:

- Use the point-based form for exact geometry.
- Use the box-based form when you want a simple corner triangle.

## `right_triangle_outline`

Purpose:

- Draw an outlined right triangle.

Keys:

- `type`
- either:
  - `x1`, `y1`, `x2`, `y2`, `x3`, `y3`
  - or `x`, `y`, `width`, `height`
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
- `style`
- `mono`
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

## `image`

Purpose:

- Render a PNG image into a box.

Keys:

- `type`
- `path`
- `x`
- `y`
- `width`
- `height`
- `pixel_gap`
- `brush`

Tips:

- The image is scaled to fit inside the target box while preserving aspect ratio.
- `pixel_gap` controls spacing or overlap of the rendered pixel grid.
- Negative `pixel_gap` can make the image look tighter.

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

## Current object families

The current objects naturally group into a few families:

- Primitive geometry:
  `line`, `circle_fill`, `circle_outline`, `rectangle_fill`, `rectangle_outline`
- Dual-style geometry:
  `circle_outline_fill`, `rectangle_outline_fill`, triangle outline-fill variants, `regular_polygon_outline_fill`
- Polygon and triangle geometry:
  `isosceles_triangle_fill`, `isosceles_triangle_outline`, `isosceles_triangle_outline_fill`, `right_triangle_fill`, `right_triangle_outline`, `right_triangle_outline_fill`, `polygon_outline`, `regular_polygon_outline`, `regular_polygon_fill`, `regular_polygon_outline_fill`, `parallelogram`, `star`
- Content objects:
  `text`, `image`
- Composition objects:
  `yaml`

## Bottom line

If you are learning the system, the best starting objects are:

- `rectangle_fill`
- `rectangle_outline`
- `text`
- `image`
- `yaml`

Those objects give you a good feel for how the canvas, boxes, colors, and nested layouts work.
