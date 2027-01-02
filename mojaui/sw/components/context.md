# Context

Huonyesha kiasi kilichotumika cha kile ambacho msaidizi anaweza kukumbuka.

```elixir
defmodule MyAppWeb.ContextDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Popover
  import MyAppWeb.Components.UI.Progress

  @limit 200_000

  @impl true
  def render(assigns) do
    parts = [
      {"Messages", 31_400},
      {"Files", 12_250},
      {"Instructions", 4_350}
    ]

    used = parts |> Enum.map(&elem(&1, 1)) |> Enum.sum()

    assigns =
      assign(assigns,
        parts: parts,
        used: used,
        limit: @limit,
        percent: round(used * 100 / @limit)
      )

    ~H"""
    <div id={@id}>
      <.popover id={"#{@id}-context"}>
        <.popover_trigger for={"#{@id}-context"} size="sm">
          {gettext("%{percent}% of the context", percent: @percent)}
        </.popover_trigger>
        <.popover_content for={"#{@id}-context"} class="grid w-64 gap-3">
          <.popover_header>
            <.popover_title for={"#{@id}-context"}>Context</.popover_title>
            <.popover_description for={"#{@id}-context"}>
              {gettext("%{used} of %{limit} tokens",
                used: number(@used),
                limit: number(@limit)
              )}
            </.popover_description>
          </.popover_header>
          <.progress value={@percent} label="Context used" />
          <dl class="grid gap-1.5 text-sm">
            <div :for={{name, tokens} <- @parts} class="flex justify-between gap-4">
              <dt class="text-muted-foreground">{name}</dt>
              <dd class="tabular-nums">{number(tokens)}</dd>
            </div>
          </dl>
        </.popover_content>
      </.popover>
    </div>
    """
  end

  defp number(n), do: n |> to_string() |> String.replace(~r/(?<=\d)(?=(\d{3})+$)/, ",")
end
```

```templ
package main

import (
	"fmt"
	"math"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ contextDemo() {
	{{
		const limit = 200_000
		parts := []struct {
			name   string
			tokens int
		}{
			{"Messages", 31_400},
			{"Files", 12_250},
			{"Instructions", 4_350},
		}
		used := 0
		for _, p := range parts {
			used += p.tokens
		}
		percent := int(math.Round(float64(used) * 100 / float64(limit)))
	}}
	<div id="example">
		@ui.Popover(ui.PopoverProps{ID: "example-context"}) {
			@ui.PopoverTrigger(ui.PopoverTriggerProps{For: "example-context", Size: "sm"}) {
				{ fmt.Sprintf("%v%% of the context", percent) }
			}
			@ui.PopoverContent(ui.PopoverContentProps{For: "example-context", Class: "grid w-64 gap-3"}) {
				@ui.PopoverHeader(ui.PartProps{}) {
					@ui.PopoverTitle(ui.PopoverPartProps{For: "example-context"}) {
						Context
					}
					@ui.PopoverDescription(ui.PopoverPartProps{For: "example-context"}) {
						{ fmt.Sprintf("%v of %v tokens", contextFormatNumber(used), contextFormatNumber(limit)) }
					}
				}
				@ui.Progress(ui.ProgressProps{Value: new(float64(percent)), Label: "Context used"})
				<dl class="grid gap-1.5 text-sm">
					for _, part := range parts {
						<div class="flex justify-between gap-4">
							<dt class="text-muted-foreground">{ part.name }</dt>
							<dd class="tabular-nums">{ contextFormatNumber(part.tokens) }</dd>
						</div>
					}
				</dl>
			}
		}
	</div>
}

func contextFormatNumber(n int) string {
	s := strconv.Itoa(n)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}
```

## Usakinishaji

```bash
mix moja_ui.add popover progress
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.popover id="context">
  <.popover_trigger for="context" size="sm">24% ya muktadha</.popover_trigger>
  <.popover_content for="context" class="grid w-64 gap-3">
    <.popover_title for="context">Muktadha</.popover_title>
    <.progress value={24} label="Muktadha uliotumika" />
  </.popover_content>
</.popover>
```

Chukua namba kutoka kwenye jibu la modeli yako, usizikisie. Onyesha gharama ukiwa unaijua tu.

## Muundo

```text
popover
├── popover_trigger
└── popover_content
    ├── popover_header
    └── progress
```

## Ufikikaji

Hufunguka kwa kubonyeza, kwa hiyo hufanya kazi kwa kidole na kwa kibodi. Asilimia imeandikwa kwenye kitufe, si mchoro tu.

## Mifano

### Karibu kujaa

Karibu na kikomo, sema hivyo kwenye ukurasa na utoe msaada, kabla jibu halijakatika.

```elixir
defmodule MyAppWeb.ContextNearlyFull do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Progress

  @impl true
  def mount(socket), do: {:ok, assign(socket, percent: 94)}

  @impl true
  def handle_event("shorten", _params, socket), do: {:noreply, assign(socket, percent: 21)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-3 text-sm">
      <div class="flex items-center justify-between gap-4">
        <p role="status">
          {if @percent > 90,
            do:
              gettext("The conversation is nearly full: %{percent}%", percent: @percent),
            else: gettext("There is room again: %{percent}% is used", percent: @percent)}
        </p>
        <.button
          variant="outline"
          size="sm"
          disabled={@percent <= 90}
          phx-click="shorten"
          phx-target={@myself}
        >
          Shorten it
        </.button>
      </div>
      <.progress value={@percent} label="Context used" />
      <p class="text-muted-foreground">
        The assistant sums up the older messages. You can still read them all.
      </p>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openContextNearlyFull() Example { return &contextNearlyFull{percent: 94} }

type contextNearlyFull struct {
	percent int
}

func (c *contextNearlyFull) handle(e *Event) {
	if e.Name == "shorten" {
		c.percent = 21
	}
}

templ (c *contextNearlyFull) view() {
	<div id="example" class="grid w-full max-w-md gap-3 text-sm">
		<div class="flex items-center justify-between gap-4">
			<p role="status">
				if c.percent > 90 {
					{ fmt.Sprintf("The conversation is nearly full: %v%%", c.percent) }
				} else {
					{ fmt.Sprintf("There is room again: %v%% is used", c.percent) }
				}
			</p>
			@ui.Button(ui.ButtonProps{
				Variant:  "outline",
				Size:     "sm",
				Disabled: c.percent <= 90,
				Attrs:    moja.OnClick(moja.Post("shorten")),
			}) {
				Shorten it
			}
		</div>
		@ui.Progress(ui.ProgressProps{Value: new(float64(c.percent)), Label: "Context used"})
		<p class="text-muted-foreground">
			The assistant sums up the older messages. You can still read them all.
		</p>
	</div>
}
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `popover` na `progress`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
