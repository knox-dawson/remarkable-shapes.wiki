[Home](Home) => [Commands](Commands) => [generate_yaml_book](Generate-YAML-Book) => [Items YAML format](Generate-YAML-Book-items-yaml)

# Items YAML format

Use `--items-yaml` with `--template-yaml` when you want explicit control over the images and labels used to populate the template.

Example command:

```bash
bin/generate_yaml_book \
  --template-yaml examples/page-template.yml \
  --items-yaml examples/items.yml \
  --output out/book.rmdoc
```

Example items file:

```yaml
items:
  - image: ../scans/alpha-01.png
    label: Alpha

  - image: ../scans/beta-02.png
    match: .*/([a-z]+)-(\d+)\.png$

  - image: ../scans/gamma-03.png
    label_source: ../scans/gamma-03.png
    match: .*/([a-z]+)-(\d+)\.png$
    replace: \1 item \2
```

Supported item keys:

- `image`
- `label`
- `label_source`
- `match`
- `replace`

How labels are chosen:

- if `label` is present, it is used directly
- otherwise the generator starts from `label_source` if present, or from the image path
- if `match` is present:
  - and `replace` is also present, the label comes from the regex replacement
  - otherwise the label comes from the regex match or capture groups
- if none of the above are given, the label defaults to the image basename without `.png`

Notes:

- Item image paths are resolved relative to the items file.
- Generated page YAML files get image paths rewritten relative to the generated page location.
- In the template workflow, each item is assigned to one grid cell on the page and template objects can use `cell: auto` to refer to that assigned cell.
