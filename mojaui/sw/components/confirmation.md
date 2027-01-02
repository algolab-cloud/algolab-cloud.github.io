# Confirmation

Humwomba mtu aruhusu au akatae jambo kabla msaidizi hajalifanya.

```elixir
defmodule MyAppWeb.ConfirmationDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Trace

  @impl true
  def mount(socket), do: {:ok, assign(socket, answer: nil)}

  @impl true
  def handle_event("answer", %{"answer" => answer}, socket) when answer in ~w(yes no),
    do: {:noreply, assign(socket, answer: answer)}

  def handle_event("again", _params, socket), do: {:noreply, assign(socket, answer: nil)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex min-h-44 w-full max-w-lg flex-col justify-center gap-4">
      <.item :if={!@answer} variant="outline" size="sm" role="group" aria-labelledby={"#{@id}-what"}>
        <.item_media variant="icon"><.icon name="mail" /></.item_media>
        <.item_content class="basis-52">
          <.item_title id={"#{@id}-what"}>
            Send 14 reminders by e-mail?
          </.item_title>
          <.item_description>
            To customers with an invoice older than 30 days.
          </.item_description>
        </.item_content>
        <.item_actions class="ms-auto">
          <.button
            variant="outline"
            size="sm"
            phx-click="answer"
            phx-value-answer="no"
            phx-target={@myself}
          >
            Refuse
          </.button>
          <.button size="sm" phx-click="answer" phx-value-answer="yes" phx-target={@myself}>
            Allow
          </.button>
        </.item_actions>
      </.item>

      <div
        :if={@answer}
        id={"#{@id}-answer"}
        tabindex="-1"
        phx-mounted={JS.focus()}
        class="w-fit rounded-md"
      >
        <.trace>
          <.trace_step
            icon="mail"
            status={if @answer == "yes", do: "done", else: "skipped"}
            title={
              if @answer == "yes",
                do: "Sent 14 reminders",
                else: "Refused: nothing was sent"
            }
          />
        </.trace>
      </div>
      <.button
        :if={@answer}
        variant="ghost"
        size="sm"
        class="self-start"
        phx-click="again"
        phx-target={@myself}
      >
        Ask again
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
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openConfirmationDemo() Example { return &confirmationDemo{} }

type confirmationDemo struct {
	answer string
}

func (c *confirmationDemo) handle(e *Event) {
	switch e.Name {
	case "answer":
		a := e.get("answer")
		if a == "yes" || a == "no" {
			c.answer = a
		}
	case "again":
		c.answer = ""
	}
}

templ (c *confirmationDemo) view() {
	{{
		status := "skipped"
		title := "Refused: nothing was sent"
		if c.answer == "yes" {
			status = "done"
			title = "Sent 14 reminders"
		}
	}}
	<div id="example" class="flex min-h-44 w-full max-w-lg flex-col justify-center gap-4">
		if c.answer == "" {
			@ui.Item(ui.ItemProps{
				Variant: "outline",
				Size:    "sm",
				Attrs:   templ.Attributes{"role": "group", "aria-labelledby": "example-what"},
			}) {
				@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "mail"})
				}
				@ui.ItemContent(ui.PartProps{Class: "basis-52"}) {
					@ui.ItemTitle(ui.PartProps{Attrs: templ.Attributes{"id": "example-what"}}) {
						Send 14 reminders by e-mail?
					}
					@ui.ItemDescription(ui.PartProps{}) {
						To customers with an invoice older than 30 days.
					}
				}
				@ui.ItemActions(ui.PartProps{Class: "ms-auto"}) {
					@ui.Button(ui.ButtonProps{
						Variant: "outline",
						Size:    "sm",
						Attrs:   moja.Attrs(moja.OnClick(moja.Post("answer")), templ.Attributes{"phx-value-answer": "no"}),
					}) {
						Refuse
					}
					@ui.Button(ui.ButtonProps{
						Size:  "sm",
						Attrs: moja.Attrs(moja.OnClick(moja.Post("answer")), templ.Attributes{"phx-value-answer": "yes"}),
					}) {
						Allow
					}
				}
			}
		} else {
			<div
				id="example-answer"
				tabindex="-1"
				{ moja.On("mounted", moja.Focus(""))... }
				class="w-fit rounded-md"
			>
				@ui.Trace(ui.TraceProps{}) {
					@ui.TraceStep(ui.TraceStepProps{
						Icon:   "mail",
						Status: status,
						Title:  title,
					})
				}
			</div>
			@ui.Button(ui.ButtonProps{
				Variant: "ghost",
				Size:    "sm",
				Class:   "self-start",
				Attrs:   moja.OnClick(moja.Post("again")),
			}) {
				Ask again
			}
		}
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add item button trace
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.item variant="outline" size="sm" role="group" aria-labelledby="ask-title">
  <.item_content>
    <.item_title id="ask-title">Nitume vikumbusho 14 kwa barua pepe?</.item_title>
    <.item_description>Kwa wateja wenye ankara ya zamani.</.item_description>
  </.item_content>
  <.item_actions>
    <.button variant="outline" size="sm" phx-click="answer" phx-value-answer="no">Kataa</.button>
    <.button size="sm" phx-click="answer" phx-value-answer="yes">Ruhusu</.button>
  </.item_actions>
</.item>
```

Uliza kwenye seva na usubiri huko: msaidizi asiendelee hadi jibu lifike. Kagua nani anajibu, kama kwa tukio lingine lolote.

Baada ya jibu, onyesha `trace_step` mahali hapo hapo. Tumia hali ya `skipped` kwa kilichokataliwa.

## Muundo

```text
item
├── item_media
├── item_content
│   ├── item_title
│   └── item_description
└── item_actions
    └── button
trace_step (baada ya jibu)
```

## Ufikikaji

Swali ndilo jina la kundi, kwa hiyo vitufe husomwa pamoja nalo. Vitufe vikitoweka, hamishia kitovu kwenye matokeo, kama mfano unavyofanya.

## Mifano

### Pamoja na kitakachoendeshwa

Onyesha amri yenyewe, si muhtasari wake. Chaguo la kutouliza tena ni la mazungumzo haya tu.

```elixir
defmodule MyAppWeb.ConfirmationDetails do
  use MyAppWeb, :live_component

  # The colours in the preview come from this site's own highlighter. For
  # colours in your app, give code_block a `highlight` function.

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Checkbox
  import MyAppWeb.Components.UI.CodeBlock
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Item
  import MyAppWeb.Components.UI.Label

  @impl true
  def mount(socket), do: {:ok, assign(socket, said: nil)}

  @impl true
  def handle_event("answer", %{"answer" => "yes"} = params, socket) do
    said =
      if params["always"] == "true",
        do: "Allowed, and it will not ask again here.",
        else: "Allowed this once."

    {:noreply, assign(socket, said: said)}
  end

  def handle_event("answer", _params, socket),
    do: {:noreply, assign(socket, said: "Refused. Nothing ran.")}

  @impl true
  def render(assigns) do
    ~H"""
    <form id={@id} phx-submit="answer" phx-target={@myself} class="w-full max-w-lg space-y-3">
      <.item variant="outline" size="sm" role="group" aria-labelledby={"#{@id}-what"}>
        <.item_media variant="icon"><.icon name="terminal" /></.item_media>
        <.item_content>
          <.item_title id={"#{@id}-what"}>
            Run this command?
          </.item_title>
          <.item_description>
            It removes the old exports, 214 files.
          </.item_description>
        </.item_content>
        <.item_footer class="flex-col items-stretch gap-3">
          <.code_block
            id={"#{@id}-command"}
            code="rm -r exports/2024"
            language="bash"
            copy={false}
          />
          <div class="flex flex-wrap items-center gap-2">
            <.checkbox id={"#{@id}-always"} name="always" />
            <.label for={"#{@id}-always"} class="me-auto font-normal">
              Do not ask again for this command
            </.label>
            <div class="ms-auto flex gap-2">
              <.button type="submit" name="answer" value="no" variant="outline" size="sm">
                Refuse
              </.button>
              <.button type="submit" name="answer" value="yes" variant="destructive" size="sm">
                Run it
              </.button>
            </div>
          </div>
        </.item_footer>
      </.item>
      <p role="status" class="min-h-5 text-sm text-muted-foreground">{@said}</p>
    </form>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openConfirmationDetails() Example { return &confirmationDetails{} }

type confirmationDetails struct {
	said string
}

func (c *confirmationDetails) handle(e *Event) {
	if e.Name != "answer" {
		return
	}
	if e.get("answer") == "yes" {
		if e.get("always") == "true" {
			c.said = "Allowed, and it will not ask again here."
		} else {
			c.said = "Allowed this once."
		}
	} else {
		c.said = "Refused. Nothing ran."
	}
}

templ (c *confirmationDetails) view() {
	<form id="example" { moja.On("submit", moja.Post("answer"))... } class="w-full max-w-lg space-y-3">
		@ui.Item(ui.ItemProps{
			Variant: "outline",
			Size:    "sm",
			Attrs:   templ.Attributes{"role": "group", "aria-labelledby": "example-what"},
		}) {
			@ui.ItemMedia(ui.ItemMediaProps{Variant: "icon"}) {
				@ui.Icon(ui.IconProps{Name: "terminal"})
			}
			@ui.ItemContent(ui.PartProps{}) {
				@ui.ItemTitle(ui.PartProps{Attrs: templ.Attributes{"id": "example-what"}}) {
					Run this command?
				}
				@ui.ItemDescription(ui.PartProps{}) {
					It removes the old exports, 214 files.
				}
			}
			@ui.ItemFooter(ui.PartProps{Class: "flex-col items-stretch gap-3"}) {
				@ui.CodeBlock(ui.CodeBlockProps{
					ID:       "example-command",
					Code:     "rm -r exports/2024",
					Language: "bash",
					Lines:    confirmationDetailsCommandLines,
					HideCopy: true,
				})
				<div class="flex flex-wrap items-center gap-2">
					@ui.Checkbox(ui.CheckboxProps{Control: ui.Control{ID: "example-always", Name: "always"}})
					@ui.Label(ui.LabelProps{For: "example-always", Class: "me-auto font-normal"}) {
						Do not ask again for this command
					}
					<div class="ms-auto flex gap-2">
						@ui.Button(ui.ButtonProps{
							Type:    "submit",
							Variant: "outline",
							Size:    "sm",
							Attrs:   templ.Attributes{"name": "answer", "value": "no"},
						}) {
							Refuse
						}
						@ui.Button(ui.ButtonProps{
							Type:    "submit",
							Variant: "destructive",
							Size:    "sm",
							Attrs:   templ.Attributes{"name": "answer", "value": "yes"},
						}) {
							Run it
						}
					</div>
				</div>
			}
		}
		<p role="status" class="min-h-5 text-sm text-muted-foreground">{ c.said }</p>
	</form>
}

var confirmationDetailsCommandLines = [][]ui.CodeToken{
	{
		{Class: "hl-f", Text: "rm"},
		{Class: "hl-n", Text: " -r"},
		{Text: " exports/2024"},
	},
}
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `item`, `button` na `trace`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
