[README.md](https://github.com/user-attachments/files/35559713/README.md)
# obj2ascii

Generate a rotating ASCII animation from a 3D model. Feed it an `.obj` file and
it produces a standalone Python script, with no dependencies, that renders the
model spinning in your terminal.

## Usage

```bash
python obj2ascii.py                    # built-in donut -> donut_ascii.py
python obj2ascii.py model.obj          # -> model_ascii.py
python obj2ascii.py model.obj -o spin.py
python spin.py                         # run the animation (Ctrl+C to quit)
```

Generator options:

| Option | Description |
|---|---|
| `-o`, `--output` | name of the generated `.py` file |
| `--ramp " .:-=+*#%@"` | character ramp, from dark to light |
| `--max-faces N` | thin out faces for heavy models |

The generated script also supports `--once`, which prints a single frame and exits.

## How it works

1. Parses the `.obj` file (vertices and faces; polygons are split into triangles).
2. Centers and normalizes the model.
3. Embeds the geometry into a renderer template.
4. On every frame the renderer rotates the vertices, applies perspective
   projection, computes lighting from face normals, rasterizes the triangles with
   a z-buffer, and prints the resulting characters.

## Limitations

- Pure Python, so it stays fast only up to a few thousand triangles.
- `.obj` input only; colors and textures are ignored.
- Flat shading (one brightness value per triangle).

Requires Python 3.8+.
