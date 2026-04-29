[Home](Home) => [Fonts](Fonts)

# Fonts

`remarkable-shapes` text rendering uses stroke-based JSON fonts.

The current font families live under `data/` in the main repository and are selected with `font:`.

## Current families

- `line_font`
- `line_font_italic`
- `line_font_cursive`
- `line_font_mono`
- `noto_lines_sans`
- `noto_lines_sans_filled`
- `noto_lines_sans_italic`
- `noto_lines_sans_italic_filled`
- `noto_lines_mono`
- `noto_lines_mono_filled`
- `relief_singleline`
- `relief_singleline_italic`
- `relief_singleline_mono`

## YAML usage

```yaml
- type: text
  text: "Hello"
  x: 100
  y: 200
  width: 800
  height: 60
  size: 28
  font: relief_singleline
```

## Sample pages

The repo also includes:

```bash
bin/generate_font_samples
```

This command generates one sample page per available font family.

It:

- reads glyph coverage from the actual font JSON
- writes YAML pages under `examples/`
- renders `.rmdoc` pages under `out/`

The generated font pages are useful for checking spacing, missing glyphs, and overall appearance.

