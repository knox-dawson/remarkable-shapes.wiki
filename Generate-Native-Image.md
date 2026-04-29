[Home](Home) => [Commands](Commands) => [generate_native_image](Generate-Native-Image)

# generate_native_image

Embed a single PNG or JPEG as a native tablet image item in a new `.rmdoc` file.

Requires reMarkable tablet software 3.27 or later.

```bash
bin/generate_native_image \
  --input examples/cat.png \
  --output out/cat-native-image.rmdoc
```

## Placement

By default, the image is fitted inside the standard page margins while preserving its aspect ratio.

```bash
bin/generate_native_image \
  --input examples/cat.png \
  --output out/cat-native-image.rmdoc \
  --x 130 \
  --y 130 \
  --width 900
```

Placement options:

- `--x` sets the left coordinate
- `--y` sets the top coordinate
- `--width` sets the placed width and preserves aspect ratio when `--height` is omitted
- `--height` sets the placed height and preserves aspect ratio when `--width` is omitted
- using both `--width` and `--height` sets the exact placed box

## Native image vs rendered image

Use `generate_native_image` when you want tablet software 3.27 or later to display a PNG or JPEG as a native image.

Use `generate_image` when you want the PNG converted into stroke content.
