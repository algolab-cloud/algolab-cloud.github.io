# Subagent

The work of a helper that an assistant called, with its steps and what it found.

```elixir
defmodule MyAppWeb.SubagentDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace>
        <.trace_step
          id={"#{@id}-helper"}
          icon="bot"
          title="The stock helper finished"
          duration="48 s"
          open
        >
          <.trace>
            <.trace_step title="Counted the boxes in the store room" />
            <.trace_step title="Compared them with the orders" />
          </.trace>
          <p class="mt-3 text-foreground">
            Six boxes of soap are missing. They were sold on Friday and not written down.
          </p>
        </.trace_step>
      </.trace>
    </div>
    """
  end
end
```

## Installation

```bash
mix moja_ui.add trace badge
```

## Usage

```heex
<.trace>
  <.trace_step id="stock-helper" icon="bot" title="The stock helper finished" duration="48 s">
    <.trace>
      <.trace_step title="Counted the boxes" />
      <.trace_step title="Compared them with the orders" />
    </.trace>
    <p class="mt-3 text-foreground">Six boxes are missing.</p>
  </.trace_step>
</.trace>
```

Several helpers are several steps in one `trace`. Each has its own `id`, so each stays open or closed by itself.

## Composition

```text
trace
└── trace_step (the helper)
    ├── trace
    │   └── trace_step (one for each step)
    └── what it found
```

## Accessibility

Put what the helper found last, in the normal text colour: it is what people look for.

## Examples

### Several helpers

Each with its task and the tools it may use. One is still at work.

```elixir
defmodule MyAppWeb.SubagentSeveral do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace label="Helpers">
        <.trace_step
          id={"#{@id}-prices"}
          icon="bot"
          title="Price helper"
          duration="21 s"
        >
          Two of the eleven prices are below cost.
        </.trace_step>
        <.trace_step
          id={"#{@id}-text"}
          icon="bot"
          status="running"
          title="Text helper"
          open
        >
          <div class="mb-3 flex flex-wrap gap-1.5">
            <.badge variant="secondary">Reads files</.badge>
            <.badge variant="outline">Cannot send</.badge>
          </div>
          <p class="mb-3">
            Write a short text about each product, in both languages.
          </p>
          <.trace>
            <.trace_step title="Read the product list" />
            <.trace_step title="Writing text 4 of 11" status="running" />
          </.trace>
        </.trace_step>
        <.trace_step icon="bot" status="pending" title="Picture helper" />
      </.trace>
    </div>
    """
  end
end
```
