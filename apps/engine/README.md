# Engine

Hypergraph execution engine for multi-agent workflows. The Engine module provides graph-based operator execution with automatic dependency resolution and support for both sequential and parallel execution modes.

## Features

- **Topological sorting** for automatic dependency resolution
- **Sequential execution** for deterministic workflows
- **Parallel execution** for performance-critical applications
- **Input/output validation** via operator specifications
- **Level-based parallelization** (nodes at same depth run concurrently)

## Installation

If [available in Hex](https://hex.pm/docs/publish), the package can be installed
by adding `engine` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:engine, "~> 0.1.0"}
  ]
end
```

Documentation can be generated with [ExDoc](https://github.com/elixir-lang/ex_doc)
and published on [HexDocs](https://hexdocs.pm). Once published, the docs can
be found at <https://hexdocs.pm/engine>.

