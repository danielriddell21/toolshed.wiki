# Usage

Each tool is its own binary — there is no `toolshed` parent command. After installing, run them by name.

## Interactive conventions

The interactive tools (`fractal`, `life`, `sandbox`, `maze`, and the ambient toys) run in the terminal's alternate screen. Press `q` or `Ctrl+C` to leave and restore your scrollback.

`turing` and `markov` are batch tools — they write output and exit.

## Quick start

```bash
# Explore the Mandelbrot set (arrows pan, +/- zoom, j toggles Julia, q quits)
fractal

# Grow a coral reaction-diffusion pattern into a PNG and a GIF
turing --preset coral --steps 4000 --out coral.png --gif coral.gif

# Generate text in the style of a file
markov --in corpus.txt --words 120 --seed 1

# Generate a maze and watch A* solve it
maze --generate 41x21 --algo astar
```

## By tool

### fractal

Mandelbrot/Julia explorer with truecolor half-block rendering.

| Key | Action |
|---|---|
| Arrows | Pan |
| `+` / `-` | Zoom |
| `j` | Toggle Julia, using the current point as the constant |
| `q` | Quit |

### turing

Gray-Scott reaction-diffusion, written to an image.

```bash
turing --preset coral --steps 4000 --out coral.png --gif coral.gif
```

### markov

Trains an n-gram Markov chain on your text and generates more in that style.

```bash
markov --in corpus.txt --words 120 --seed 1
```

`--seed` makes generation reproducible.

### maze

Reads or generates a maze and animates BFS or A* solving it, then traces the shortest path.

```bash
maze --generate 41x21 --algo astar
maze --generate 41x21 --algo bfs
```

### life

Conway's Game of Life, seeded deterministically from a real directory tree — the same folder always grows the same way.

### sandbox

A physics sandbox. Drop balls into a box and watch them fall, bounce, collide and settle.

### Ambient toys

`crabs`, `fish`, `snail`, `garden` and `duck` take little or no configuration — run them and leave them in a corner of the screen. `garden` is raked with the arrow keys; `snail` is a Pomodoro timer.

Run any tool with `--help` for its full flag set.
