# HypergraphAgent

Multi-agent protocol and sample agent implementations for the hypergraph system. This module defines the core `HypergraphAgent` behaviour that enables agents to participate in distributed workflows with consistent interfaces.

## Features

- **Agent protocol** - Standard `act/1` callback for agent implementations
- **BasicAgent** - Example agent demonstrating the protocol
- **Extensible** - Easy to create custom agents by implementing the behaviour

## Usage

Agents implement the `HypergraphAgent` behaviour and provide an `act/1` function that processes input maps and returns output maps, enabling seamless composition in hypergraph workflows.

## Installation

If [available in Hex](https://hex.pm/docs/publish), the package can be installed
by adding `hypergraph_agent` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:hypergraph_agent, "~> 0.1.0"}
  ]
end
```

Documentation can be generated with [ExDoc](https://github.com/elixir-lang/ex_doc)
and published on [HexDocs](https://hexdocs.pm). Once published, the docs can
be found at <https://hexdocs.pm/hypergraph_agent>.

