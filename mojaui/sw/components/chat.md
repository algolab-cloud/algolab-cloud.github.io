# Chat

Mazungumzo na msaidizi ambaye majibu yake hutiririka kutoka kwenye seva, pamoja na kitufe cha kusimamisha.

```elixir
defmodule MyAppWeb.ChatDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.MessageScroller
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket) do
    turns = [
      %{id: 1, role: "user", text: "When is the shop quietest?"},
      %{
        id: 2,
        role: "assistant",
        text: "On Tuesdays, between 14:00 and 16:00."
      }
    ]

    {:ok, assign(socket, turns: turns, answering: nil, said: nil)}
  end

  # The next words of the answer. A word for an answer that was stopped is late,
  # and is dropped.
  @impl true
  def update(%{words: {id, words}}, %{assigns: %{answering: id}} = socket) do
    {:ok, write(socket, words)}
  end

  def update(%{words: _late}, socket), do: {:ok, socket}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("ask", %{"prompt" => text}, %{assigns: %{answering: nil}} = socket) do
    id = length(socket.assigns.turns) + 1

    turns =
      socket.assigns.turns ++
        [%{id: id, role: "user", text: text}, %{id: id + 1, role: "assistant", text: ""}]

    said = "The assistant is answering."

    {:noreply,
     socket
     |> assign(turns: turns, answering: id + 1, said: said)
     |> write(String.split(answer(), " "))}
  end

  def handle_event("ask", _params, socket), do: {:noreply, socket}

  def handle_event("stop", _params, socket) do
    {:noreply,
     assign(socket, answering: nil, said: "The answer was stopped.")}
  end

  defp write(socket, []),
    do: assign(socket, answering: nil, said: "The answer is ready.")

  defp write(%{assigns: %{answering: id}} = socket, [word | rest]) do
    send_update_after(socket.assigns.myself, [words: {id, rest}], 60)

    turns =
      Enum.map(socket.assigns.turns, fn turn ->
        if turn.id == id, do: %{turn | text: turn.text <> word <> " "}, else: turn
      end)

    assign(socket, :turns, turns)
  end

  defp answer do
    "This answer was written in advance: the example has no assistant behind it.\n\nYours sends its words here as they come. Only the paragraph that grows goes to the page, so a long answer stays quick."
  end

  defp paragraphs(text), do: text |> String.split("\n\n") |> Enum.with_index()

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex h-128 w-full flex-col">
      <.message_scroller id={"#{@id}-scroller"} anchor_turns class="min-h-0 flex-1">
        <.message_scroller_viewport aria-label="Conversation">
          <.message_scroller_content announce={false} class="mx-auto w-full max-w-xl gap-6 p-4">
            <.message_scroller_item
              :for={turn <- @turns}
              :key={turn.id}
              id={"#{@id}-turn-#{turn.id}"}
              scroll_anchor={turn.role == "user"}
            >
              <.message align={if turn.role == "user", do: "end", else: "start"}>
                <.message_content>
                  <.bubble variant={if turn.role == "user", do: "muted", else: "ghost"}>
                    <.bubble_content class="space-y-3">
                      <p :for={{text, i} <- paragraphs(turn.text)} :key={i}>{text}</p>
                    </.bubble_content>
                  </.bubble>
                </.message_content>
              </.message>
            </.message_scroller_item>
          </.message_scroller_content>
        </.message_scroller_viewport>
        <.message_scroller_button />
      </.message_scroller>
      <p role="status" class="sr-only">{@said}</p>
      <div class="mx-auto w-full max-w-xl p-4 pt-0">
        <.prompt_input
          id={"#{@id}-ask"}
          on_submit="ask"
          on_stop="stop"
          target={@myself}
          busy={@answering != nil}
          placeholder="Ask about the shop…"
        />
      </div>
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
	"fmt"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openChatDemo() Example { return &chatDemo{} }

type chatDemo struct {
	added     []chatDemoTurn
	answering int
	words     []string
	said      string
}

func (c *chatDemo) write(e *Event, id int) {
	if len(c.words) == 0 {
		c.answering = 0
		c.said = "The answer is ready."
		return
	}
	word := c.words[0]
	c.words = c.words[1:]
	for i := range c.added {
		if c.added[i].id == id {
			c.added[i].text += word + " "
			break
		}
	}
	e.after(60*time.Millisecond, "word", map[string]any{"id": id})
}

func (c *chatDemo) handle(e *Event) {
	switch e.Name {
	case "ask":
		if c.answering != 0 {
			return
		}
		id := 2 + len(c.added) + 1
		c.added = append(c.added,
			chatDemoTurn{id: id, role: "user", text: e.get("prompt")},
			chatDemoTurn{id: id + 1, role: "assistant", text: ""},
		)
		c.answering = id + 1
		c.said = "The assistant is answering."
		c.words = strings.Split(chatDemoAnswer(e.ctx), " ")
		c.write(e, id+1)
	case "word":
		if e.int("id") == c.answering && c.answering != 0 {
			c.write(e, c.answering)
		}
	case "stop":
		c.answering = 0
		c.words = nil
		c.said = "The answer was stopped."
	}
}

templ (c *chatDemo) view() {
	{{
		turns := make([]chatDemoTurn, 0, 2+len(c.added))
		turns = append(turns,
			chatDemoTurn{id: 1, role: "user", text: "When is the shop quietest?"},
			chatDemoTurn{id: 2, role: "assistant", text: "On Tuesdays, between 14:00 and 16:00."},
		)
		turns = append(turns, c.added...)
	}}
	<div id="example" class="flex h-128 w-full flex-col">
		@ui.MessageScroller(ui.MessageScrollerProps{ID: "example-scroller", AnchorTurns: true, Class: "min-h-0 flex-1"}) {
			@ui.MessageScrollerViewport(ui.PartProps{Attrs: templ.Attributes{"aria-label": "Conversation"}}) {
				@ui.MessageScrollerContent(ui.MessageScrollerContentProps{NoAnnounce: true, Class: "mx-auto w-full max-w-xl gap-6 p-4"}) {
					for _, turn := range turns {
						@ui.MessageScrollerItem(ui.MessageScrollerItemProps{
							ID:           fmt.Sprintf("example-turn-%d", turn.id),
							ScrollAnchor: turn.role == "user",
						}) {
							@ui.Message(ui.MessageProps{Align: chatDemoAlign(turn.role)}) {
								@ui.MessageContent(ui.PartProps{}) {
									@ui.Bubble(ui.BubbleProps{Variant: chatDemoVariant(turn.role)}) {
										@ui.BubbleContent(ui.BubbleContentProps{Class: "space-y-3"}) {
											for _, p := range strings.Split(turn.text, "\n\n") {
												<p>{ p }</p>
											}
										}
									}
								}
							}
						}
					}
				}
			}
			@ui.MessageScrollerButton(ui.MessageScrollerButtonProps{})
		}
		<p role="status" class="sr-only">{ c.said }</p>
		<div class="mx-auto w-full max-w-xl p-4 pt-0">
			@ui.PromptInput(ui.PromptInputProps{
				Control:     ui.Control{ID: "example-ask"},
				OnSubmit:    moja.Post("ask"),
				OnStop:      moja.Post("stop"),
				Busy:        c.answering != 0,
				Placeholder: "Ask about the shop…",
			})
		</div>
	</div>
}

type chatDemoTurn struct {
	id   int
	role string
	text string
}

func chatDemoAnswer(ctx context.Context) string {
	return "This answer was written in advance: the example has no assistant behind it.\n\nYours sends its words here as they come. Only the paragraph that grows goes to the page, so a long answer stays quick."
}

func chatDemoAlign(role string) string {
	if role == "user" {
		return "end"
	}
	return "start"
}

func chatDemoVariant(role string) string {
	if role == "user" {
		return "muted"
	}
	return "ghost"
}
```

## Usakinishaji

```bash
mix moja_ui.add message_scroller message bubble prompt_input
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

```heex
<.message_scroller id="chat" class="h-96">
  <.message_scroller_viewport aria-label="Mazungumzo">
    <.message_scroller_content announce={false}>
      <.message_scroller_item :for={turn <- @turns} :key={turn.id} id={"turn-#{turn.id}"}>
        <.message align={if turn.role == "user", do: "end", else: "start"}>
          <.message_content>
            <.bubble variant={if turn.role == "user", do: "muted", else: "ghost"}>
              <.bubble_content class="space-y-3">
                <p :for={{text, i} <- Enum.with_index(turn.paragraphs)} :key={i}>{text}</p>
              </.bubble_content>
            </.bubble>
          </.message_content>
        </.message>
      </.message_scroller_item>
    </.message_scroller_content>
  </.message_scroller_viewport>
  <.message_scroller_button />
</.message_scroller>
<p role="status" class="sr-only">{@said}</p>
<.prompt_input id="ask" on_submit="ask" on_stop="stop" busy={@busy} />
```

Gawanya jibu katika aya na upe kila moja `:key`. Hapo neno jipya hutuma aya ya mwisho tu, si mazungumzo yote.

Acha mchakato wake wenyewe uandike jibu, si ukurasa. Hapo kupakia upya au kupoteza muunganisho hakulikatishi. Mwongozo [Mazungumzo ya AI](/mojaui/sw/docs/ai-chat/) unaonyesha jinsi, na [ukurasa wa mfano](/mojaui/sw/examples/chat/) unafanya hivyo.

## Muundo

```text
message_scroller
├── message_scroller_viewport
│   └── message_scroller_content
│       └── message_scroller_item (moja kwa kila zamu)
│           └── message
│               └── bubble
└── message_scroller_button
prompt_input
```

## Ufikikaji

`announce={false}` huzuia kisoma skrini kutamka kila neno linapokuja. Sema yaliyo muhimu katika `role="status"`: kwamba msaidizi anajibu, na kwamba jibu liko tayari.

## Mifano

### Kabla ya swali la kwanza

Mazungumzo matupu husema msaidizi anaweza kufanya nini. Pendekezo huingia kwenye sehemu ya kuandikia, ulibadilishe au ulitume.

```elixir
defmodule MyAppWeb.ChatStart do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, text: nil, sent: nil)}

  @impl true
  def handle_event("suggest", %{"text" => text}, socket),
    do: {:noreply, assign(socket, text: text)}

  def handle_event("ask", %{"prompt" => text}, socket),
    do: {:noreply, assign(socket, text: nil, sent: text)}

  defp suggestions do
    [
      "Write a reminder for unpaid invoices",
      "Sum up this week's sales",
      "Plan the Saturday shift"
    ]
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col gap-4">
      <.empty class="p-6 md:p-6">
        <.empty_header>
          <.empty_media variant="icon"><.icon name="bot" class="size-6" /></.empty_media>
          <.empty_title>What shall we do first?</.empty_title>
          <.empty_description>
            The assistant reads your orders and invoices. It changes nothing without asking.
          </.empty_description>
        </.empty_header>
      </.empty>
      <ul class="flex flex-wrap justify-center gap-2">
        <li :for={text <- suggestions()} class="max-w-full">
          <.button
            variant="outline"
            size="sm"
            class="h-auto min-h-8 whitespace-normal"
            phx-click="suggest"
            phx-value-text={text}
            phx-target={@myself}
          >
            {text}
          </.button>
        </li>
      </ul>
      <.prompt_input id={"#{@id}-ask"} on_submit="ask" target={@myself} value={@text} />
      <p role="status" class="min-h-5 text-center text-sm text-muted-foreground">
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

func openChatStart() Example { return &chatStart{} }

type chatStart struct {
	text string
	sent string
}

func (s *chatStart) handle(e *Event) {
	switch e.Name {
	case "suggest":
		s.text = e.get("text")
	case "ask":
		s.text = ""
		s.sent = e.get("prompt")
	}
}

templ (s *chatStart) view() {
	{{
		suggestions := []string{
			"Write a reminder for unpaid invoices",
			"Sum up this week's sales",
			"Plan the Saturday shift",
		}
	}}
	<div id="example" class="flex w-full max-w-lg flex-col gap-4">
		@ui.Empty(ui.EmptyProps{Class: "p-6 md:p-6"}) {
			@ui.EmptyHeader(ui.PartProps{}) {
				@ui.EmptyMedia(ui.EmptyMediaProps{Variant: "icon"}) {
					@ui.Icon(ui.IconProps{Name: "bot", Class: "size-6"})
				}
				@ui.EmptyTitle(ui.PartProps{}) {
					What shall we do first?
				}
				@ui.EmptyDescription(ui.PartProps{}) {
					The assistant reads your orders and invoices. It changes nothing without asking.
				}
			}
		}
		<ul class="flex flex-wrap justify-center gap-2">
			for _, text := range suggestions {
				<li class="max-w-full">
					@ui.Button(ui.ButtonProps{
						Variant: "outline",
						Size:    "sm",
						Class:   "h-auto min-h-8 whitespace-normal",
						Attrs:   moja.Attrs(moja.OnClick(moja.Post("suggest")), templ.Attributes{"phx-value-text": text}),
					}) {
						{ text }
					}
				</li>
			}
		</ul>
		@ui.PromptInput(ui.PromptInputProps{
			Control:  ui.Control{ID: "example-ask", Value: s.text},
			OnSubmit: moja.Post("ask"),
		})
		<p role="status" class="min-h-5 text-center text-sm text-muted-foreground">
			if s.sent != "" {
				{ fmt.Sprintf("Sent: %v", s.sent) }
			}
		</p>
	</div>
}
```

## Kuhusu

Haya ni mapishi, si kijenzi kipya: nakili msimbo wa mfano. Yametengenezwa kwa `message_scroller`, `message`, `bubble` na `prompt_input`.

## Kibodi

Mtindo: hakuna

Vitufe ni vya vijenzi vilivyotumika.
