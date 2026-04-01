[Home](Home) => [Examples](Examples) => [YAML Objects](YAML-Objects)

Child pages:

- [Nested YAML](Nested-YAML)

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
- A page showing image `gap` values, including slight overlap with negative values

## Example commands

```bash
ruby bin/generate_yaml examples/basic-shapes.yml out/basic-shapes.rmdoc
ruby bin/generate_yaml examples/simple-shapes-grid.yml out/simple-shapes-grid.rmdoc
ruby bin/generate_yaml examples/text-and-image.yml out/text-and-image.rmdoc
ruby bin/generate_yaml examples/more-involved-shapes.yml out/more-involved-shapes.rmdoc
ruby bin/generate_yaml examples/rm2-outline.yml out/rm2-outline.rmdoc
ruby bin/generate_yaml examples/rmpro-outline.yml out/rmpro-outline.rmdoc
```

## Example: simple-shapes-grid.yml

Figure 1. Simple shapes grid

![Simple shapes grid](assets/simple-shapes-grid.png)

```yaml
canvas:
  tablet: rm2
  width: 1404
  height: 1872
  placement: top-left

objects:
  - type: rectangle_outline
    x: 70
    y: 80
    width: 420
    height: 280
    stroke_width: 12
    color: black

  - type: circle_fill
    x: 560
    y: 90
    width: 250
    height: 250
    color: red

  - type: circle_outline_fill
    x: 870
    y: 90
    width: 250
    height: 250
    fill_rgba: "0xFFBFE3FF"
    outline_color: blue
    stroke_width: 12

  - type: star
    x: 1085
    y: 70
    width: 260
    height: 300
    points: 6
    colors:
      - yellow
      - magenta
      - cyan

  - type: line
    x1: 100
    y1: 470
    x2: 1290
    y2: 540
    stroke_width: 28
    rgba: "0xFF444444"

  - type: polygon_outline
    points:
      - [120, 740]
      - [340, 610]
      - [450, 820]
      - [250, 980]
    stroke_width: 12
    color: green

  - type: regular_polygon_outline
    x: 520
    y: 700
    width: 300
    height: 300
    sides: 6
    stroke_width: 12
    color: black

  - type: regular_polygon_fill
    x: 910
    y: 700
    width: 300
    height: 300
    sides: 6
    colors:
      - "0xFFFF6600"
      - "0xFF00AAFF"
      - "0xFF7A4DFF"

  - type: regular_polygon_outline
    x: 910
    y: 700
    width: 300
    height: 300
    sides: 6
    stroke_width: 12
    color: black

  - type: parallelogram
    points:
      - [150, 1120]
      - [310, 1450]
      - [620, 1450]
      - [460, 1120]
    color: cyan
```

## Example: text-and-image.yml

Figure 2. Text and image example

![Text and image example](assets/text-and-image.png)

```yaml
canvas:
  width: 1200
  height: 950
  placement: top

objects:
  - type: text
    x: 40
    y: 20
    width: 1120
    height: 220
    text: "remarkable-shapes 0.9.0-beta.1\nWrapped text and image gap example"
    size: 62
    stroke_width: 5
    wrap: true
    align: center
    valign: center
    color: black

  - type: image
    path: cat.png
    x: 320
    y: 250
    width: 560
    height: 500
    gap: -0.10

  - type: text
    x: 100
    y: 775
    width: 960
    height: 140
    text: "Using type: image with gap: -0.10"
    size: 42
    stroke_width: 4
    align: center
    valign: center
    color: blue
```

## Example: more-involved-shapes.yml

Figure 3. More involved shapes

![More involved shapes](assets/more-involved-shapes.png)

```yaml
canvas:
  tablet: rm2
  width: 1404
  height: 1872
  placement: top-left

objects:
  - type: text
    x: 70
    y: 50
    width: 1260
    height: 280
    text: "remarkable-shapes\nMore involved YAML example"
    size: 70
    stroke_width: 5
    wrap: true
    align: center
    valign: center
    color: black

  - type: image
    path: cat.png
    x: 100
    y: 360
    width: 560
    height: 500
    gap: -0.10

  - type: text
    x: 730
    y: 360
    width: 560
    height: 260
    text: "This text object can be placed in a box, aligned, and wrapped. The image object can use gap or overlap so pixel edges render differently."
    size: 30
    stroke_width: 3
    wrap: true
    align: left
    valign: top
    color: blue

  - type: star
    x: 750
    y: 690
    width: 270
    height: 270
    points: 6
    colors:
      - red
      - yellow
      - blue

  - type: regular_polygon_fill
    x: 1040
    y: 680
    width: 300
    height: 300
    sides: 8
    colors:
      - "0xFF66CC66"
      - "0xFF3366CC"

  - type: yaml
    path: nested-child.yml
    x: 140
    y: 930
    width: 560
    height: 420
```
