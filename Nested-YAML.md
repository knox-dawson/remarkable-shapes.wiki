[Home](Home) => [Examples](Examples) => [Nested YAML](Nested-YAML)

# Nested YAML

Nested YAML lets one YAML scene include another YAML scene as a scaled object.

## What it does

- The child YAML file keeps its own local canvas
- The parent `type: yaml` object provides a box
- The child canvas is uniformly scaled to fit that box
- The child result is centered inside the box

## Example files

- `examples/nested-child.yml`
- `examples/nested-demo.yml`

## Example command

```bash
ruby bin/generate_yaml examples/nested-demo.yml out/nested-demo.rmdoc
```

## Example: nested-child.yml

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

## Example: nested-demo.yml

Figure 1. Nested YAML demo

![Nested YAML demo](assets/nested-demo.png)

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
