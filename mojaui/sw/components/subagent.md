# Subagent

Kazi ya msaidizi mdogo aliyeitwa na msaidizi, pamoja na hatua zake na alichogundua.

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

## Usakinishaji

```bash
mix moja_ui.add trace badge
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.trace>
  <.trace_step id="stock-helper" icon="bot" title="Msaidizi wa stoo amemaliza" duration="sek. 48">
    <.trace>
      <.trace_step title="Alihesabu maboksi" />
      <.trace_step title="Aliyalinganisha na oda" />
    </.trace>
    <p class="mt-3 text-foreground">Maboksi sita hayapo.</p>
  </.trace_step>
</.trace>
```

Wasaidizi kadhaa ni hatua kadhaa ndani ya `trace` moja. Kila mmoja ana `id` yake, kwa hiyo kila mmoja hubaki wazi au amefungwa peke yake.

## Muundo

```text
trace
└── trace_step (msaidizi mdogo)
    ├── trace
    │   └── trace_step (moja kwa kila hatua)
    └── alichogundua
```

## Ufikikaji

Weka mwishoni alichogundua msaidizi, kwa rangi ya kawaida ya maandishi: ndicho watu wanachotafuta.

## Mifano

### Wasaidizi kadhaa

Kila mmoja ana kazi yake na zana anazoruhusiwa kutumia. Mmoja bado anafanya kazi.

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

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `trace` na `badge`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
