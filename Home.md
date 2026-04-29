# remarkable-shapes wiki

[Home](Home)

- [Commands](Commands)
- [Fonts](Fonts)
- [YAML Objects](YAML-Objects)
- [Ruby Method Calls](Ruby-Method-Calls)

Current docs target: `0.9.0-beta.7`

The project, `remarkable-shapes`, has commands to create single-page (and in some cases multipage) `.rmdoc` files.

Each `.rmdoc` page can contain one or more objects, including images, text, geometric shapes, etc.

## Audience

- Developers who want to create their own reMarkable shapes
- Content creators who want to create and share `.rmdoc` files
- People who just want a pretty picture or a decorative page for a notebook

## Broad description

- Most binaries in the project create one single-page `.rmdoc` file per call
- A PNG image can be converted directly into an `.rmdoc` page as rendered strokes; PNG and JPEG images can be embedded as native tablet image items for reMarkable tablet software 3.27 or later
- YAML files can be used to describe many objects for a single page
- YAML files can also include other YAML files as scaled nested objects
- Markdown can be parsed into paginated YAML pages and then built into a multipage `.rmdoc` book

## Post-processing

- [`rmcat`](https://github.com/kg4zow/rm2-scripts/tree/main/rmcat/) (https://github.com/kg4zow/rm2-scripts/tree/main/rmcat/) is a tool for combining multiple `.rmdoc` files.
