[Home](Home) => [Commands](Commands) => [generate_yaml_book](Generate-YAML-Book) => [Image directory shortcut](Generate-YAML-Book-image-dir)

# Image directory shortcut

Use `--image-dir` with `--template-yaml` when you want the template workflow but do not need a separate items file.

Example command:

```bash
bin/generate_yaml_book \
  --template-yaml examples/page-template.yml \
  --image-dir scans \
  --output out/book.rmdoc \
  --output-dir out/book-build \
  --prefix book
```

How it works:

- all `*.png` files in the directory are collected in sorted order
- each file becomes one item
- the default label is the image basename without `.png`
- page capacity still comes from the template canvas grid
- template objects can use `cell: auto` to place an image and its label into the same assigned cell

So a directory like:

```text
scans/alpha-01.png
scans/beta-02.png
scans/gamma-03.png
```

behaves like an items file with labels:

```yaml
items:
  - image: scans/alpha-01.png
    label: alpha-01
  - image: scans/beta-02.png
    label: beta-02
  - image: scans/gamma-03.png
    label: gamma-03
```

Use `--items-yaml` instead when you want custom labels or regex-based label extraction.
