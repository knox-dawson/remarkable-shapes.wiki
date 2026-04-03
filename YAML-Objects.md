[Home](Home) => [YAML Objects](YAML-Objects)

- [YAML Example: basic-shapes](YAML-Example-basic-shapes)
- [YAML Example: simple-shapes-grid](YAML-Example-simple-shapes-grid)
- [YAML Example: text-and-image](YAML-Example-text-and-image)
- [YAML Example: more-involved-shapes](YAML-Example-more-involved-shapes)
- [YAML Example: rm2-outline](YAML-Example-rm2-outline)
- [YAML Example: rmpro-outline](YAML-Example-rmpro-outline)
- [YAML Example: nested-demo](YAML-Example-nested-demo)

# YAML Objects

These are the current user-facing YAML object types in `remarkable-shapes`.

## Core objects

- `line`
- `circle_fill`
- `circle_outline`
- `circle_outline_fill`
- `rectangle_fill`
- `rectangle_outline`
- `rectangle_outline_fill`
- `image`
- `text`

## More advanced objects

- `star`
- `polygon_outline`
- `regular_polygon_outline`
- `regular_polygon_fill`
- `parallelogram`
- `yaml`

## Example ideas

- A grid of simple outlined and filled shapes
- A page showing stars with one color versus alternating colors
- A page with wrapped text, centered text, and mixed text sizes
- A page showing image `pixel_gap` values, including slight overlap with negative values

## Example commands

```bash
bin/generate_yaml --yaml examples/basic-shapes.yml --output out/basic-shapes.rmdoc
bin/generate_yaml --yaml examples/simple-shapes-grid.yml --output out/simple-shapes-grid.rmdoc
bin/generate_yaml --yaml examples/text-and-image.yml --output out/text-and-image.rmdoc
bin/generate_yaml --yaml examples/more-involved-shapes.yml --output out/more-involved-shapes.rmdoc
bin/generate_yaml --yaml examples/rm2-outline.yml --output out/rm2-outline.rmdoc
bin/generate_yaml --yaml examples/rmpro-outline.yml --output out/rmpro-outline.rmdoc
bin/generate_yaml --yaml examples/nested-demo.yml --output out/nested-demo.rmdoc
```
