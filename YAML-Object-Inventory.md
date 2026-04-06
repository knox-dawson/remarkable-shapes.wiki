[Home](Home) => [YAML Objects](YAML-Objects) => [YAML Object Inventory](YAML-Object-Inventory)

# YAML Object Inventory

This page is meant as a study guide for the current YAML object system.

It is not just a list of keys. The goal is to make it easier to judge:

- whether each object is feature-complete enough
- whether the APIs feel consistent across objects
- whether there are obvious new objects or layout ideas worth adding

## Big picture

The current YAML model is very direct:

- a page has one `canvas`
- the `canvas` defines a working coordinate system
- each object is placed explicitly inside that canvas
- most objects use either:
  - a box: `x`, `y`, `width`, `height`
  - points: `x1`, `y1`, `x2`, `y2`, etc.
  - or a point list: `points`

There is currently no grid, margin, or flow layout system.

That makes the API simple and predictable, but it also means page composition is manual.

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
- This already gives a primitive version of “margin”, but only at the whole-canvas level.

Consistency notes:

- The canvas has a clean mental model.
- It does not yet provide page subdivisions such as rows, columns, gutters, or cell padding.

## Common object ideas

Many objects share these ideas:

- `color` for a built-in tablet color
- `rgba` for an explicit 8-digit ARGB value
- `brush` for pen choice
- `stroke_width` for outlines or line work

The renderer also supports prefixed style keys for dual-style objects:

- `fill_color`
- `fill_rgba`
- `outline_color`
- `outline_rgba`

Tips:

- Use `color` when you want tablet-native colors.
- Use `rgba` when you want exact custom color control.
- Prefer consistent object sizing by thinking in boxes first, even when the object internally converts that box into a circle or polygon.

Consistency notes:

- The style story is reasonably consistent.
- The geometry story is less consistent because some objects are box-based and some are point-based.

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

- This is the simplest object and a good baseline for API consistency.
- It is useful for separators, borders, underlines, and simple construction guides.
- If you ever want dashed lines, arrows, or polylines, those would naturally extend from this object family.

## `semicircle_fill`

Purpose:

- Draw a filled semicircle fitted inside a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `direction`
- `color` or `rgba`
- `brush`

Current `direction` values:

- `up`
- `down`
- `left`
- `right`

Tips:

- This is useful for flags, icons, and cut-out shapes.
- Because it is box-based, it composes well with rectangle-based layouts.

Consistency notes:

- This object is pleasantly box-based.
- The directional API is specific but understandable.

## `circle_fill`

Purpose:

- Draw a filled circle fitted into a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `color` or `rgba`
- `brush`

Tips:

- If `width` and `height` differ, the smaller dimension wins.
- In practice, it is best to keep the box square unless you deliberately want “largest possible circle inside rectangle” behavior.

## `circle_outline`

Purpose:

- Draw a stroked circle.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Keep `stroke_width` modest relative to the box size.
- This object is better for badges, rings, and framing marks than for precise geometry.

Consistency notes:

- This is consistent with other outline objects.

## `circle_outline_fill`

Purpose:

- Draw a circle with separate fill and outline styling.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- This is a good model for split-style objects in general.
- The prefixed style keys are one of the cleaner parts of the YAML API.

## `isosceles_triangle_fill`

Purpose:

- Draw a filled isosceles triangle from a centerline and triangle width.

Keys:

- `type`
- `x1`
- `y1`
- `x2`
- `y2`
- `triangle_width`
- `color` or `rgba`
- `brush`

Tips:

- This is more construction-oriented than box-oriented.
- It is powerful, but not as easy to reason about visually as a box-based triangle API would be.

Consistency notes:

- This is one of the places where geometry style differs from the box-based objects.

## `right_triangle_fill`

Purpose:

- Draw a filled right triangle from three explicit points.

Keys:

- `type`
- `x1`
- `y1`
- `x2`
- `y2`
- `x3`
- `y3`
- `color` or `rgba`
- `brush`

Tips:

- This is explicit and flexible.
- It is less convenient than a box-driven triangle object when you just want a simple corner shape.

## `rectangle_fill`

Purpose:

- Draw a filled rectangle.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `color` or `rgba`
- `brush`

Tips:

- This is a foundational layout object for panels, backgrounds, labels, and visual grouping.
- If you later add grids or cell-based layout, this object will likely remain central.

## `rectangle_outline`

Purpose:

- Draw a stroked rectangle.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Good for debugging layouts as well as final designs.
- If you prototype a future grid system, rectangle outlines would be a natural way to visualize cells.

## `rectangle_outline_fill`

Purpose:

- Draw a rectangle with separate fill and outline styles.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `stroke_width`
- `fill_color` or `fill_rgba`
- `outline_color` or `outline_rgba`
- `brush`

Tips:

- This is one of the most useful objects for structured layouts.
- It is also a good API reference point for any future dual-style objects.

## `star`

Purpose:

- Draw a star fitted into a box.

Keys:

- `type`
- `x`
- `y`
- `width`
- `height`
- `points`
- `wide_point_percent`
- `star_width`
- `rotation`
- `color` or `rgba`
- `colors`
- `brush`

Tips:

- Use `color` or `rgba` for a uniform star.
- Use `colors` for cycled multicolor stars.
- This object is expressive, but it has more tuning knobs than most users will need.

Consistency notes:

- The object is powerful but comparatively complex.
- It is one of the clearest examples where “feature-rich” and “API-simple” are in tension.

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

- This is the most direct “freeform geometry” object.
- If a future grid system exists, this object would still be useful for exceptions and custom overlays.

Consistency notes:

- It is consistent with the point-list style used by `parallelogram`.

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
- `stroke_width`
- `color` or `rgba`
- `brush`

Tips:

- Good for hexagons, octagons, medallions, and technical diagrams.
- Keep the box square for the most predictable results.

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
- `color` or `rgba`
- `colors`
- `brush`

Tips:

- `colors` gives multi-color fills, while `color` or `rgba` gives a single-color fill.
- This object has a similar “simple or fancy” split to `star`.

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

- This is a good example of an object that is very capable but geometry-heavy.
- If you want a more approachable API later, a box-plus-skew version could coexist with this one.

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

- This is already one of the most layout-aware objects because it understands a box.
- `wrap` is currently off by default.
- If you later add grid cells, this object should probably be a first-class beneficiary of that system.
- A future default of `wrap: true` inside layout-managed cells would make sense.

Consistency notes:

- The text API is fairly rich and mostly coherent.
- It is more “layout-minded” than the shape APIs.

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
- `pixel_gap` controls spacing or overlap of the rendered cell grid.
- Negative `pixel_gap` is useful when you want slightly tighter rendering.

Consistency notes:

- Like `text`, this object already behaves like a layout-aware box consumer.
- It is a natural candidate for future cell or grid placement.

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

- This is the most important composition object in the current system.
- If you want multiple things in a notional “cell” today, a nested YAML file is the cleanest way to do it.
- This object already hints at a component model, even without a formal layout system.

Consistency notes:

- The scaling-to-fit behavior here is likely relevant to any future grid design.

## Current object families

The current objects naturally group into a few families:

- Primitive geometry:
  `line`, `circle_fill`, `circle_outline`, `rectangle_fill`, `rectangle_outline`
- Dual-style geometry:
  `circle_outline_fill`, `rectangle_outline_fill`
- Polygon and triangle geometry:
  `isosceles_triangle_fill`, `right_triangle_fill`, `polygon_outline`, `regular_polygon_outline`, `regular_polygon_fill`, `parallelogram`, `star`
- Content objects:
  `text`, `image`
- Composition objects:
  `yaml`

## Patterns worth noticing

Good patterns already present:

- box-based placement is easy to understand
- color handling is mostly consistent
- brush handling is shared
- dual-style objects use a sensible prefix pattern
- `text`, `image`, and `yaml` already think in terms of fitting content into a box

Places where the API is less uniform:

- some objects are box-based, some are point-based
- some filled objects accept one style, while others can cycle `colors`
- `text` has rich layout controls, while shapes mostly do not
- nested YAML already behaves compositionally, but there is no first-class layout object yet

## Thoughts for future layout work

Your proposed grid idea fits the current system surprisingly well.

In particular:

- `text`, `image`, and `yaml` already have “fit this thing into a box” behavior
- many shapes already accept a box directly
- nested YAML would be a strong way to allow multiple objects per cell later

If you pursue a grid system, the current code suggests these questions:

- should cell placement be additive to the existing box model, or a separate mode?
- should `cell` and explicit `x`/`y` be mutually exclusive?
- should one object per cell be the initial rule?
- should `yaml` be the official way to compose multiple objects within one cell?
- should `text` default to wrapping when layout-managed?

## Bottom line

The current YAML object system is already good at explicit placement and single-object composition.

The strongest existing foundation for a future layout system is not any one primitive shape.
It is the box-based behavior shared by:

- `text`
- `image`
- `yaml`
- several of the regular shape objects

So if you want to evolve the system, a grid or cell layout is a very natural next layer on top of what you already have.
