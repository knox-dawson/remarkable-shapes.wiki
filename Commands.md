[Home](Home) => [Commands](Commands)

# Commands

These are the user-facing `bin/` commands in `remarkable-shapes`.

## generate_image

Render a single PNG file directly to one `.rmdoc` page.

```bash
bin/generate_image --input examples/cat.png --output out/cat-image.rmdoc
```

## generate_yaml

Render one YAML scene file to one `.rmdoc` page.

```bash
bin/generate_yaml --yaml examples/basic-shapes.yml --output out/basic-shapes.rmdoc
```

## generate_shape

Render one Ruby lambda file to one `.rmdoc` page.

```bash
bin/generate_shape --shape examples/us-flag.rb --output out/us-flag.rmdoc
```

## generate_yaml_pages

Generate one or more YAML scene files from a directory of PNG images laid out in a grid.

```bash
bin/generate_yaml_pages --image-dir emoji --layout 3x5 --output-dir examples/emoji-pages --prefix emoji --outer-padding 40 --cell-gap 30 --pixel-gap -0.10
```
