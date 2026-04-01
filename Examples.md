[Home](Home) => [Examples](Examples)

Child pages:

- [YAML Objects](YAML-Objects)
- [Nested YAML](Nested-YAML)

# Examples

This page collects example commands and example YAML files.

## Command-line examples

Generate a one-off image page from a PNG:

```bash
ruby bin/generate_image examples/cat.png out/cat-image.rmdoc
```

Generate a page from a YAML description:

```bash
ruby bin/generate_yaml examples/basic-shapes.yml out/basic-shapes.rmdoc
```

Generate a nested YAML demo:

```bash
ruby bin/generate_yaml examples/nested-demo.yml out/nested-demo.rmdoc
```

Generate a simple shape grid:

```bash
ruby bin/generate_yaml examples/simple-shapes-grid.yml out/simple-shapes-grid.rmdoc
```

Generate a more involved mixed-content page:

```bash
ruby bin/generate_yaml examples/more-involved-shapes.yml out/more-involved-shapes.rmdoc
```

## Example sets

- [YAML Objects](YAML-Objects)
- [Nested YAML](Nested-YAML)

## Notes for screenshots

- A good next step is to add tablet screenshots or exported figures to this wiki
- Since the wiki is its own repo, storing images directly in `remarkable-shapes.wiki` is usually the simplest option
- After images are added, these pages can show the YAML source alongside the resulting figure
