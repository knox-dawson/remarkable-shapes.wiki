[Home](Home) => [YAML Objects](YAML-Objects) => [YAML Reuse and Loops](YAML-Reuse-and-Loops)

# YAML Reuse and Loops

YAML pages can define reusable object templates and expand repeated objects before rendering.

This is useful when a shape appears many times with small changes, such as stripes, stars, labels, dots, or grid decorations.

## Define an object once

Use `id` to name an object.

Use `define: true` or `render: false` when the object should only be stored as a template.

```yaml
objects:
  - id: dot
    define: true
    type: circle_fill
    radius: 8
    color: black
```

## Reuse an object

Use `use` to draw a copy of a named object.

Keys on the `use` object override keys from the template.

```yaml
objects:
  - id: dot
    define: true
    type: circle_fill
    radius: 8
    color: black

  - use: dot
    center_x: 100
    center_y: 100

  - use: dot
    center_x: 140
    center_y: 100
    color: red
```

## Variables

Top-level `vars` define reusable values.

```yaml
vars:
  start_x: 100
  start_y: 100
  dx: 40
```

Use `${...}` to substitute variables.

```yaml
center_x: ${start_x + dx}
center_y: ${start_y}
```

Interpolation supports:

- variable names
- numbers
- `+`
- `-`
- `*`
- `/`
- parentheses

If the whole value is one expression, the result stays numeric.

```yaml
x: ${start_x + 40}
```

If the expression is part of a larger string, it becomes text.

```yaml
text: "Item ${label}"
```

## Integer loops

This repeats an object five times.

The loop variable is `index` by default.

```yaml
objects:
  - use: dot
    loop: 5
    center_x: ${100 + index * 40}
    center_y: 100
```

## Named loops

Use `var` and `count` to name the loop variable.

Each loop also creates a zero-based index variable named `<var>_index`.

```yaml
objects:
  - use: dot
    loop:
      var: col
      count: 5
    center_x: ${100 + col * 40}
    center_y: 100
```

Use `from`, `to`, and `step` for an inclusive range.

```yaml
objects:
  - use: dot
    loop:
      var: x
      from: 100
      to: 260
      step: 40
    center_x: ${x}
    center_y: 100
```

Use `values` for explicit values.

```yaml
objects:
  - use: label
    loop:
      var: name
      values:
        - Alpha
        - Beta
        - Gamma
    text: "${name}"
    y: ${100 + name_index * 40}
```

## Nested loops

Multiple loop variables produce every combination.

```yaml
vars:
  start_x: 100
  start_y: 100
  dx: 40
  dy: 40

objects:
  - id: dot
    define: true
    type: circle_fill
    radius: 8
    color: black

  - use: dot
    loop:
      row:
        count: 3
      col:
        count: 4
    center_x: ${start_x + col * dx}
    center_y: ${start_y + row * dy}
```

## Example

The [YAML Example: us-flag](YAML-Example-us-flag) page uses variables, reusable objects, explicit-value loops for stripes, and nested loops for the star field.
