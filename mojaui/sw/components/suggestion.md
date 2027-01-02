# Suggestion

Maandishi mafupi ambayo mtu anaweza kumtumia msaidizi kwa bonyezo moja.

```elixir
defmodule MyAppWeb.SuggestionDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, sent: nil)}

  @impl true
  def handle_event("ask", %{"prompt" => text}, socket), do: {:noreply, assign(socket, sent: text)}

  defp suggestions do
    [
      "Who has not paid yet?",
      "Best seller this month",
      "Draft an offer for a school",
      "What runs out next week?"
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <ul
        aria-label="Suggestions"
        class="-m-1 flex gap-2 overflow-x-auto p-1 [scrollbar-width:none]"
      >
        <li :for={text <- suggestions()} class="shrink-0">
          <.button
            variant="outline"
            size="sm"
            phx-click="ask"
            phx-value-prompt={text}
            phx-target={@myself}
          >
            {text}
          </.button>
        </li>
      </ul>
      <.prompt_input id={"#{@id}-ask"} on_submit="ask" target={@myself} />
      <p role="status" class="min-h-5 text-sm text-muted-foreground">
        {@sent && gettext("Sent: %{text}", text: @sent)}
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

func openSuggestionDemo() Example { return &suggestionDemo{} }

type suggestionDemo struct {
	sent string
}

func (s *suggestionDemo) handle(e *Event) {
	if e.Name == "ask" {
		s.sent = e.get("prompt")
	}
}

templ (s *suggestionDemo) view() {
	{{
		suggestions := []string{
			"Who has not paid yet?",
			"Best seller this month",
			"Draft an offer for a school",
			"What runs out next week?",
		}
	}}
	<div id="example" class="grid w-full max-w-lg gap-3">
		<ul
			aria-label="Suggestions"
			class="-m-1 flex gap-2 overflow-x-auto p-1 [scrollbar-width:none]"
		>
			for _, text := range suggestions {
				<li class="shrink-0">
					@ui.Button(ui.ButtonProps{
						Variant: "outline",
						Size:    "sm",
						Attrs:   moja.Attrs(moja.OnClick(moja.Post("ask")), templ.Attributes{"phx-value-prompt": text}),
					}) {
						{ text }
					}
				</li>
			}
		</ul>
		@ui.PromptInput(ui.PromptInputProps{
			Control:  ui.Control{ID: "example-ask"},
			OnSubmit: moja.Post("ask"),
		})
		<p role="status" class="min-h-5 text-sm text-muted-foreground">
			if s.sent != "" {
				{ fmt.Sprintf("Sent: %v", s.sent) }
			}
		</p>
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add button prompt_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<ul aria-label="Mapendekezo" class="flex gap-2 overflow-x-auto">
  <li :for={text <- @suggestions} class="shrink-0">
    <.button variant="outline" size="sm" phx-click="ask" phx-value-prompt={text}>{text}</.button>
  </li>
</ul>
<.prompt_input id="ask" on_submit="ask" />
```

Kwa `phx-value-prompt`, pendekezo hutuma tukio lile lile la sehemu ya kuandikia, kwa hiyo `handle_event` moja hutosha. Kuweka maandishi kwenye sehemu badala ya kutuma, weka `value` ya `prompt_input`.

## Muundo

```text
orodha
└── button
prompt_input
```

## Ufikikaji

Yako ndani ya orodha yenye jina, kwa hiyo kisoma skrini husema yako mangapi.

## Mifano

### Baada ya jibu

Ambayo watu huuliza baadaye, chini ya jibu la mwisho.

```elixir
defmodule MyAppWeb.SuggestionFollowUp do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon

  @impl true
  def mount(socket), do: {:ok, assign(socket, sent: nil)}

  @impl true
  def handle_event("ask", %{"prompt" => text}, socket), do: {:noreply, assign(socket, sent: text)}

  defp questions do
    [
      "And compared with last year?",
      "Which day was the best?",
      "Put it in a table"
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-md gap-4 text-sm">
      <p class="leading-relaxed">
        The market stall sold 312 baskets in May, more than in any month before.
      </p>
      <ul aria-label="Ask next" class="divide-y border-y">
        <li :for={text <- questions()}>
          <.button
            variant="ghost"
            class="w-full justify-between rounded-none px-1 font-normal"
            phx-click="ask"
            phx-value-prompt={text}
            phx-target={@myself}
          >
            {text}
            <.icon name="arrow-up" class="text-muted-foreground" />
          </.button>
        </li>
      </ul>
      <p role="status" class="min-h-5 text-muted-foreground">
        {@sent && gettext("Sent: %{text}", text: @sent)}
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

func openSuggestionFollowUp() Example { return &suggestionFollowUp{} }

type suggestionFollowUp struct {
	sent string
}

func (s *suggestionFollowUp) handle(e *Event) {
	if e.Name == "ask" {
		s.sent = e.get("prompt")
	}
}

templ (s *suggestionFollowUp) view() {
	{{
		questions := []string{
			"And compared with last year?",
			"Which day was the best?",
			"Put it in a table",
		}
	}}
	<div id="example" class="grid w-full max-w-md gap-4 text-sm">
		<p class="leading-relaxed">
			The market stall sold 312 baskets in May, more than in any month before.
		</p>
		<ul aria-label="Ask next" class="divide-y border-y">
			for _, text := range questions {
				<li>
					@ui.Button(ui.ButtonProps{
						Variant: "ghost",
						Class:   "w-full justify-between rounded-none px-1 font-normal",
						Attrs:   moja.Attrs(moja.OnClick(moja.Post("ask")), templ.Attributes{"phx-value-prompt": text}),
					}) {
						{ text }
						@ui.Icon(ui.IconProps{Name: "arrow-up", Class: "text-muted-foreground"})
					}
				</li>
			}
		</ul>
		<p role="status" class="min-h-5 text-muted-foreground">
			if s.sent != "" {
				{ fmt.Sprintf("Sent: %v", s.sent) }
			}
		</p>
	</div>
}
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `button` na `prompt_input`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
