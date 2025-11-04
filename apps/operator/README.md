# Operator

Operator protocol and implementations for composable computation in hypergraph workflows. This module defines the core `Operator` behaviour and provides common operator implementations for building complex data processing pipelines.

## Included Operators

- **MapOperator** - Applies transformations to input values
- **SequenceOperator** - Executes operators in sequential order
- **ParallelOperator** - Runs multiple operators concurrently
- **LLMOperator** - Language model integration (stub implementation)

## Usage

Operators are composable building blocks that implement the `call/1` callback, accepting and returning maps for flexible data flow.

## Installation

If [available in Hex](https://hex.pm/docs/publish), the package can be installed
by adding `operator` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:operator, "~> 0.1.0"}
  ]
end
```

Documentation can be generated with [ExDoc](https://github.com/elixir-lang/ex_doc)
and published on [HexDocs](https://hexdocs.pm). Once published, the docs can
be found at <https://hexdocs.pm/operator>.

