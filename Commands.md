[Home](Home) => [Commands](Commands)

- [generate_yaml_book](Generate-YAML-Book)
- [generate_markdown_book](Generate-Markdown-Book)
- [generate_native_image](Generate-Native-Image)

# Commands

## generate_image

Render a single PNG image as strokes.

```bash
bin/generate_image --input examples/cat.png --output out/cat-image.rmdoc
```

Use this when you want the image converted into drawable line content instead of depending on native image support on the tablet.

## generate_native_image

Embed a single PNG or JPEG as a native tablet image item.

Requires reMarkable tablet software 3.27 or later.

```bash
bin/generate_native_image --input examples/cat.png --output out/cat-native-image.rmdoc
```

See:

- [generate_native_image](Generate-Native-Image)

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

## generate_markdown_book

Parse markdown, generate intermediate YAML pages, and build a multipage `.rmdoc` book.

```bash
bin/generate_markdown_book --input notes.md --output out/notes.rmdoc
```

Useful options:

- `--config` to apply a partial markdown rendering config override
- `--dump-default-config` to write the built-in config template to a file
- `--skip-rmcat` to stop after generating YAML pages, page `.rmdoc` files, and the concat script

Notes:

- the final `--output` path is resolved relative to the current working directory if it is not absolute
- if `--output-dir` is omitted, the working directory defaults to `out/<basename-of-output>`
- if `--concat-script` is omitted, a default rmcat script path is generated under the working directory
- concatenation still runs by default unless `--skip-rmcat` is given

See:

- [generate_markdown_book](Generate-Markdown-Book)

## generate_font_samples

Generate one sample page per available font family.

```bash
bin/generate_font_samples
```

This command:

- reads the actual glyph coverage from each font JSON
- writes matching YAML files under `examples/`
- renders matching `.rmdoc` files under `out/`
- includes `noto_lines_mono` and `noto_lines_mono_filled` sample pages

Notes:

- `line_font_mono` uses the base `line_font` glyph coverage, then renders that set with monospaced spacing
- `noto_lines_mono` renders hollow outline contours; `noto_lines_mono_filled` adds hatch fill strokes
- invisible or escaped placeholder keys such as literal `\u2008` entries are skipped
- the generated pages are meant for visual inspection, not as a normative character set definition
