# toolshed

> *toolshed* — a shed full of terminal toys.

A collection of terminal toys and generative tools, written in Go. Fractals you can fly through, simulations that paint themselves, a maze solver that shows its work, and a handful of small ambient things to leave running in a corner of the screen.

Eleven binaries, one module, no fuss.

![the fractal explorer](https://raw.githubusercontent.com/danielriddell21/toolshed/trunk/docs/img/fractal.gif)

## Tools

### Visual & generative

| Tool | What it does |
|---|---|
| `fractal` | Mandelbrot/Julia explorer. Truecolor half-block rendering, pan + zoom, switch to Julia using the current point as the constant |
| `turing` | Gray-Scott reaction-diffusion. Runs the simulation and writes a PNG (and optionally an animated GIF) of the Turing pattern that emerges |

### Simulation

| Tool | What it does |
|---|---|
| `life` | Conway's Game of Life, seeded deterministically from a real directory tree — the same folder always grows the same way |
| `sandbox` | A physics sandbox. Drop balls into a box and watch them fall, bounce, collide, and settle |

### Text

| Tool | What it does |
|---|---|
| `markov` | Trains an n-gram Markov chain on text you point it at and generates new text in that style |

### Maze

| Tool | What it does |
|---|---|
| `maze` | Reads (or generates) a maze and animates BFS or A* solving it cell by cell, then traces the shortest path |

### Ambient toys

| Tool | What it does |
|---|---|
| `crabs` | Races ASCII crabs across the terminal at randomised speeds |
| `fish` | A tank containing exactly one increasingly bored fish |
| `snail` | A Pomodoro timer in which a snail crosses the screen once per session |
| `garden` | A zen sand garden you rake with the arrow keys |
| `duck` | A rubber-duck debugging companion that only ever says "mhm" |

## Documentation

| Page | Description |
|---|---|
| [Usage](Usage) | Running each tool, and the interactive conventions |
| [Architecture](Architecture) | The shared engines behind the eleven binaries |
| [Demos](Demos) | Recordings of each tool |

## Install

### Homebrew

```bash
brew install danielriddell21/tap/toolshed
```

### Go install

```bash
go install github.com/danielriddell21/toolshed/cmd/...@latest
```

Note the `/...` — this installs all eleven binaries, not one.

### From source

```bash
go build ./...
```

## Links

- [GitHub](https://github.com/danielriddell21/toolshed)
- [License](https://github.com/danielriddell21/toolshed/blob/trunk/LICENSE)
