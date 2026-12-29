# AI chat

A chat with an assistant is an ordinary LiveView. The server gets the words of the answer and sends them on; the page needs no script of yours and no client library. This guide shows how to put it together so that it stays quick, can be stopped and survives a lost connection.

mojaui does not talk to a model. You bring the client you like, and give its words to the page.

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

[Open the example page](/mojaui/examples/chat/): it works as described here, with an assistant that only pretends.

## The parts

```sh
mix moja_ui.add message_scroller message bubble prompt_input trace
```

| You want | Look at |
|---|---|
| The list of messages that follows the end | [message_scroller](/mojaui/components/message_scroller/) |
| The field, the send button and the stop button | [prompt_input](/mojaui/components/prompt_input/) |
| What the assistant did, step by step | [chain of thought](/mojaui/components/chain_of_thought/), [tool](/mojaui/components/tool/), [task](/mojaui/components/task/) |
| What it thinks before it answers | [reasoning](/mojaui/components/reasoning/) |
| A question before it acts | [confirmation](/mojaui/components/confirmation/) |
| Where an answer comes from | [sources](/mojaui/components/sources/), [inline citation](/mojaui/components/inline_citation/) |
| Something to begin with | [suggestion](/mojaui/components/suggestion/) |

Most of these pages are patterns: examples to copy, made of a few components. They install nothing of their own.

## Let the answer live outside the page

A LiveView ends when its connection ends. If it writes the answer itself, a phone that loses its network for two seconds loses the answer too. So a process of its own writes it. The page reads what there is, and then listens.

```elixir
defmodule MyApp.Answer do
  use GenServer, restart: :temporary

  # In your supervision tree:
  #   {Registry, keys: :unique, name: MyApp.AnswerNames}
  #   {DynamicSupervisor, name: MyApp.Answers, max_children: 200}

  def start(chat_id, question),
    do: DynamicSupervisor.start_child(MyApp.Answers, {__MODULE__, {chat_id, question}})

  def start_link({chat_id, question}),
    do: GenServer.start_link(__MODULE__, {chat_id, question}, name: name(chat_id))

  def listen(chat_id), do: Phoenix.PubSub.subscribe(MyApp.PubSub, "chat:#{chat_id}")
  def stop(chat_id), do: call(chat_id, :stop)

  @doc "What is written so far, or nil when nothing is being written."
  def read(chat_id), do: call(chat_id, :read)

  defp call(chat_id, message) do
    GenServer.call(name(chat_id), message)
  catch
    :exit, _ended -> nil
  end

  defp name(chat_id), do: {:via, Registry, {MyApp.AnswerNames, chat_id}}

  @impl true
  def init({chat_id, question}) do
    Process.flag(:trap_exit, true)
    writer = self()
    # Your client calls the function with each piece of text as it comes.
    task = Task.async(fn -> MyApp.Model.stream(question, &send(writer, {:piece, &1})) end)
    {:ok, %{chat_id: chat_id, text: "", task: task}}
  end

  @impl true
  def handle_call(:read, _from, state), do: {:reply, state.text, state}

  def handle_call(:stop, _from, state) do
    Task.shutdown(state.task, :brutal_kill)
    {:stop, :normal, :ok, finish(state)}
  end

  @impl true
  def handle_info({:piece, piece}, state) do
    state = %{state | text: state.text <> piece}
    tell(state, {:answer, state.text})
    {:noreply, state}
  end

  # The client is done, or it broke: what there is of the answer is kept.
  def handle_info({:EXIT, _task, _reason}, state), do: {:stop, :normal, finish(state)}
  def handle_info(_result_of_the_task, state), do: {:noreply, state}

  defp finish(state) do
    MyApp.Chats.save_answer(state.chat_id, state.text)
    tell(state, :answered)
    state
  end

  defp tell(state, message),
    do: Phoenix.PubSub.broadcast(MyApp.PubSub, "chat:#{state.chat_id}", message)
end
```

`MyApp.Model` and `MyApp.Chats` are yours: the client of the model, and the place where conversations are kept.

This works on one machine. With several, a person can come back on another one: use a registry that all of them share, such as `:global`, or write the text to the database every second.

## The page

```elixir
defmodule MyAppWeb.ChatLive do
  use MyAppWeb, :live_view

  alias MyApp.{Answer, Chats}

  @impl true
  def mount(%{"id" => id}, _session, socket) do
    # Only the owner's chats are looked in: an id in the address proves nothing.
    chat = Chats.get!(socket.assigns.current_scope, id)
    # Listen first, then read. A word that comes in between is in what is read.
    if connected?(socket), do: Answer.listen(chat.id)
    answer = Answer.read(chat.id)
    {:ok, assign(socket, chat: chat, turns: Chats.turns(chat), answer: answer, busy: answer != nil)}
  end

  @impl true
  def handle_event("ask", %{"prompt" => text}, %{assigns: %{answer: nil}} = socket) do
    chat = socket.assigns.chat
    turn = Chats.save_question(chat, String.slice(text, 0, 4000))
    {:ok, _pid} = Answer.start(chat.id, turn.text)
    {:noreply, assign(socket, turns: socket.assigns.turns ++ [turn], answer: "", busy: true)}
  end

  def handle_event("ask", _params, socket), do: {:noreply, socket}

  def handle_event("stop", _params, socket) do
    Answer.stop(socket.assigns.chat.id)
    {:noreply, socket}
  end

  @impl true
  def handle_info({:answer, text}, socket), do: {:noreply, assign(socket, :answer, text)}

  def handle_info(:answered, socket),
    do: {:noreply, assign(socket, turns: Chats.turns(socket.assigns.chat), answer: nil, busy: false)}
end
```

After a lost connection LiveView runs `mount` again. It finds the text that was written in the meantime and goes on from there.

```heex
<.message_scroller id="chat" anchor_turns class="min-h-0 flex-1">
  <.message_scroller_viewport aria-label="Conversation">
    <.message_scroller_content announce={false}>
      <.message_scroller_item
        :for={turn <- @turns}
        :key={turn.id}
        id={"turn-#{turn.id}"}
        scroll_anchor={turn.role == :user}
      >
        <.message align={if turn.role == :user, do: "end", else: "start"}>
          <.message_content>{turn.text}</.message_content>
        </.message>
      </.message_scroller_item>
      <.message_scroller_item :if={@answer} id="answer">
        <.message>
          <.message_content>
            <p
              :for={{text, i} <- Enum.with_index(String.split(@answer, "\n\n"))}
              :key={i}
            >{text}</p>
          </.message_content>
        </.message>
      </.message_scroller_item>
    </.message_scroller_content>
  </.message_scroller_viewport>
  <.message_scroller_button />
</.message_scroller>
<p role="status" class="sr-only">
  {if @busy, do: "The assistant is answering.", else: "The answer is ready."}
</p>
<.prompt_input id="ask" on_submit="ask" on_stop="stop" busy={@busy} />
```

## Send only what is new

Three things keep a long conversation quick:

- `:key` on every list. LiveView then sends only the entry that changed, and not the list.
- An answer that is split into paragraphs, each with its `:key`. A new word sends the last paragraph again, not all of them.
- An entry that uses only its own values. If it also looks at something that changes with every word, such as `@answer`, every entry is sent again. Work such values out when the answer changes, not in `render`: what is made there counts as changed each time.

A model can send a hundred pieces a second. Collect them for 50 milliseconds and send them together: nobody sees the difference, and the phone has less to do.

Do not put the answer in a LiveView stream. A stream forgets its items once they are sent, so each word would send the whole message.

## Stop

Set `busy` while the answer is written, and give `prompt_input` an `on_stop`. The send button becomes a stop button and keeps the focus. The person can write the next question meanwhile; it is sent only when the answer has ended.

Keep what was written before the stop. People often have what they need by then.

```elixir
defmodule MyAppWeb.PromptInputDemo do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.InputGroup
  import MyAppWeb.Components.UI.PromptInput

  @impl true
  def mount(socket), do: {:ok, assign(socket, busy: false, turn: 0, said: nil, web: false)}

  # The answer is there, unless it was stopped or another one is on its way.
  @impl true
  def update(%{answered: turn}, %{assigns: %{turn: turn, busy: true}} = socket),
    do: {:ok, assign(socket, busy: false, said: "The answer is ready.")}

  def update(%{answered: _late}, socket), do: {:ok, socket}
  def update(assigns, socket), do: {:ok, assign(socket, assigns)}

  @impl true
  def handle_event("ask", %{"prompt" => text}, socket) do
    turn = socket.assigns.turn + 1
    send_update_after(socket.assigns.myself, [answered: turn], 4000)
    said = gettext("Sent: %{text}", text: text)
    {:noreply, assign(socket, busy: true, turn: turn, said: said)}
  end

  def handle_event("web", _params, socket), do: {:noreply, update(socket, :web, &(!&1))}

  def handle_event("stop", _params, socket),
    do:
      {:noreply,
       assign(socket, busy: false, said: "The answer was stopped.")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full max-w-lg gap-3">
      <.prompt_input
        id={"#{@id}-ask"}
        on_submit="ask"
        on_stop="stop"
        target={@myself}
        busy={@busy}
        placeholder="Ask for a report, a letter, a list…"
      >
        <:tools>
          <.input_group_button
            size="sm"
            class="aria-pressed:bg-accent aria-pressed:text-accent-foreground"
            aria-pressed={to_string(@web)}
            phx-click="web"
            phx-target={@myself}
          >
            <.icon name="globe" />Search the web
          </.input_group_button>
        </:tools>
      </.prompt_input>
      <p role="status" class="min-h-5 text-sm wrap-break-word text-muted-foreground">{@said}</p>
    </div>
    """
  end
end
```

## Tell it calmly

A screen reader that hears every word as it comes hears nothing else. So the list is quiet, with `announce={false}`, and one line with `role="status"` says two things: that the assistant is answering, and that the answer is ready. The person then reads the answer at their own pace.

Do not move the focus when an answer comes. Move it only when the button that had it is gone, as after a [confirmation](/mojaui/components/confirmation/).

## Ask before it acts

What an assistant may do is decided on the server, not on the page. When something cannot be undone, or costs money, or reaches other people, stop and ask. Show exactly what will happen, and wait for the answer in the process that does the work.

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

## Before you publish

- Text from a model is text. Write it with `{text}` and never with `raw/1`. If you turn Markdown into HTML, remove what is not on your list of tags.
- Let only links through that begin with `https://`.
- Limit the length of a question, how many a person can ask, and how many answers are written at once.
- Say that an assistant can be wrong, and show where its answer comes from.
