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

## Usakinishaji

```bash
mix moja_ui.add message_scroller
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

## Kibodi

Mtindo: hakuna

Haina vitufe vyake yenyewe. Kitufe cha kuruka ni `button` ya kawaida: `Tab` hukifikia, `Enter` au `Space` huamilisha. Mwonekano husogea kwa `PageDown`, `PageUp` na vitufe vya mishale unapokuwa na kitovu.
