[Home](Home) => [Commands](Commands) => [generate_yaml_book](Generate-YAML-Book)

- [YAML page list format](Generate-YAML-Book-yaml-list)
- [Template page format](Generate-YAML-Book-template)
- [Items YAML format](Generate-YAML-Book-items-yaml)
- [Image directory shortcut](Generate-YAML-Book-image-dir)

# generate_yaml_book

`bin/generate_yaml_book` builds a multipage `.rmdoc`.

It supports two main workflows:

- `--yaml-list` for a fixed ordered set of YAML page files
- `--template-yaml` with either `--items-yaml` or `--image-dir` for repeated page generation

The command writes:

- generated YAML page files when using a template
- one `.rmdoc` file for each page
- a shell script containing the `rmcat` command
- the final multipage `.rmdoc` when `rmcat` is available and not skipped

Common options:

- `--cover-yaml`
- `--output`
- `--output-dir`
- `--prefix`

Example using a YAML page list:

```bash
bin/generate_yaml_book \
  --yaml-list examples/book-pages.yml \
  --output out/book.rmdoc
```

Example using a cover page and repeated template:

```bash
bin/generate_yaml_book \
  --cover-yaml examples/cover.yml \
  --template-yaml examples/page-template.yml \
  --items-yaml examples/items.yml \
  --output out/book.rmdoc \
  --output-dir out/book-build \
  --prefix book
```

Notes:

- `--output` is the final multipage `.rmdoc`.
- `--output-dir` is the working directory for generated YAML, page `.rmdoc` files, and the saved `rmcat` script.
- `--prefix` controls the generated page filenames when using a template.
- In the template workflow, the page grid determines how many items fit on each page.
- Template objects can use `cell: auto` so the image and its label share the same assigned grid cell.
- Fixed `objects:` in the template file are copied to every generated page.
- If you want to inspect or rerun the final concatenation step yourself, keep the generated `rmcat` script.
- `rmcat` is expected to be installed separately.
