[Home](Home) => [Commands](Commands) => [generate_yaml_book](Generate-YAML-Book) => [Template page format](Generate-YAML-Book-template)

# Template page format

Use `--template-yaml` when many interior pages follow the same layout.

Example command:

```bash
bin/generate_yaml_book \
  --cover-yaml examples/cover.yml \
  --template-yaml examples/page-template.yml \
  --items-yaml examples/items.yml \
  --output out/book.rmdoc \
  --output-dir out/book-build \
  --prefix book
```

The template file contains:

- `canvas`
- optional fixed `objects`
- `template`

Example template:

```yaml
canvas:
  width: 400
  height: 300
  placement: top-left
  grid:
    size: 2x2
    cell_padding: 10

objects:
  - type: rectangle_outline
    stroke_width: 4
    color: black

template:
  - type: image
    cell: auto
    placement: top
    path: "{{image}}"

  - type: text
    cell: auto
    placement: bottom
    text: "{{label}}"
    size: 20
    stroke_width: 2
    align: center
    valign: center
    color: black
```

How it works:

- the template `canvas.grid` determines how many items fit on each page
- items are assigned to grid cells in order: item 1 goes to cell 1, item 2 goes to cell 2, and so on
- `cell: auto` means “use this item’s assigned cell”
- each object under `template` is repeated once for each item on the page
- multiple template objects can share the same `cell: auto`, so an image and its label can both use one cell with different `placement` values
- placeholders like `{{image}}`, `{{label}}`, `{{page_number}}`, `{{item_number}}`, and `{{cell}}` are replaced when pages are generated

You can also include fixed page content with normal `objects:` if every generated page should share some static elements.

Those fixed objects do not need a `cell`. If they also omit `x`, `y`, `width`, and `height`, their box defaults to the full canvas.
