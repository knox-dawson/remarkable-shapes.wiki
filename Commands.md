[Home](Home) => [Commands](Commands)

# Commands

## generate_image

Render a single PNG image.

```bash
bin/generate_image --input examples/cat.png --output out/cat-image.rmdoc
```

## generate_yaml

Render one YAML layout file.

```bash
bin/generate_yaml --input examples/basic-shapes.yml --output out/basic-shapes.rmdoc
```

## generate_shape

Render one Ruby shape file.

```bash
bin/generate_shape --input examples/us-flag.rb --output out/us-flag.rmdoc
```

## generate_yaml_pages

Generate one or more YAML layout files from a directory of PNG images.
This is a special-purpose batch shortcut to create multiple yaml files at once.

```bash
bin/generate_yaml_pages --image-dir emoji --layout 3x5 --output-dir examples/emoji-pages --prefix emoji --outer-padding 40 --cell-gap 30 --pixel-gap -0.10
```
