[Home](Home) => [Ruby Method Calls](Ruby-Method-Calls)

- [Ruby Lambda Example: us-flag](Ruby-Lambda-Example-us-flag)
- [Ruby Lambda Example: shape-sampler](Ruby-Lambda-Example-shape-sampler)

# Ruby Method Calls

These are the main Ruby-facing drawing methods that can be called inside a lambda rendered with `bin/generate_shape`.

## Core layout and line methods

- `rm2_box`
- `draw_box`
- `draw_line`
- `text`

## Filled geometry

- `rect`
- `circle`
- `semicircle`
- `triangle`
- `right_triangle`
- `parallelogram`

## More advanced geometry

- `stars`
- `polygon_outline`
- `regular_polygon_outline`
- `regular_polygon_fill`
- `striped_flag`

## Image-backed drawing

- `png_to_rgba_grid`
- `draw_rgba_grid`

## Example command

```bash
bin/generate_shape --shape examples/us-flag.rb --output out/us-flag.rmdoc
```
