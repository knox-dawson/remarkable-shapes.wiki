[Home](Home) => [Commands](Commands) => [generate_yaml_book](Generate-YAML-Book) => [YAML page list format](Generate-YAML-Book-yaml-list)

# YAML page list format

Use `--yaml-list` when you already have a set of page YAML files in the order you want.

Example command:

```bash
bin/generate_yaml_book \
  --yaml-list examples/book-pages.yml \
  --output out/book.rmdoc
```

Example list file:

```yaml
pages:
  - examples/cover.yml
  - examples/chapter-01.yml
  - examples/chapter-02.yml
  - examples/chapter-03.yml
```

You can also use hash entries if you prefer:

```yaml
pages:
  - path: examples/cover.yml
  - path: examples/chapter-01.yml
  - path: examples/chapter-02.yml
```

Notes:

- Paths are resolved relative to the list file.
- The first page in the list becomes the first page in the final `.rmdoc`.
- This is the simplest workflow when each page already has its own YAML layout.
