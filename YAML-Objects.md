[Home](Home) => [YAML Objects](YAML-Objects)

- [YAML Object Inventory](YAML-Object-Inventory)
- [YAML Reuse and Loops](YAML-Reuse-and-Loops)
- [YAML Example: basic-shapes](YAML-Example-basic-shapes)
- [YAML Example: simple-shapes-grid](YAML-Example-simple-shapes-grid)
- [YAML Example: grid-percent-annotations](YAML-Example-grid-percent-annotations)
- [YAML Example: us-flag](YAML-Example-us-flag)
- [YAML Example: text-and-image](YAML-Example-text-and-image)
- [YAML Example: more-involved-shapes](YAML-Example-more-involved-shapes)
- [YAML Example: rm2-outline](YAML-Example-rm2-outline)
- [YAML Example: rmpro-outline](YAML-Example-rmpro-outline)
- [YAML Example: nested-demo](YAML-Example-nested-demo)

# YAML Objects

## Core objects

- `line`
- `semicircle_fill`
- `circle_fill`
- `circle_outline`
- `circle_outline_fill`
- `isosceles_triangle_fill`
- `isosceles_triangle_outline`
- `isosceles_triangle_outline_fill`
- `right_triangle_fill`
- `right_triangle_outline`
- `right_triangle_outline_fill`
- `rectangle_fill`
- `rectangle_outline`
- `rectangle_outline_fill`
- `image`
- `native_image`
- `text`

## More advanced objects

- `star`
- `polygon_outline`
- `regular_polygon_outline`
- `regular_polygon_fill`
- `regular_polygon_outline_fill`
- `parallelogram`
- `yaml`

## Reuse and loops

YAML pages can also define reusable objects and expand repeated objects before rendering.

- `id` names an object template.
- `define: true` or `render: false` stores the object without drawing it.
- `use` draws a copy of a named object, with local keys overriding the template.
- `vars` defines top-level values used by interpolation.
- `${...}` interpolates variables and arithmetic expressions.
- `loop` repeats one object over integer ranges or explicit values.

See [YAML Reuse and Loops](YAML-Reuse-and-Loops).
