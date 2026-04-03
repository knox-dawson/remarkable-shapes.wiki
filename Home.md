# remarkable-shapes wiki

[Home](Home)

- [Commands](Commands)
- [YAML Objects](YAML-Objects)
- [Ruby Method Calls](Ruby-Method-Calls)

`remarkable-shapes` creates a single `.rmdoc` file for each command you run. That `.rmdoc` can contain one object or many objects, including images, text, geometric shapes, and nested YAML scenes.

## Audience

- Developers who want to create their own reMarkable lines version 6 shapes
- Content creators who want to create and share `.rmdoc` files
- People who just want a pretty picture or decorative page for a notebook
- Anyone experimenting with reMarkable lines v6 geometry, color, and layout

## Broad description

- Each binary in the project creates one `.rmdoc` file per call
- YAML files can describe many objects on a single page
- YAML files can also include other YAML files as scaled nested objects
- PNG images can be converted directly into `.rmdoc` pages
- If you want to combine several `.rmdoc` files into one, tools such as [`rmcat`](https://github.com/kg4zow/rm2-scripts/tree/main/rmcat/) may be useful

## Notes

- Most examples are easiest to test on rm2-sized pages because those also display reasonably on rmpro
- Wiki pages are flat, so the breadcrumb trail shows logical structure rather than directory structure
