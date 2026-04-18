[Home](Home) => [Ruby Method Calls](Ruby-Method-Calls)

- [Ruby Shape Example: us-flag](Ruby-Shape-Example-us-flag)
- [Ruby Shape Example: shape-sampler](Ruby-Shape-Example-shape-sampler)

# Ruby Method Calls

These are the main Ruby-facing drawing methods that can be called inside a lambda rendered with `bin/generate_shape --input ...`.

## Core layout and line methods

- `rm2_box`
- `draw_box`
- `draw_line`
- `text`
- `shadow_text`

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
bin/generate_shape --input examples/us-flag.rb --output out/us-flag.rmdoc
```

## Text methods

`text` and `shadow_text` both accept `font:` for font-family selection.

Current families:

- `:line_font`
- `:line_font_italic`
- `:line_font_cursive`
- `:line_font_mono`
- `:relief_singleline`
- `:relief_singleline_italic`

Example:

```ruby
Remarkable::Shapes.text(page, "Hello", 100, 200, font: :relief_singleline)
```

Temporary compatibility notes:

- `style: :italic` maps to `:line_font_italic`
- `style: :cursive` maps to `:line_font_cursive`
- `mono: true` maps to `:line_font_mono`

See [Fonts](Fonts) for the current layout and sample-generation tools.
