[Home](Home) => [YAML Objects](YAML-Objects) => [YAML Example: nested-demo](YAML-Example-nested-demo)

# YAML Example: nested-demo

Figure. Nested YAML demo

![Nested YAML demo](assets/nested-demo.png)

## What it does

- The child YAML file keeps its own local canvas.
- The parent `type: yaml` object provides a box.
- The child canvas is uniformly scaled to fit that box.
- The child result is centered inside the box.

## Example files

- `examples/nested-child.yml`
- `examples/nested-demo.yml`

## Example command

```bash
bin/generate_yaml --yaml examples/nested-demo.yml --output out/nested-demo.rmdoc
```

## nested-child.yml

```yaml
canvas:
  width: 300
  height: 180
  placement: top-left

objects:
  - type: rectangle_outline
    x: 0
    y: 0
    width: 300
    height: 180
    stroke_width: 12
    color: black

  - type: star
    x: 55
    y: 5
    width: 190
    height: 170
    points: 5
    colors:
      - red
      - blue
```

## nested-demo.yml

```yaml
canvas:
  width: 900
  height: 1080
  placement: top

objects:
  - type: yaml
    path: nested-child.yml
    x: 240
    y: 40
    width: 420
    height: 280

  - type: yaml
    path: nested-child.yml
    x: 240
    y: 380
    width: 420
    height: 280

  - type: yaml
    path: nested-child.yml
    x: 240
    y: 720
    width: 420
    height: 280
```

## Current limitation

This first version supports placement and scaling, but not rotation of nested YAML objects.
