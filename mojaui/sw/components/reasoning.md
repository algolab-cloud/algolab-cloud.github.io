# Reasoning

Anachofikiri msaidizi kabla ya kujibu: wazi wakati kinakuja, hukunjwa baadaye.

```elixir
defmodule MyAppWeb.ReasoningDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Collapsible
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Marker, only: [marker_content: 1]

  @impl true
  def mount(socket), do: {:ok, assign(socket, text: thought(), thinking: false, open: true)}

  @impl true
  def update(%{words: []}, socket), do: {:ok, assign(socket, thinking: false, open: false)}

  def update(%{words: [word | rest]}, socket) do
    send_update_after(socket.assigns.myself, [words: rest], 70)
    {:ok, assign(socket, text: socket.assigns.text <> word <> " ")}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("think", _params, %{assigns: %{thinking: false}} = socket) do
    send_update_after(socket.assigns.myself, [words: String.split(thought(), " ")], 200)
    {:noreply, assign(socket, text: "", thinking: true, open: true)}
  end

  def handle_event("think", _params, socket), do: {:noreply, socket}

  def handle_event("open", %{"open" => open}, socket),
    do: {:noreply, assign(socket, open: open == "true")}

  defp thought do
    "The bus leaves at 06:30 and needs four hours. The meeting starts at 11:00, so there is half an hour to spare.\n\nThe road floods in April. Then the ride took six hours last year, which is too late. The bus of the evening before is safer."
  end

  defp paragraphs(text), do: text |> String.split("\n\n") |> Enum.with_index()

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-80 w-full max-w-md flex-col gap-4 text-sm leading-relaxed">
      <.collapsible
        :let={trigger}
        id={"#{@id}-thought"}
        open={@open}
        on_open_change="open"
        target={@myself}
      >
        <.collapsible_trigger
          {trigger}
          class="flex w-fit items-center gap-2 rounded-md text-muted-foreground transition-colors hover:text-foreground"
        >
          <.icon
            name={if @thinking, do: "loader-circle", else: "circle-check"}
            class={@thinking && "animate-spin motion-reduce:animate-none"}
          />
          <.marker_content shimmer={@thinking}>
            {if @thinking,
              do: "Thinking…",
              else: "Thought for 4 seconds"}
          </.marker_content>
          <.icon
            name="chevron-right"
            class="-ms-1 transition-transform in-[[open]>summary]:rotate-90 motion-reduce:transition-none rtl:-scale-x-100"
          />
        </.collapsible_trigger>
        <.collapsible_content class="ms-2 mt-2 space-y-3 border-s ps-4 text-muted-foreground">
          <p :for={{text, i} <- paragraphs(@text)} :key={i}>{text}</p>
        </.collapsible_content>
      </.collapsible>
      <p :if={!@thinking}>
        Take the evening bus on the 13th. In April the morning one may come too late.
      </p>
      <.button
        variant="outline"
        size="sm"
        class="mt-auto self-start"
        phx-click="think"
        phx-target={@myself}
      >
        Play again
      </.button>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openReasoningDemo() Example { return &reasoningDemo{open: true} }

type reasoningDemo struct {
	started  bool
	text     string
	words    []string
	thinking bool
	open     bool
}

func (r *reasoningDemo) handle(e *Event) {
	switch e.Name {
	case "think":
		if r.thinking {
			return
		}
		r.started = true
		r.text = ""
		r.words = strings.Split(reasoningDemoThought(e.ctx), " ")
		r.thinking = true
		r.open = true
		e.after(200*time.Millisecond, "word", nil)
	case "word":
		if len(r.words) == 0 {
			r.thinking = false
			r.open = false
			return
		}
		r.text += r.words[0] + " "
		r.words = r.words[1:]
		e.after(70*time.Millisecond, "word", nil)
	case "open":
		r.open = e.get("open") == "true"
	}
}

templ (r *reasoningDemo) view() {
	{{
		text := r.text
		if !r.started {
			text = reasoningDemoThought(ctx)
		}
		paragraphs := strings.Split(text, "\n\n")
		iconName := "circle-check"
		iconClass := ""
		if r.thinking {
			iconName = "loader-circle"
			iconClass = "animate-spin motion-reduce:animate-none"
		}
	}}
	<div id="example" class="flex min-h-80 w-full max-w-md flex-col gap-4 text-sm leading-relaxed">
		@ui.Collapsible(ui.CollapsibleProps{
			ID:           "example-thought",
			Open:         r.open,
			OnOpenChange: moja.Post("open"),
		}) {
			@ui.CollapsibleTrigger(ui.CollapsibleTriggerProps{
				For:          "example-thought",
				Open:         r.open,
				OnOpenChange: moja.Post("open"),
				Class:        "flex w-fit items-center gap-2 rounded-md text-muted-foreground transition-colors hover:text-foreground",
			}) {
				@ui.Icon(ui.IconProps{Name: iconName, Class: iconClass})
				@ui.MarkerContent(ui.MarkerContentProps{Shimmer: r.thinking}) {
					if r.thinking {
						Thinking…
					} else {
						Thought for 4 seconds
					}
				}
				@ui.Icon(ui.IconProps{
					Name:  "chevron-right",
					Class: "-ms-1 transition-transform in-[[open]>summary]:rotate-90 motion-reduce:transition-none rtl:-scale-x-100",
				})
			}
			@ui.CollapsibleContent(ui.PartProps{Class: "ms-2 mt-2 space-y-3 border-s ps-4 text-muted-foreground"}) {
				for _, p := range paragraphs {
					<p>{ p }</p>
				}
			}
		}
		if !r.thinking {
			<p>
				Take the evening bus on the 13th. In April the morning one may come too late.
			</p>
		}
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Class:   "mt-auto self-start",
			Attrs:   moja.OnClick(moja.Post("think")),
		}) {
			Play again
		}
	</div>
}

func reasoningDemoThought(ctx context.Context) string {
	return "The bus leaves at 06:30 and needs four hours. The meeting starts at 11:00, so there is half an hour to spare.\n\nThe road floods in April. Then the ride took six hours last year, which is too late. The bus of the evening before is safer."
}
```

## Usakinishaji

```bash
mix moja_ui.add collapsible marker trace
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.collapsible :let={trigger} id="thought" open={@open} on_open_change="open">
  <.collapsible_trigger {trigger}>
    <.marker_content shimmer={@thinking}>
      {if @thinking, do: "Anafikiri…", else: "Alifikiri kwa sekunde 4"}
    </.marker_content>
  </.collapsible_trigger>
  <.collapsible_content class="space-y-3 text-muted-foreground">
    <p :for={{text, i} <- Enum.with_index(@thoughts)} :key={i}>{text}</p>
  </.collapsible_content>
</.collapsible>
```

Seva hushika `open`: kweli kufikiri kunapoanza, si kweli jibu linapoanza. Mtu akiifungua au kuifunga, `on_open_change` husikia, na kuanzia hapo ni uamuzi wake.

Kwenye mazungumzo ya zamani, `trace_step` iliyokunjwa inatosha.

## Muundo

```text
collapsible
├── collapsible_trigger
└── collapsible_content
```

## Ufikikaji

Mawazo hayatangazwi yanapokuja. Anayeyataka hufungua kitufe na kusoma.

## Mifano

### Kwenye mazungumzo ya zamani

Wazo lililokamilika ni hatua moja ya `trace`, iliyokunjwa, pamoja na muda wake.

```elixir
defmodule MyAppWeb.ReasoningFolded do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Trace

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-md">
      <.trace>
        <.trace_step id={"#{@id}-thought"} title="Thought" duration="12 s">
          Two suppliers have the part. One is cheaper, the other delivers this week. The machine stands still, so days cost more than the part.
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

templ reasoningFolded() {
	<div id="example" class="w-full max-w-md">
		@ui.Trace(ui.TraceProps{}) {
			@ui.TraceStep(ui.TraceStepProps{
				ID:       "example-thought",
				Title:    "Thought",
				Duration: "12 s",
				Content:  reasoningFoldedText(),
			})
		}
	</div>
}

templ reasoningFoldedText() {
	Two suppliers have the part. One is cheaper, the other delivers this week. The machine stands still, so days cost more than the part.
}
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `collapsible` na `trace`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
