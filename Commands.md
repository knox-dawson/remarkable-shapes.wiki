[Home](Home) => [Commands](Commands)

- [generate_yaml_book](Generate-YAML-Book)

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

If `--input` resolves through an external library root from `REMARKABLE_SHAPES_PATH` or `--shapes-path`, then a relative `--output` path is rooted to that same external library root. Otherwise, relative output paths are rooted to the current working directory.

## generate_shape

Render one Ruby shape file.

```bash
bin/generate_shape --input examples/us-flag.rb --output out/us-flag.rmdoc
```

Example using an external shapes library:

```bash
REMARKABLE_SHAPES_PATH=/path/to/remarkable-shapes-library \
bin/generate_shape \
  --input post-it/p-4u-wgro-m-01.rb \
  --output post-it/out/p-4u-wgro-m-01.rmdoc
```

## generate_yaml_pages

Generate one or more YAML layout files from a directory of PNG images.
This is a special-purpose batch shortcut to create multiple yaml files at once.

```bash
bin/generate_yaml_pages --image-dir emoji --layout 3x5 --output-dir examples/emoji-pages --prefix emoji --outer-padding 40 --cell-gap 30 --pixel-gap -0.10
```

## generate_yaml_book

Build a multipage `.rmdoc` from either:

- an ordered YAML page list
- or a cover page plus a page template and items

See:

- [generate_yaml_book](Generate-YAML-Book)

## generate_font_samples

Generate one sample page per available font family.

```bash
bin/generate_font_samples
```

This command:

- reads the actual glyph coverage from each font JSON
- writes matching YAML files under `examples/`
- renders matching `.rmdoc` files under `out/`

Notes:

- `line_font_mono` uses the base `line_font` glyph coverage, then renders that set with monospaced spacing
- invisible or escaped placeholder keys such as literal `\u2008` entries are skipped
- the generated pages are meant for visual inspection, not as a normative character set definition
