# Morpho Release Notes

## Version 0.0.1 (December 2025)

Initial release of Morpho - a generative geometry toolkit for Dynamo.

---

### Overview

Morpho provides a comprehensive set of tools for creating algorithmic patterns and fractals in Dynamo. This release includes 16 Zero Touch C# nodes and 5 Python modules supporting dozens of generative algorithms.

---

### Zero Touch C# Nodes

#### Fractals - Koch

| Node | Description | Output Type |
|------|-------------|-------------|
| `Koch.Snowflake` | Creates a Koch snowflake fractal from an initial equilateral triangle. Each iteration adds triangular bumps to all edges. | `IList<Line>` |
| `Koch.Curve` | Creates a single Koch curve between two points. | `PolyCurve` |
| `Koch.AntiSnowflake` | Creates an inverted Koch snowflake where bumps point inward instead of outward. | `PolyCurve` |

Parameters:
- `center` (Point) - Center point of the snowflake
- `radius` (double, default: 100) - Circumscribed radius
- `iterations` (int, default: 4) - Number of fractal iterations (0-8 supported)

Performance notes: Iterations above 6 produce millions of segments. Recommended range: 0-5.

---

#### Fractals - Sierpinski

| Node | Description | Output Type |
|------|-------------|-------------|
| `Sierpinski.Triangle` | Creates a 2D Sierpinski gasket by recursively subdividing an equilateral triangle. | `IList<Surface>` |
| `Sierpinski.Tetrahedron` | Creates a 3D Sierpinski pyramid by recursively subdividing a tetrahedron. | `IList<Solid>` |
| `Sierpinski.TriangleOutlines` | Creates wireframe outlines of the Sierpinski triangle (no filled surfaces). | `IList<PolyCurve>` |

Parameters:
- `center` (Point) - Center point
- `size` (double, default: 100) - Height of the triangle / edge length of tetrahedron
- `iterations` (int, default: 5 for 2D, 4 for 3D) - Subdivision depth

Geometry count:
- Triangle: 3^n surfaces at iteration n (243 at iteration 5)
- Tetrahedron: 4^n solids at iteration n (256 at iteration 4)

---

#### Fractals - Menger

| Node | Description | Output Type |
|------|-------------|-------------|
| `Menger.Sponge` | Creates a Menger sponge fractal by recursively removing cube sections. | `IList<Solid>` |
| `Menger.SpongeWireframe` | Creates wireframe edges of the Menger sponge (lighter geometry). | `IList<Line>` |

Parameters:
- `center` (Point) - Center point
- `size` (double, default: 100) - Edge length of initial cube
- `iterations` (int, default: 2) - Subdivision depth (0-4 supported)

Performance warning: Cube count grows exponentially as 20^n. Iteration 3 produces 8,000 cubes. Iteration 4 produces 160,000 cubes.

---

#### Islamic Patterns - Star Polygons

| Node | Description | Output Type |
|------|-------------|-------------|
| `StarPolygon.Create` | Creates an N-pointed star polygon with configurable point count and inner radius. | `PolyCurve` |
| `StarPolygon.Grid` | Creates a tessellated grid of star polygons for repeat patterns. | `IList<PolyCurve>` |
| `StarPolygon.Connections` | Creates internal connecting lines between star vertices for interlocking patterns. | `IList<Line>` |

Parameters for `Create`:
- `center` (Point) - Center point
- `radius` (double, default: 50) - Outer radius
- `points` (int, default: 8) - Number of star points (minimum 3)
- `innerRatio` (double, default: 0.4) - Ratio of inner to outer radius (0-1)

Common star types: 5-pointed (pentagram), 6-pointed (hexagram), 8-pointed (octagram, most common in Islamic art), 10-pointed (decagram), 12-pointed (dodecagram).

---

#### Islamic Patterns - Rosettes

| Node | Description | Output Type |
|------|-------------|-------------|
| `Rosette.Create` | Creates a rosette pattern with curved petals using arcs. | `IList<Curve>` |
| `Rosette.Nested` | Creates multiple concentric rosette layers with alternating rotation. | `IList<Curve>` |

Parameters:
- `center` (Point) - Center point
- `radius` / `outerRadius` (double, default: 50) - Outer radius
- `petals` (int, default: 8) - Number of petals (minimum 3)
- `petalDepth` (double, default: 0.3) - Depth of petal curves (0-1)
- `layers` (int, default: 3) - Number of nested layers (Nested only)

---

#### Islamic Patterns - Girih Tiles

| Node | Description | Output Type |
|------|-------------|-------------|
| `GirihTile.Create` | Creates a Girih tile shape as a filled surface. | `Surface` |
| `GirihTile.Outline` | Creates the boundary curve of a Girih tile. | `PolyCurve` |
| `GirihTile.Strapwork` | Creates internal strapwork decoration lines that connect across tiles. | `IList<Line>` |

Parameters:
- `center` (Point) - Center point
- `size` (double, default: 20) - Tile size (edge length)
- `tileType` (string, default: "decagon") - One of: "decagon", "pentagon", "hexagon", "bowtie", "rhombus"

Historical note: Girih tiles were used in Islamic architecture from the 10th-15th centuries. The patterns at Darb-i Imam shrine (1453) are mathematically equivalent to Penrose tilings discovered in the 1970s.

---

### Python Modules

Located in `extra/python/` within the package directory.

#### morpho_lsystems.py - L-System Generator

Provides Lindenmayer System string rewriting and turtle graphics interpretation for 2D and 3D branching structures.

Classes:
- `LSystem` - Core string rewriting engine with configurable axiom, rules, and angle

Functions:
- `generate_2d(preset_or_axiom, start_point, iterations, length, length_decay, custom_rules, custom_angle)` - Generate 2D L-System as lines
- `generate_3d(preset_or_axiom, start_point, iterations, length, length_decay, custom_rules, custom_angle)` - Generate 3D L-System with pitch/roll
- `list_presets()` - List available preset names
- `get_preset_info(preset_name)` - Get details about a preset

Presets (12 total):
| Preset | Angle | Description |
|--------|-------|-------------|
| `tree` | 25 | Realistic tree branching pattern |
| `bush` | 22.5 | Dense bush pattern |
| `fern` | 25 | Barnsley fern-like pattern |
| `seaweed` | 22.5 | Swaying seaweed pattern |
| `dragon` | 90 | Dragon curve fractal |
| `sierpinski` | 120 | Sierpinski triangle via L-system |
| `hilbert` | 90 | Hilbert space-filling curve |
| `gosper` | 60 | Gosper curve (flowsnake) |
| `penrose` | 36 | Penrose tiling pattern |
| `binary_tree` | 45 | Simple binary tree |
| `crystal` | 90 | Crystal-like growth pattern |
| `snowflake` | 60 | Koch snowflake variation |

Turtle commands supported:
- `F`, `G` - Move forward and draw
- `f` - Move forward without drawing
- `+` - Turn right
- `-` - Turn left
- `[` - Push state (branch start)
- `]` - Pop state (branch end)
- `|` - Turn around (180 degrees)
- `&` - Pitch down (3D only)
- `^` - Pitch up (3D only)
- `\` - Roll left (3D only)
- `/` - Roll right (3D only)

---

#### morpho_patterns.py - Algorithmic Patterns

Provides spiral generators, wave interference, and reaction-diffusion simulations.

Spiral Functions:
- `archimedean_spiral(center, turns, spacing, points_per_turn)` - Constant spacing between turns
- `logarithmic_spiral(center, turns, growth_rate, initial_radius, points_per_turn)` - Self-similar spiral found in nature
- `fermat_spiral(center, max_radius, points, c)` - Parabolic spiral as point cloud
- `phyllotaxis_points(center, count, scale, golden_angle)` - Sunflower seed arrangement using golden angle (137.5 degrees)

Wave Functions:
- `wave_interference_points(width, height, resolution, sources, wavelength, amplitude)` - Circular wave interference as points
- `wave_interference_surface(width, height, resolution, sources, wavelength, amplitude)` - Wave interference as NURBS surface
- `moire_pattern(width, height, resolution, frequency1, frequency2, angle_offset)` - Overlapping pattern interference

Reaction-Diffusion (Gray-Scott Model):
- `reaction_diffusion(width, height, iterations, feed_rate, kill_rate, seed)` - Run simulation returning 2D concentration array
- `reaction_diffusion_to_points(pattern, scale_xy, scale_z, threshold)` - Convert to 3D points
- `reaction_diffusion_to_surface(pattern, scale_xy, scale_z)` - Convert to NURBS surface
- `get_rd_preset(preset_name)` - Get feed/kill rates for named pattern

Reaction-Diffusion Presets (7 total):
| Preset | Feed Rate | Kill Rate | Description |
|--------|-----------|-----------|-------------|
| `spots` | 0.037 | 0.060 | Circular spots |
| `stripes` | 0.055 | 0.062 | Parallel stripes |
| `labyrinth` | 0.029 | 0.057 | Maze-like pattern |
| `holes` | 0.039 | 0.058 | Holes in a field |
| `worms` | 0.046 | 0.063 | Worm-like structures |
| `mitosis` | 0.037 | 0.062 | Cell division pattern |
| `coral` | 0.062 | 0.063 | Coral-like growth |

---

### Package Structure

Morpho/
├── pkg.json # Package manifest
├── Morpho_DynamoCustomization.xml # Node categorization
├── bin/
│ ├── Morpho.dll # Zero Touch assembly
│ └── Morpho.xml # XML documentation
├── doc/ # Node documentation (16 files)
│ ├── Morpho.Patterns.Koch.Snowflake.md
│ ├── Morpho.Patterns.Koch.Curve.md
│ ├── Morpho.Patterns.Koch.AntiSnowflake.md
│ ├── Morpho.Patterns.Sierpinski.Triangle.md
│ ├── Morpho.Patterns.Sierpinski.Tetrahedron.md
│ ├── Morpho.Patterns.Sierpinski.TriangleOutlines.md
│ ├── Morpho.Patterns.Menger.Sponge.md
│ ├── Morpho.Patterns.Menger.SpongeWireframe.md
│ ├── Morpho.Patterns.StarPolygon.Create.md
│ ├── Morpho.Patterns.StarPolygon.Grid.md
│ ├── Morpho.Patterns.StarPolygon.Connections.md
│ ├── Morpho.Patterns.Rosette.Create.md
│ ├── Morpho.Patterns.Rosette.Nested.md
│ ├── Morpho.Patterns.GirihTile.Create.md
│ ├── Morpho.Patterns.GirihTile.Outline.md
│ └── Morpho.Patterns.GirihTile.Strapwork.md
├── extra/
│ ├── python/ # Python scripts
│ │ ├── morpho_lsystems.py
│ │ ├── morpho_patterns.py
│ │ └── morpho_utils.py
│ └── samples/ # Example graphs
│ ├── Fractal_Koch_Example.dyn
│ ├── IslamicPattern_Example.dyn
│ └── LSystem_Tree_Example.dyn
└── dyf/ # Custom nodes (future)


---

### System Requirements

- Dynamo 4.0 or later
- .NET 10
- Windows 10/11 (x64)

---

### Installation

1. Download or build the package
2. Copy the `package` folder to your Dynamo packages directory:
   - Typically: `%APPDATA%\Dynamo\Dynamo Core\x.x\packages\`
3. Rename the folder to `Morpho`
4. Restart Dynamo
5. Find nodes under the `Morpho` category in the library

---

### Documentation Access

Right-click any Morpho node and select "Help" to open the Documentation Browser with detailed information including:
- Parameter descriptions and defaults
- Example usage code
- Mathematical properties
- Performance recommendations
- Related node suggestions

---

### Known Limitations

1. Koch.Snowflake returns individual Line segments rather than a single PolyCurve due to Dynamo 4.0 geometry engine limitations
2. Menger.Sponge iterations above 3 may cause memory issues on systems with less than 16GB RAM
3. Reaction-diffusion simulations are computationally intensive; iterations above 5000 may take several minutes
4. Python modules require manual path configuration in Dynamo Python nodes

