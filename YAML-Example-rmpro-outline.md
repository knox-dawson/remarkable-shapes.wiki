[Home](Home) => [YAML Objects](YAML-Objects) => [YAML Example: rmpro-outline](YAML-Example-rmpro-outline)

# YAML Example: rmpro-outline

![RMPro Outline](assets/rmpro-outline.png)

## Example command

```bash
bin/generate_yaml --input examples/rmpro-outline.yml --output out/rmpro-outline.rmdoc
```

```yaml
canvas:
  tablet: rmpro
  placement: top-left

objects:
  - type: rectangle_outline
    x: 0
    y: 0
    width: 1620
    height: 2160
    color: black
    stroke_width: 30
```
