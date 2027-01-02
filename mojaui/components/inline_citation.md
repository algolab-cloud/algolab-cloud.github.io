# Inline Citation

A number in the text that shows the source of a sentence.

```elixir
defmodule MyAppWeb.InlineCitationDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.HoverCard

  defp sources do
    [
      %{
        n: 1,
        site: "drying.example",
        title: "Drying coffee on raised beds",
        text: "Turn the beans every hour in the first three days."
      },
      %{
        n: 2,
        site: "harvest.example",
        title: "Moisture before storage",
        text: "Beans keep best at 11 to 12% moisture."
      }
    ]
  end

  attr :id, :string, required: true
  attr :source, :map, required: true

  defp cite(assigns) do
    ~H"""
    <.hover_card id={"#{@id}-cite-#{@source.n}"} delay={200}>
      <.hover_card_trigger>
        <.badge
          variant="secondary"
          href={"##{@id}-source-#{@source.n}"}
          aria-label={
            gettext("Source %{n}: %{title}", n: @source.n, title: @source.title)
          }
          class="px-1.5"
        >
          {@source.n}
        </.badge>
      </.hover_card_trigger>
      <.hover_card_content class="grid gap-1 text-sm">
        <span class="text-xs text-muted-foreground">{@source.site}</span>
        <span class="font-medium">{@source.title}</span>
        <span class="text-muted-foreground">{@source.text}</span>
      </.hover_card_content>
    </.hover_card>
    """
  end

  @impl true
  def render(assigns) do
    [first, second] = sources()
    assigns = assign(assigns, first: first, second: second, sources: sources())

    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-6 text-sm leading-relaxed">
      <div class="grid gap-3">
        <div>
          Spread the beans in a thin layer and turn them often in the first days, when they are wettest.
          <.cite id={@id} source={@first} />
        </div>
        <div>
          Do not store them by the calendar but by what the meter says: dry enough not to mould, not so dry that they crack.
          <.cite id={@id} source={@second} />
        </div>
      </div>
      <ol class="grid gap-2 border-t pt-4 text-muted-foreground">
        <li
          :for={source <- @sources}
          id={"#{@id}-source-#{source.n}"}
          class="flex gap-2 rounded-md target:bg-muted"
        >
          <span class="tabular-nums">{source.n}.</span>
          <span class="min-w-0">
            <span class="font-medium text-foreground">{source.title}</span>, {source.site}. {source.text}
          </span>
        </li>
      </ol>
    </div>
    """
  end
end
```

```templ
package main

import (
	"fmt"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ inlineCitationDemo() {
	{{
		sources := []inlineCitationSource{
			{
				n:     1,
				site:  "drying.example",
				title: "Drying coffee on raised beds",
				text:  "Turn the beans every hour in the first three days.",
			},
			{
				n:     2,
				site:  "harvest.example",
				title: "Moisture before storage",
				text:  "Beans keep best at 11 to 12% moisture.",
			},
		}
	}}
	<div id="example" class="grid w-full max-w-md gap-6 text-sm leading-relaxed">
		<div class="grid gap-3">
			<div>
				Spread the beans in a thin layer and turn them often in the first days, when they are wettest.
				@inlineCitationCite(sources[0])
			</div>
			<div>
				Do not store them by the calendar but by what the meter says: dry enough not to mould, not so dry that they crack.
				@inlineCitationCite(sources[1])
			</div>
		</div>
		<ol class="grid gap-2 border-t pt-4 text-muted-foreground">
			for _, source := range sources {
				<li
					id={ fmt.Sprintf("example-source-%d", source.n) }
					class="flex gap-2 rounded-md target:bg-muted"
				>
					<span class="tabular-nums">{ strconv.Itoa(source.n) }.</span>
					<span class="min-w-0">
						<span class="font-medium text-foreground">{ source.title }</span>, { source.site }. { source.text }
					</span>
				</li>
			}
		</ol>
	</div>
}

type inlineCitationSource struct {
	n     int
	site  string
	title string
	text  string
}

templ inlineCitationCite(source inlineCitationSource) {
	@ui.HoverCard(ui.HoverCardProps{ID: fmt.Sprintf("example-cite-%d", source.n), Delay: new(200)}) {
		@ui.HoverCardTrigger(ui.PartProps{}) {
			@ui.Badge(ui.BadgeProps{
				Variant: "secondary",
				Href:    fmt.Sprintf("#example-source-%d", source.n),
				Class:   "px-1.5",
				Attrs: templ.Attributes{
					"aria-label": fmt.Sprintf("Source %v: %v", source.n, source.title),
				},
			}) {
				{ strconv.Itoa(source.n) }
			}
		}
		@ui.HoverCardContent(ui.HoverCardContentProps{Class: "grid gap-1 text-sm"}) {
			<span class="text-xs text-muted-foreground">{ source.site }</span>
			<span class="font-medium">{ source.title }</span>
			<span class="text-muted-foreground">{ source.text }</span>
		}
	}
}
```

## Installation

```bash
mix moja_ui.add hover_card badge
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<div>
  Turn the beans often in the first days.
  <.hover_card id="cite-1">
    <.hover_card_trigger>
      <.badge variant="secondary" href="#source-1" aria-label="Source 1: Drying coffee">1</.badge>
    </.hover_card_trigger>
    <.hover_card_content>Drying coffee on raised beds</.hover_card_content>
  </.hover_card>
</div>
```

Keep a list of the sources under the text. The number is a link to it, so nothing is lost where nothing can hover.

Put the sentence in a `div`. The card is a `div` too, and a browser ends a `p` where one begins.

## Composition

```text
hover_card
├── hover_card_trigger
│   └── badge (a link to the source)
└── hover_card_content
```

## Accessibility

A number alone says nothing: name the link by its source with `aria-label`.
