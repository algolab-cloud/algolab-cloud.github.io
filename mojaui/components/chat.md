# Chat

A conversation with an assistant whose answers stream in from the server, with a stop button.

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

## Installation

```bash
mix moja_ui.add message_scroller message bubble prompt_input
```

## Usage

```heex
<.message_scroller id="chat" class="h-96">
  <.message_scroller_viewport aria-label="Conversation">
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

Split an answer into paragraphs and give each one a `:key`. A new word then sends the last paragraph and not the whole conversation.

Let a process of its own write the answer, not the page. Then a reload or a lost connection does not end it. The guide [AI chat](/mojaui/docs/ai-chat/) shows how, and [the example page](/mojaui/examples/chat/) does it.

## Composition

```text
message_scroller
├── message_scroller_viewport
│   └── message_scroller_content
│       └── message_scroller_item (one for each turn)
│           └── message
│               └── bubble
└── message_scroller_button
prompt_input
```

## Accessibility

`announce={false}` keeps a screen reader from speaking every word as it comes. Say what matters in a `role="status"`: that the assistant is answering, and that the answer is ready.

## Examples

### Before the first question

An empty conversation says what the assistant can do. A suggestion goes into the field, to be changed or sent.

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
