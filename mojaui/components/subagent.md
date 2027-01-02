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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ subagentDemo() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-helper",
				Icon:     "bot",
				Title:    "The stock helper finished",
				Duration: "48 s",
				Open:     true,
				Content:  subagentDemoBody(),
			})
		}
	</div>
}

templ subagentDemoBody() {
	@ui.Trace(ui.TraceProps{}) {
		@ui.TraceStep(ui.TraceStepProps{Title: "Counted the boxes in the store room"})
		@ui.TraceStep(ui.TraceStepProps{Title: "Compared them with the orders"})
	}
	<p class="mt-3 text-foreground">
		Six boxes of soap are missing. They were sold on Friday and not written down.
	</p>
}
```

## Installation

```bash
mix moja_ui.add trace badge
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import "github.com/algolab-cloud/mojaui/go/ui"

templ subagentSeveral() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{Label: "Helpers"}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-prices",
				Icon:     "bot",
				Title:    "Price helper",
				Duration: "21 s",
				Content:  subagentSeveralPrices(),
			})
			@ui.TraceStep(ui.TraceStepProps{
				ID:      "example-text",
				Icon:    "bot",
				Status:  "running",
				Title:   "Text helper",
				Open:    true,
				Content: subagentSeveralText(),
			})
			@ui.TraceStep(ui.TraceStepProps{
				Icon:   "bot",
				Status: "pending",
				Title:  "Picture helper",
			})
		}
	</div>
}

templ subagentSeveralPrices() {
	Two of the eleven prices are below cost.
}

templ subagentSeveralText() {
	<div class="mb-3 flex flex-wrap gap-1.5">
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Reads files
		}
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			Cannot send
		}
	</div>
	<p class="mb-3">
		Write a short text about each product, in both languages.
	</p>
	@ui.Trace(ui.TraceProps{}) {
		@ui.TraceStep(ui.TraceStepProps{Title: "Read the product list"})
		@ui.TraceStep(ui.TraceStepProps{Title: "Writing text 4 of 11", Status: "running"})
	}
}
```
