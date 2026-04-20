[Home](Home) => [Commands](Commands) => [generate_markdown_book](Generate-Markdown-Book)

# generate_markdown_book

`bin/generate_markdown_book` parses markdown through `kramdown`, converts supported markdown blocks into YAML objects, renders per-page `.rmdoc` files, and optionally concatenates them into one multipage `.rmdoc` book.

## Basic usage

```bash
bin/generate_markdown_book --input notes.md --output out/notes.rmdoc
```

If `--output` is a relative filename such as `book.rmdoc`, the final book is written in the current working directory.

When `--output-dir` is omitted, the generated working directory defaults to:

```text
out/<basename-of-output>
```

So this:

```bash
bin/generate_markdown_book --input notes.md --output book.rmdoc
```

typically produces:

- final book: `./book.rmdoc`
- generated YAML pages: `./out/book/yaml/...`
- generated page `.rmdoc` files: `./out/book/rmdoc/...`
- generated concat script: `./out/book/book-rmcat.sh`

## Config

The markdown pipeline uses a built-in default config:

```text
config/markdown_defaults.yml
```

You can dump a copy for editing:

```bash
bin/generate_markdown_book --dump-default-config markdown_defaults.yml
```

Then apply it with:

```bash
bin/generate_markdown_book --input notes.md --config markdown_defaults.yml --output out/notes.rmdoc
```

User config is merged onto the built-in defaults, so partial override files are fine.

Current config areas include:

- page bounds and padding
- named text styles
- per-element spacing and indentation
- font family, size, stroke width, and line spacing

## Supported markdown

Current first-pass support includes:

- headings
- paragraphs
- inline bold and italics
- unordered lists
- ordered lists
- blockquotes
- code blocks
- thematic breaks

The generator emits ordinary positioned YAML `text` and `line` objects. It does not yet add a general-purpose `placement: flow` feature to the YAML renderer itself.

## Concatenation

By default, the command writes an `rmcat` script and runs concatenation if `rmcat` is available.

If `--concat-script` is omitted, a default script path is generated automatically under the working directory.

Use:

```bash
--skip-rmcat
```

to stop after writing the intermediate YAML pages, per-page `.rmdoc` files, and concat script.
