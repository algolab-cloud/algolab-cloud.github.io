# Message Scroller

Orodha ya ujumbe inayoweza kusogezwa ambayo hufuata ujumbe mpya zaidi, huhifadhi nafasi yake ujumbe wa zamani unapowekwa juu, na hutoa kitufe cha kuruka mwishoni.

```elixir
defmodule MyAppWeb.MessageScrollerChat do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.MessageScroller
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Marker
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Card

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(next_id: 13, older: 0)
     |> stream(:messages, seed_messages())}
  end

  @impl true
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("send", _params, socket) do
    id = socket.assigns.next_id

    {:noreply,
     socket
     |> assign(next_id: id + 1)
     |> stream_insert(:messages, %{
       id: "m#{id}",
       role: "user",
       text: "What time works for the review?"
     })
     |> stream_insert(:messages, %{id: "thinking", role: "status", text: "Thinking…"})}
  end

  def handle_event("reply", _params, socket) do
    id = socket.assigns.next_id

    {:noreply,
     socket
     |> assign(next_id: id + 1)
     |> stream_delete(:messages, %{id: "thinking"})
     |> stream_insert(:messages, %{
       id: "m#{id}",
       role: "assistant",
       text: "How about Thursday at ten?"
     })}
  end

  def handle_event("older", _params, socket) do
    n = socket.assigns.older + 1

    older = [
      %{id: "old-#{n}-1", role: "assistant", text: "An older answer %{n}", args: %{n: n}},
      %{id: "old-#{n}-2", role: "user", text: "An older question %{n}", args: %{n: n}},
      %{id: "old-#{n}-3", role: "assistant", text: "An older follow-up %{n}", args: %{n: n}}
    ]

    socket =
      older
      |> Enum.with_index()
      |> Enum.reduce(socket, fn {message, i}, acc ->
        stream_insert(acc, :messages, message, at: i)
      end)

    {:noreply, assign(socket, older: n)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col p-6">
      <.card class="h-140">
        <.card_header>
          <.card_title>How can I help you today?</.card_title>
        </.card_header>
        <.card_content class="min-h-0 flex-1 overflow-hidden p-0">
          <.message_scroller id="chat-scroller">
            <.message_scroller_viewport>
              <.message_scroller_content id="chat-messages" phx-update="stream" class="p-4">
                <.message_scroller_item
                  :for={{dom_id, message} <- @streams.messages}
                  id={dom_id}
                  scroll_anchor={message.role == "user"}
                >
                  <.marker :if={message.role == "status"} role="status">
                    <.marker_content>
                      {text(message)}
                    </.marker_content>
                  </.marker>
                  <.message
                    :if={message.role != "status"}
                    align={if(message.role == "user", do: "end", else: "start")}
                  >
                    <.message_avatar :if={message.role != "user"}>
                      <.avatar>
                        <.avatar_fallback>{"AJ"}</.avatar_fallback>
                      </.avatar>
                    </.message_avatar>
                    <.message_content>
                      <.bubble variant={if(message.role == "user", do: "default", else: "muted")}>
                        <.bubble_content>
                          {text(message)}
                        </.bubble_content>
                      </.bubble>
                    </.message_content>
                  </.message>
                </.message_scroller_item>
              </.message_scroller_content>
            </.message_scroller_viewport>
            <.message_scroller_button />
          </.message_scroller>
        </.card_content>
        <.card_footer class="flex-wrap gap-2">
          <.button id="chat-send" variant="outline" phx-click="send" phx-target={@myself}>
            Send a message
          </.button>
          <.button id="chat-reply" variant="outline" phx-click="reply" phx-target={@myself}>
            Answer
          </.button>
          <.button id="chat-older" variant="ghost" phx-click="older" phx-target={@myself}>
            Load older
          </.button>
        </.card_footer>
      </.card>
    </div>
    """
  end

  # Stream items carry a msgid (and bindings); the lookup runs at render so it
  # follows the page's locale.
  defp text(message) do
    Gettext.gettext(
      MyAppWeb.Gettext,
      message.text,
      Map.get(message, :args, %{})
    )
  end

  defp seed_messages do
    [
      {"assistant", "Morning! How can I help?"},
      {"user", "Can you look at the rollout notes?"},
      {"assistant", "Of course — sharing them now."},
      {"user", "Thanks. The import section is the part I'm unsure about."},
      {"assistant", "It got a rewrite yesterday — the checks land before the freeze."},
      {"user", "Great, that's the last open item."},
      {"assistant", "I'll flag anything else I find while reading."},
      {"user", "Perfect. Do the times still hold?"},
      {"assistant", "Yes — Friday, with a quiet Monday to watch it."},
      {"user", "And the fallback if the import slips?"},
      {"assistant", "We hold the freeze and ship Tuesday instead."},
      {"user", "Works for me."},
      {"assistant", "One more thing — the notes mention a dry run on Wednesday."},
      {"user", "Right, that stays. Same room?"},
      {"assistant", "Same room, and the same checklist as last time."},
      {"user", "Then I will send the invite once the notes are in."},
      {"assistant", "Sounds good. I will confirm the imports on my side."},
      {"user", "Anything else to line up before then?"},
      {"assistant", "Just the rollback note — I will draft it this afternoon."},
      {"user", "Great. Talk soon."}
    ]
    |> Enum.with_index(1)
    |> Enum.map(fn {{role, text}, i} -> %{id: "m#{i}", role: role, text: text} end)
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openMessageScrollerChat() Example {
	return &messageScrollerChat{nextID: 13, seed: messageScrollerChatSeed()}
}

func messageScrollerChatSeed() []messageScrollerMsg {
	raw := [][2]string{
		{"assistant", "Morning! How can I help?"},
		{"user", "Can you look at the rollout notes?"},
		{"assistant", "Of course — sharing them now."},
		{"user", "Thanks. The import section is the part I'm unsure about."},
		{"assistant", "It got a rewrite yesterday — the checks land before the freeze."},
		{"user", "Great, that's the last open item."},
		{"assistant", "I'll flag anything else I find while reading."},
		{"user", "Perfect. Do the times still hold?"},
		{"assistant", "Yes — Friday, with a quiet Monday to watch it."},
		{"user", "And the fallback if the import slips?"},
		{"assistant", "We hold the freeze and ship Tuesday instead."},
		{"user", "Works for me."},
		{"assistant", "One more thing — the notes mention a dry run on Wednesday."},
		{"user", "Right, that stays. Same room?"},
		{"assistant", "Same room, and the same checklist as last time."},
		{"user", "Then I will send the invite once the notes are in."},
		{"assistant", "Sounds good. I will confirm the imports on my side."},
		{"user", "Anything else to line up before then?"},
		{"assistant", "Just the rollback note — I will draft it this afternoon."},
		{"user", "Great. Talk soon."},
	}
	out := make([]messageScrollerMsg, len(raw))
	for i, r := range raw {
		out[i] = messageScrollerMsg{id: fmt.Sprintf("m%d", i+1), role: r[0], text: r[1]}
	}
	return out
}

type messageScrollerChat struct {
	nextID  int
	older   int
	seed    []messageScrollerMsg
	delta   []messageScrollerMsg
	deleted []string
}

func (c *messageScrollerChat) handle(e *Event) {
	switch e.Name {
	case "send":
		id := c.nextID
		c.nextID++
		c.delta = append(c.delta,
			messageScrollerMsg{id: fmt.Sprintf("m%d", id), role: "user", text: "What time works for the review?"},
			messageScrollerMsg{id: "thinking", role: "status", text: "Thinking…"},
		)
	case "reply":
		id := c.nextID
		c.nextID++
		c.deleted = append(c.deleted, "messages-thinking")
		c.delta = append(c.delta,
			messageScrollerMsg{id: fmt.Sprintf("m%d", id), role: "assistant", text: "How about Thursday at ten?"},
		)
	case "older":
		c.older++
		n := c.older
		c.delta = append(c.delta,
			messageScrollerMsg{id: fmt.Sprintf("old-%d-1", n), role: "assistant", text: "An older answer %{n}", n: n, at: new(0)},
			messageScrollerMsg{id: fmt.Sprintf("old-%d-2", n), role: "user", text: "An older question %{n}", n: n, at: new(1)},
			messageScrollerMsg{id: fmt.Sprintf("old-%d-3", n), role: "assistant", text: "An older follow-up %{n}", n: n, at: new(2)},
		)
	}
}

func (c *messageScrollerChat) view() templ.Component {
	if len(c.delta) > 0 || len(c.deleted) > 0 {
		items, del := c.delta, c.deleted
		c.delta, c.deleted = nil, nil
		return messageScrollerChatView(items, del)
	}
	return messageScrollerChatView(c.seed, nil)
}

type messageScrollerMsg struct {
	id   string
	role string
	text string
	n    int
	raw  bool
	at   *int
}

func messageScrollerMsgText(ctx context.Context, m messageScrollerMsg) string {
	if m.raw {
		return m.text
	}
	if m.n > 0 {
		return strings.ReplaceAll(m.text, "%{n}", fmt.Sprint(m.n))
	}
	return m.text
}

func messageScrollerAtAttrs(at *int) templ.Attributes {
	if at != nil {
		return moja.StreamAt(*at)
	}
	return nil
}

templ messageScrollerChatView(items []messageScrollerMsg, deleted []string) {
	<div id="example" class="flex w-full max-w-lg flex-col p-6">
		@ui.Card(ui.CardProps{Class: "h-140"}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					How can I help you today?
				}
			}
			@ui.CardContent(ui.PartProps{Class: "min-h-0 flex-1 overflow-hidden p-0"}) {
				@ui.MessageScroller(ui.MessageScrollerProps{ID: "chat-scroller"}) {
					@ui.MessageScrollerViewport(ui.PartProps{}) {
						@ui.MessageScrollerContent(ui.MessageScrollerContentProps{
							ID:    "chat-messages",
							Class: "p-4",
							Attrs: moja.Stream(moja.StreamOptions{}),
						}) {
							for _, m := range items {
								@ui.MessageScrollerItem(ui.MessageScrollerItemProps{
									ID:           "messages-" + m.id,
									ScrollAnchor: m.role == "user",
									Attrs:        messageScrollerAtAttrs(m.at),
								}) {
									if m.role == "status" {
										@ui.Marker(ui.MarkerProps{Attrs: templ.Attributes{"role": "status"}}) {
											@ui.MarkerContent(ui.MarkerContentProps{}) {
												{ messageScrollerMsgText(ctx, m) }
											}
										}
									} else {
										@ui.Message(ui.MessageProps{Align: messageScrollerAlign(m.role == "user")}) {
											if m.role != "user" {
												@ui.MessageAvatar(ui.PartProps{}) {
													@ui.Avatar(ui.AvatarProps{}) {
														@ui.AvatarFallback(ui.PartProps{}) {
															AJ
														}
													}
												}
											}
											@ui.MessageContent(ui.PartProps{}) {
												@ui.Bubble(ui.BubbleProps{Variant: messageScrollerBubbleVariant(m.role == "user")}) {
													@ui.BubbleContent(ui.BubbleContentProps{}) {
														{ messageScrollerMsgText(ctx, m) }
													}
												}
											}
										}
									}
								}
							}
							for _, id := range deleted {
								<div id={ id } { moja.StreamDelete()... }></div>
							}
						}
					}
					@ui.MessageScrollerButton(ui.MessageScrollerButtonProps{})
				}
			}
			@ui.CardFooter(ui.PartProps{Class: "flex-wrap gap-2"}) {
				@ui.Button(ui.ButtonProps{ID: "chat-send", Variant: "outline", Attrs: moja.OnClick(moja.Post("send"))}) {
					Send a message
				}
				@ui.Button(ui.ButtonProps{ID: "chat-reply", Variant: "outline", Attrs: moja.OnClick(moja.Post("reply"))}) {
					Answer
				}
				@ui.Button(ui.ButtonProps{ID: "chat-older", Variant: "ghost", Attrs: moja.OnClick(moja.Post("older"))}) {
					Load older
				}
			}
		}
	</div>
}

func messageScrollerAlign(isUser bool) string {
	if isUser {
		return "end"
	}
	return "start"
}

func messageScrollerBubbleVariant(isUser bool) string {
	if isUser {
		return "default"
	}
	return "muted"
}
```

## Usakinishaji

```bash
mix moja_ui.add message_scroller
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

`message_scroller/1` ni eneo la kusogeza la mazungumzo. Liweke ndani ya kisanduku chenye urefu.

```heex
<div class="h-96">
  <.message_scroller id="chat">
    <.message_scroller_viewport>
      <.message_scroller_content id="chat-list">
        <.message_scroller_item id="m1">Habari</.message_scroller_item>
      </.message_scroller_content>
    </.message_scroller_viewport>
    <.message_scroller_button />
  </.message_scroller>
</div>
```

## Muundo

```text
message_scroller
├── message_scroller_viewport
│   └── message_scroller_content
│       └── message_scroller_item
└── message_scroller_button
```

## Streams

Weka `phx-update="stream"` kwenye `message_scroller_content/1` na utumie id ya DOM ya stream kwenye kila kipengee, ili ujumbe mpya na wa zamani ufike bila kutuma tena orodha yote.

## Swali jipya juu

Kwenye mazungumzo na msaidizi, weka `anchor_turns` kwenye `message_scroller/1` na `scroll_anchor` kwenye ujumbe wa mtu mwenyewe. Swali jipya huenda juu, sehemu ndogo ya jibu lililopita ikibaki juu yake, na jibu lake linasomwa tangu mwanzo.

## Mifano

### Jibu linalokua

Mwonekano unafuata jibu kadiri seva inavyotuma sehemu zaidi.

```elixir
defmodule MyAppWeb.MessageScrollerStreaming do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.MessageScroller
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Card

  # The parts of the streamed reply, each a literal so `dgettext` can extract
  # it. The reply's `raw` flag keeps it out of the msgid lookup at render.
  defp chunks do
    [
      "Sure — the rollout has three parts. ",
      "First, the notes go out to everyone who was on the call, ",
      "then the import check runs against a copy of last week's data. ",
      "If the check is clean, we freeze on Thursday ",
      "and ship Friday morning while traffic is quiet. ",
      "If anything slips, we hold the freeze and ship Tuesday instead. ",
      "Either way, I'll post the result in this thread."
    ]
  end

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> stream(:messages, seed_messages())}
  end

  @impl true
  def update(%{tick: tick} = assigns, socket) do
    text = chunks() |> Enum.take(tick) |> Enum.join()

    {:ok,
     socket
     |> assign(assigns)
     |> stream_insert(:messages, %{id: "a1", role: "assistant", text: text, raw: true})}
  end

  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  # A short history ahead of the streaming answer, so the view has something
  # to scroll.
  defp seed_messages do
    [
      {"assistant", "Morning! How can I help?"},
      {"user", "Can you recap where the rollout stands?"},
      {"assistant", "The notes went out Monday and the import check is queued."},
      {"user", "Did the dry run on Wednesday clear?"},
      {"assistant", "It did — the same checklist as last time, all green."},
      {"user", "And the freeze date?"},
      {"assistant", "Still Thursday, with shipping Friday morning."},
      {"user", "What happens if the import slips again?"},
      {"assistant", "We hold the freeze and ship Tuesday instead."},
      {"user", "Walk me through the rollout plan."}
    ]
    |> Enum.with_index(1)
    |> Enum.map(fn {{role, text}, i} -> %{id: "q#{i}", role: role, text: text} end)
    |> Kernel.++([%{id: "a1", role: "assistant", text: "", raw: true}])
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full max-w-lg flex-col p-6">
      <.card class="h-140">
        <.card_header>
          <.card_title>A reply that streams</.card_title>
          <.card_description>
            The answer grows once a second; the view follows it.
          </.card_description>
        </.card_header>
        <.card_content class="min-h-0 flex-1 overflow-hidden p-0">
          <.message_scroller id="stream-scroller">
            <.message_scroller_viewport>
              <.message_scroller_content id="stream-messages" phx-update="stream" class="p-4">
                <.message_scroller_item
                  :for={{dom_id, message} <- @streams.messages}
                  id={dom_id}
                  scroll_anchor={message.role == "user"}
                >
                  <.message align={if(message.role == "user", do: "end", else: "start")}>
                    <.message_avatar :if={message.role != "user"}>
                      <.avatar>
                        <.avatar_fallback>{"AJ"}</.avatar_fallback>
                      </.avatar>
                    </.message_avatar>
                    <.message_content>
                      <.bubble variant={if(message.role == "user", do: "default", else: "muted")}>
                        <.bubble_content>
                          <%= if Map.get(message, :raw) do %>
                            {message.text}
                          <% else %>
                            {Gettext.gettext(MyAppWeb.Gettext, message.text)}
                          <% end %>
                        </.bubble_content>
                      </.bubble>
                    </.message_content>
                  </.message>
                </.message_scroller_item>
              </.message_scroller_content>
            </.message_scroller_viewport>
            <.message_scroller_button />
          </.message_scroller>
        </.card_content>
      </.card>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openMessageScrollerStreaming() Example {
	return &messageScrollerStreaming{seed: messageScrollerStreamingSeed()}
}

func messageScrollerStreamingSeed() []messageScrollerMsg {
	raw := [][2]string{
		{"assistant", "Morning! How can I help?"},
		{"user", "Can you recap where the rollout stands?"},
		{"assistant", "The notes went out Monday and the import check is queued."},
		{"user", "Did the dry run on Wednesday clear?"},
		{"assistant", "It did — the same checklist as last time, all green."},
		{"user", "And the freeze date?"},
		{"assistant", "Still Thursday, with shipping Friday morning."},
		{"user", "What happens if the import slips again?"},
		{"assistant", "We hold the freeze and ship Tuesday instead."},
		{"user", "Walk me through the rollout plan."},
	}
	out := make([]messageScrollerMsg, 0, len(raw)+1)
	for i, r := range raw {
		out = append(out, messageScrollerMsg{id: fmt.Sprintf("q%d", i+1), role: r[0], text: r[1]})
	}
	out = append(out, messageScrollerMsg{id: "a1", role: "assistant", text: "", raw: true})
	return out
}

type messageScrollerStreaming struct {
	seed    []messageScrollerMsg
	tickNum int
	ticked  bool
}

func (s *messageScrollerStreaming) tick(n int) {
	s.tickNum = n
	s.ticked = true
}

func (s *messageScrollerStreaming) view() templ.Component {
	if s.ticked {
		s.ticked = false
		return messageScrollerStreamingView(nil, s.tickNum, true)
	}
	return messageScrollerStreamingView(s.seed, s.tickNum, false)
}

type messageScrollerMsg struct {
	id   string
	role string
	text string
	n    int
	raw  bool
	at   *int
}

func messageScrollerMsgText(ctx context.Context, m messageScrollerMsg) string {
	if m.raw {
		return m.text
	}
	if m.n > 0 {
		return strings.ReplaceAll(m.text, "%{n}", fmt.Sprint(m.n))
	}
	return m.text
}

func messageScrollerAlign(isUser bool) string {
	if isUser {
		return "end"
	}
	return "start"
}

func messageScrollerBubbleVariant(isUser bool) string {
	if isUser {
		return "default"
	}
	return "muted"
}

func messageScrollerStreamingChunks(ctx context.Context, count int) string {
	chunks := []string{
		"Sure — the rollout has three parts. ",
		"First, the notes go out to everyone who was on the call, ",
		"then the import check runs against a copy of last week's data. ",
		"If the check is clean, we freeze on Thursday ",
		"and ship Friday morning while traffic is quiet. ",
		"If anything slips, we hold the freeze and ship Tuesday instead. ",
		"Either way, I'll post the result in this thread.",
	}
	if count > len(chunks) {
		count = len(chunks)
	}
	if count < 0 {
		count = 0
	}
	return strings.Join(chunks[:count], "")
}

templ messageScrollerStreamingView(seed []messageScrollerMsg, tickNum int, onlyReply bool) {
	{{
		var items []messageScrollerMsg
		if onlyReply {
			items = []messageScrollerMsg{{id: "a1", role: "assistant", text: messageScrollerStreamingChunks(ctx, tickNum), raw: true}}
		} else {
			items = make([]messageScrollerMsg, len(seed))
			copy(items, seed)
			if len(items) > 0 && tickNum > 0 {
				items[len(items)-1].text = messageScrollerStreamingChunks(ctx, tickNum)
			}
		}
	}}
	<div id="example" class="flex w-full max-w-lg flex-col p-6">
		@ui.Card(ui.CardProps{Class: "h-140"}) {
			@ui.CardHeader(ui.PartProps{}) {
				@ui.CardTitle(ui.CardTitleProps{}) {
					A reply that streams
				}
				@ui.CardDescription(ui.PartProps{}) {
					The answer grows once a second; the view follows it.
				}
			}
			@ui.CardContent(ui.PartProps{Class: "min-h-0 flex-1 overflow-hidden p-0"}) {
				@ui.MessageScroller(ui.MessageScrollerProps{ID: "stream-scroller"}) {
					@ui.MessageScrollerViewport(ui.PartProps{}) {
						@ui.MessageScrollerContent(ui.MessageScrollerContentProps{
							ID:    "stream-messages",
							Class: "p-4",
							Attrs: moja.Stream(moja.StreamOptions{}),
						}) {
							for _, m := range items {
								@ui.MessageScrollerItem(ui.MessageScrollerItemProps{
									ID:           "messages-" + m.id,
									ScrollAnchor: m.role == "user",
								}) {
									@ui.Message(ui.MessageProps{Align: messageScrollerAlign(m.role == "user")}) {
										if m.role != "user" {
											@ui.MessageAvatar(ui.PartProps{}) {
												@ui.Avatar(ui.AvatarProps{}) {
													@ui.AvatarFallback(ui.PartProps{}) {
														AJ
													}
												}
											}
										}
										@ui.MessageContent(ui.PartProps{}) {
											@ui.Bubble(ui.BubbleProps{Variant: messageScrollerBubbleVariant(m.role == "user")}) {
												@ui.BubbleContent(ui.BubbleContentProps{}) {
													{ messageScrollerMsgText(ctx, m) }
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
			}
		}
	</div>
}
```

### Swali jipya juu

Kila swali huenda juu, na jibu lake hukua chini yake. Uliza mara mbili au tatu uone.

```elixir
defmodule MyAppWeb.MessageScrollerTurns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Empty
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.MessageScroller

  @impl true
  def mount(socket), do: {:ok, assign(socket, turns: [])}

  @impl true
  def handle_event("ask", _params, socket) do
    n = length(socket.assigns.turns) + 1
    {:noreply, update(socket, :turns, &(&1 ++ [%{n: n, lines: 1}]))}
  end

  def handle_event("more", _params, socket),
    do: {:noreply, update(socket, :turns, &List.update_at(&1, -1, fn t -> grow(t) end))}

  defp grow(turn), do: %{turn | lines: min(turn.lines + 1, 12)}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex h-112 w-full max-w-md flex-col gap-3">
      <.message_scroller id={"#{@id}-scroller"} anchor_turns class="min-h-0 flex-1 rounded-md border">
        <.message_scroller_viewport>
          <.empty :if={@turns == []} class="h-full">
            <.empty_header>
              <.empty_title>No questions yet</.empty_title>
            </.empty_header>
          </.empty>
          <.message_scroller_content :if={@turns != []} class="gap-6 p-4">
            <%= for turn <- @turns do %>
              <.message_scroller_item id={"#{@id}-question-#{turn.n}"} scroll_anchor>
                <.message align="end">
                  <.message_content>
                    <.bubble variant="muted">
                      <.bubble_content>
                        {gettext("Question %{n}", n: turn.n)}
                      </.bubble_content>
                    </.bubble>
                  </.message_content>
                </.message>
              </.message_scroller_item>
              <.message_scroller_item id={"#{@id}-answer-#{turn.n}"}>
                <.message>
                  <.message_content>
                    <.bubble variant="ghost">
                      <.bubble_content class="space-y-3">
                        <p :for={_line <- 1..turn.lines}>
                          The answer starts right under the question, so it is read from its first line.
                        </p>
                      </.bubble_content>
                    </.bubble>
                  </.message_content>
                </.message>
              </.message_scroller_item>
            <% end %>
          </.message_scroller_content>
        </.message_scroller_viewport>
        <.message_scroller_button />
      </.message_scroller>
      <div class="flex justify-center gap-2">
        <.button size="sm" phx-click="ask" phx-target={@myself}>
          Ask a question
        </.button>
        <.button
          variant="outline"
          size="sm"
          phx-click="more"
          phx-target={@myself}
          disabled={@turns == []}
        >
          More of the answer
        </.button>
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
	"fmt"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openMessageScrollerTurns() Example {
	return &messageScrollerTurns{}
}

type messageScrollerTurns struct {
	turns []messageScrollerTurn
}

func (t *messageScrollerTurns) handle(e *Event) {
	switch e.Name {
	case "ask":
		t.turns = append(t.turns, messageScrollerTurn{n: len(t.turns) + 1, lines: 1})
	case "more":
		if len(t.turns) > 0 {
			last := &t.turns[len(t.turns)-1]
			if last.lines < 12 {
				last.lines++
			}
		}
	}
}

templ (t *messageScrollerTurns) view() {
	<div id="example" class="flex h-112 w-full max-w-md flex-col gap-3">
		@ui.MessageScroller(ui.MessageScrollerProps{ID: "example-scroller", AnchorTurns: true, Class: "min-h-0 flex-1 rounded-md border"}) {
			@ui.MessageScrollerViewport(ui.PartProps{}) {
				if len(t.turns) == 0 {
					@ui.Empty(ui.EmptyProps{Class: "h-full"}) {
						@ui.EmptyHeader(ui.PartProps{}) {
							@ui.EmptyTitle(ui.PartProps{}) {
								No questions yet
							}
						}
					}
				} else {
					@ui.MessageScrollerContent(ui.MessageScrollerContentProps{Class: "gap-6 p-4"}) {
						for _, turn := range t.turns {
							@ui.MessageScrollerItem(ui.MessageScrollerItemProps{
								ID:           fmt.Sprintf("example-question-%d", turn.n),
								ScrollAnchor: true,
							}) {
								@ui.Message(ui.MessageProps{Align: "end"}) {
									@ui.MessageContent(ui.PartProps{}) {
										@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
											@ui.BubbleContent(ui.BubbleContentProps{}) {
												{ fmt.Sprintf("Question %v", turn.n) }
											}
										}
									}
								}
							}
							@ui.MessageScrollerItem(ui.MessageScrollerItemProps{
								ID: fmt.Sprintf("example-answer-%d", turn.n),
							}) {
								@ui.Message(ui.MessageProps{}) {
									@ui.MessageContent(ui.PartProps{}) {
										@ui.Bubble(ui.BubbleProps{Variant: "ghost"}) {
											@ui.BubbleContent(ui.BubbleContentProps{Class: "space-y-3"}) {
												for i := 0; i < turn.lines; i++ {
													<p>
														The answer starts right under the question, so it is read from its first line.
													</p>
												}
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
		<div class="flex justify-center gap-2">
			@ui.Button(ui.ButtonProps{Size: "sm", Attrs: moja.OnClick(moja.Post("ask"))}) {
				Ask a question
			}
			@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm", Disabled: len(t.turns) == 0, Attrs: moja.OnClick(moja.Post("more"))}) {
				More of the answer
			}
		</div>
	</div>
}

type messageScrollerTurn struct {
	n     int
	lines int
}
```

### Kupakia ujumbe wa awali

Ujumbe wa zamani unaingizwa juu na mstari uliokuwa unasoma unabaki palepale.

```elixir
defmodule MyAppWeb.MessageScrollerEarlier do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Message
  import MyAppWeb.Components.UI.MessageScroller

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="flex h-96 w-full max-w-md flex-col gap-3">
      <.button
        variant="outline"
        size="sm"
        class="self-center"
        phx-click="older"
        phx-target={@myself}
        disabled={@first <= 1}
      >
        Load earlier messages
      </.button>
      <div class="min-h-0 flex-1 rounded-md border">
        <.message_scroller id={"#{@id}-scroller"}>
          <.message_scroller_viewport>
            <.message_scroller_content id={"#{@id}-list"} phx-update="stream" class="p-4">
              <.message_scroller_item :for={{dom_id, m} <- @streams.messages} id={dom_id}>
                <.message align={if rem(m.n, 2) == 0, do: "end", else: "start"}>
                  <.message_content>
                    <.bubble variant={if rem(m.n, 2) == 0, do: "default", else: "muted"}>
                      <.bubble_content>
                        {gettext("Message %{n}", n: m.n)}
                      </.bubble_content>
                    </.bubble>
                  </.message_content>
                </.message>
              </.message_scroller_item>
            </.message_scroller_content>
          </.message_scroller_viewport>
          <.message_scroller_button />
        </.message_scroller>
      </div>
    </div>
    """
  end

  @impl true
  def mount(socket) do
    {:ok,
     socket
     |> assign(tick: 0, first: 21)
     |> stream_configure(:messages, dom_id: &"earlier-#{&1.n}")
     |> stream(:messages, Enum.map(21..30, &%{n: &1}))}
  end

  @impl true
  def handle_event("older", _params, socket) do
    first = max(socket.assigns.first - 10, 1)

    older =
      first..(socket.assigns.first - 1) |> Enum.map(&%{n: &1}) |> Enum.reverse()

    {:noreply,
     socket
     |> assign(:first, first)
     |> then(fn s -> Enum.reduce(older, s, &stream_insert(&2, :messages, &1, at: 0)) end)}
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

func openMessageScrollerEarlier() Example {
	return &messageScrollerEarlier{first: 21, items: messageScrollerRange(21, 30)}
}

func messageScrollerRange(from, to int) []int {
	out := make([]int, 0, to-from+1)
	for i := from; i <= to; i++ {
		out = append(out, i)
	}
	return out
}

type messageScrollerEarlier struct {
	first int
	items []int
	added []int
}

func (m *messageScrollerEarlier) handle(e *Event) {
	if e.Name != "older" || m.first <= 1 {
		return
	}
	nextFirst := max(m.first-10, 1)
	var prepended []int
	for n := m.first - 1; n >= nextFirst; n-- {
		prepended = append(prepended, n)
	}
	m.first = nextFirst
	m.added = prepended
}

func (m *messageScrollerEarlier) view() templ.Component {
	if len(m.added) > 0 {
		added := m.added
		m.added = nil
		return messageScrollerEarlierView(m.first, added, true)
	}
	return messageScrollerEarlierView(m.first, m.items, false)
}

func messageScrollerAlign(isUser bool) string {
	if isUser {
		return "end"
	}
	return "start"
}

func messageScrollerBubbleVariant(isUser bool) string {
	if isUser {
		return "default"
	}
	return "muted"
}

func messageScrollerEarlierAt(prepend bool) templ.Attributes {
	if prepend {
		return moja.StreamAt(0)
	}
	return nil
}

templ messageScrollerEarlierView(first int, items []int, prepend bool) {
	<div id="example" class="flex h-96 w-full max-w-md flex-col gap-3">
		@ui.Button(ui.ButtonProps{
			Variant:  "outline",
			Size:     "sm",
			Class:    "self-center",
			Disabled: first <= 1,
			Attrs:    moja.OnClick(moja.Post("older")),
		}) {
			Load earlier messages
		}
		<div class="min-h-0 flex-1 rounded-md border">
			@ui.MessageScroller(ui.MessageScrollerProps{ID: "example-scroller"}) {
				@ui.MessageScrollerViewport(ui.PartProps{}) {
					@ui.MessageScrollerContent(ui.MessageScrollerContentProps{
						ID:    "example-list",
						Class: "p-4",
						Attrs: moja.Stream(moja.StreamOptions{}),
					}) {
						for _, n := range items {
							@ui.MessageScrollerItem(ui.MessageScrollerItemProps{
								ID:    fmt.Sprintf("earlier-%d", n),
								Attrs: messageScrollerEarlierAt(prepend),
							}) {
								@ui.Message(ui.MessageProps{Align: messageScrollerAlign(n%2 == 0)}) {
									@ui.MessageContent(ui.PartProps{}) {
										@ui.Bubble(ui.BubbleProps{Variant: messageScrollerBubbleVariant(n%2 == 0)}) {
											@ui.BubbleContent(ui.BubbleContentProps{}) {
												{ fmt.Sprintf("Message %v", n) }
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
		</div>
	</div>
}
```

### Rukia ujumbe wa mwisho

Sogeza juu na kitufe kitatokea cha kukurudisha mwisho.

```elixir
defmodule MyAppWeb.MessageScrollerJump do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Bubble
  import MyAppWeb.Components.UI.MessageScroller

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="h-80 w-full max-w-md rounded-md border">
      <.message_scroller id={"#{@id}-scroller"}>
        <.message_scroller_viewport>
          <.message_scroller_content id={"#{@id}-list"} class="p-4">
            <.message_scroller_item :for={n <- 1..16} id={"#{@id}-#{n}"}>
              <.bubble variant="muted">
                <.bubble_content>
                  {gettext("Update %{n}: the round is on time.", n: n)}
                </.bubble_content>
              </.bubble>
            </.message_scroller_item>
          </.message_scroller_content>
        </.message_scroller_viewport>
        <.message_scroller_button label="Go to the latest message" />
      </.message_scroller>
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

templ messageScrollerJump() {
	<div id="example" class="h-80 w-full max-w-md rounded-md border">
		@ui.MessageScroller(ui.MessageScrollerProps{ID: "example-scroller"}) {
			@ui.MessageScrollerViewport(ui.PartProps{}) {
				@ui.MessageScrollerContent(ui.MessageScrollerContentProps{ID: "example-list", Class: "p-4"}) {
					for n := 1; n <= 16; n++ {
						@ui.MessageScrollerItem(ui.MessageScrollerItemProps{ID: "example-" + strconv.Itoa(n)}) {
							@ui.Bubble(ui.BubbleProps{Variant: "muted"}) {
								@ui.BubbleContent(ui.BubbleContentProps{}) {
									{ fmt.Sprintf("Update %v: the round is on time.", n) }
								}
							}
						}
					}
				}
			}
			@ui.MessageScrollerButton(ui.MessageScrollerButtonProps{Label: "Go to the latest message"})
		}
	</div>
}
```

## Kuhusu

HTML pamoja na hook iliyowekwa pamoja (`phx-hook=".MessageScroller"`),
hakuna UI SDK. Msomaji wa matukio unaendeshwa na LiveView `stream`:

```heex
<.message_scroller id="chat" class="h-96">
  <.message_scroller_viewport>
    <.message_scroller_content id="chat-messages" phx-update="stream">
      <.message_scroller_item :for={{dom_id, m} <- @streams.messages} id={dom_id}>
        <.message>…</.message>
      </.message_scroller_item>
    </.message_scroller_content>
  </.message_scroller_viewport>
  <.message_scroller_button />
</.message_scroller>
```

Hook inashika sheria tatu:

- **Hufuata tu msomaji akiwa chini.** Vipengele vipya na maudhui yanayokua
  (jibu linalotiririka, picha inayopakia) huvuta mwonekano hadi mwisho tu
  msomaji akiwa ndani ya `threshold` ya saizi za chini. Msomaji anaposogea
  juu, hakuna kinachosogeza mwonekano.
- **Huhifadhi nafasi ujumbe wa zamani unapowekwa juu.** Kipengele kilicho na
  `scroll_anchor` — vinginevyo kipengele cha kwanza — hubaki mahali pake
  vipengele vinapoingizwa juu yake.
- **Huonyesha kitufe cha kuruka.** Msomaji akiwa mbali na chini, kila
  `message_scroller_button` ya `direction="end"` huonekana
  (`data-active="true"`); husogea hadi mwisho kwa utulivu, au mara moja
  chini ya mwendo uliopunguzwa. Kitufe cha `direction="start"` huonekana
  msomaji akiwa mbali na juu.

Ukiweka `anchor_turns`, kipengele kipya chenye `scroll_anchor` huanza zamu mpya:
huenda juu ya mwonekano, chini ya mistari ya mwisho ya yaliyotangulia, na jibu
hukua kwenye nafasi iliyo chini yake. Jibu likijaza mwonekano, mwisho hufuatwa
kama kawaida. Weka alama kwenye ujumbe wa msomaji mwenyewe: huenda juu hata kama
alikuwa amesogea mbali. Kupakia ujumbe wa zamani, na kufungua mazungumzo,
hakuanzishi zamu.

Mwangaza wa chini wa mwonekano hufifia kwa uwiano na umbali uliosalia —
`scroll-fade-b` ya shadcn kama `mask-image` inayofuatwa na hook. Maudhui ni
`role="log"` yenye `aria-live="polite"`: ujumbe mpya hutangazwa na visoma
skrini. Jibu linalotiririka lingesomwa kipande kwa kipande: weka
`announce={false}` kwenye maudhui, na useme kwamba liko tayari katika
`role="status"` nje ya orodha.

## Marejeo ya API

### `<.message_scroller>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | The scroller's id; the hook needs it. |
| `auto_scroll` | `boolean` | `true` | When `false`, the hook never scrolls: no follow, no jump to end on mount. |
| `threshold` | `integer` | `40` | How many pixels from the bottom still count as "at the bottom". |
| `anchor_turns` | `boolean` | `false` | Moves a new `scroll_anchor` item to the top of the view, with room for its answer. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `message_scroller_viewport` and `message_scroller_button`s. |

### `<.message_scroller_viewport>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `message_scroller_content`. |

### `<.message_scroller_content>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | Set when the content is a LiveView stream container (`phx-update="stream"`). |
| `announce` | `boolean` | `true` | Whether a screen reader is told what is added. Turn it off while text streams in, and say in a `role="status"` of your own when the answer is ready. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the list: `phx-update`, `aria-label`. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | `message_scroller_item`s. |

### `<.message_scroller_item>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` | `string` | `nil` | The stream's DOM id when the item lives in a `phx-update="stream"` list. |
| `scroll_anchor` | `boolean` | `false` | Marks the item the hook keeps in place, while it is in view, when content changes — the reader's own message, for instance. With `anchor_turns`, a new one moves to the top. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `inner_block` (Inahitajika) |  | A `message`, `marker` or any row of the conversation. |

### `<.message_scroller_button>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `direction` | `"start" \| "end"` | `"end"` | Which edge it scrolls to: `end` (the newest message) or `start`. |
| `variant` | `"default" \| "secondary" \| "outline" \| "ghost" \| "link" \| "destructive"` | `"secondary"` | The `button` variant. |
| `size` | `"default" \| "xs" \| "sm" \| "lg" \| "icon" \| "icon-xs" \| "icon-sm" \| "icon-lg"` | `"icon-sm"` | The `button` size. |
| `label` | `string` | `nil` | The accessible name. Defaults to "Scroll to end" or "Scroll to start". |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` | Spread on the `button`: `phx-click`, `aria-*`. |

## Marejeo ya API (Go)

### `ui.MessageScroller`

`MessageScroller(p MessageScrollerProps)`

MessageScroller renders the outer frame wired to the MessageScroller hook.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | The scroller's id; the hook needs it. |
| `NoAutoScroll` | `bool` | NoAutoScroll disables following new messages and jumping to the end on mount. |
| `Threshold` | `int` | How many pixels from the bottom still count as "at the bottom". |
| `AnchorTurns` | `bool` | AnchorTurns moves a new ScrollAnchor item to the top of the viewport. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MessageScrollerViewport`

`MessageScrollerViewport(p PartProps)`

MessageScrollerViewport renders the scrollable area inside a MessageScroller.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MessageScrollerContent`

`MessageScrollerContent(p MessageScrollerContentProps)`

MessageScrollerContent renders the role="log" message list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `NoAnnounce` | `bool` | NoAnnounce sets aria-live="off" while text streams in. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MessageScrollerItem`

`MessageScrollerItem(p MessageScrollerItemProps)`

MessageScrollerItem renders one row of the list.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | Id ya elementi. |
| `ScrollAnchor` | `bool` | ScrollAnchor marks the item the hook keeps in place while it is in view. |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.MessageScrollerButton`

`MessageScrollerButton(p MessageScrollerButtonProps)`

MessageScrollerButton renders the floating button that jumps to an edge.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Direction` | `string` | Which edge it scrolls to: `end` (the newest message) or `start`. |
| `Variant` | `string` | The `button` variant. |
| `Size` | `string` | The `button` size. |
| `Label` | `string` | The accessible name. Defaults to "Scroll to end" or "Scroll to start". |
| `Class` | `string` | Klasi za ziada. Zinashinda zake mwenyewe. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Kitufe cha kuruka ni `button` ya kawaida: `Tab` hukifikia, `Enter` au `Space` huamilisha. Mwonekano husogea kwa `PageDown`, `PageUp` na vitufe vya mishale unapokuwa na kitovu.
