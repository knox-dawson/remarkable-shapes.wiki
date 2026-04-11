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
- `slots`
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

slots:
  - image_cell: 1
    label_cell: 3
  - image_cell: 2
    label_cell: 4

template:
  - type: image
    cell: "{{image_cell}}"
    path: "{{image}}"

  - type: text
    cell: "{{label_cell}}"
    text: "{{label}}"
    size: 20
    stroke_width: 2
    align: center
    valign: center
    color: black
```

How it works:

- each entry in `slots` describes one position on the page
- each item from the items source is merged with one slot
- each object under `template` is repeated for each slot/item pair
- placeholders like `{{image}}`, `{{label}}`, or `{{image_cell}}` are replaced when pages are generated

You can also include fixed page content with normal `objects:` if every generated page should share some static elements.
