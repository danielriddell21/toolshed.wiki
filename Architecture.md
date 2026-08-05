# Architecture

A single Go module. Each tool is a thin `cmd/<name>` binary over a real, unit-tested engine in `internal/`.

## Shared engines

| Package | Shared by |
|---|---|
| `internal/render` | Truecolor half-block framebuffer — `fractal`, `life`, `sandbox` |
| `internal/palette` | float→RGB gradients — `fractal`, `turing` |
| `internal/grid` | Generic toroidal grid — `life`, `turing` |

## Per-tool engines

`internal/fractal`, `internal/grayscott`, `internal/maze`, `internal/markov`, `internal/life`, `internal/physics`.

## Terminal helpers

`internal/anim`, `internal/sprite`, `internal/style` — the Bubble Tea + Lipgloss helpers behind the ambient toys.

## Why it is split this way

The `cmd/` binaries hold no logic worth testing — they parse flags and hand off. Everything that could be wrong lives in `internal/`, where it is exercised without a terminal:

```bash
go test ./...
```

That is also why three separate tools can share one renderer and one grid without any of them depending on each other.
