# Kanban

Ubao wa safu wima ambazo kadi zake mtu anazihamisha ndani ya safu na kwenda nyingine.

```elixir
defmodule MyAppWeb.KanbanBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Avatar
  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Kanban

  @impl true
  def update(assigns, socket),
    do: {:ok, socket |> assign(assigns) |> assign_new(:columns, &columns/0)}

  @impl true
  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :columns, &move(&1, params))}

  defp columns do
    [
      %{
        value: "todo",
        label: "To do",
        tone: "muted",
        cards: [
          card("roof", "Measure the roof", "AM", "warning"),
          card("quote", "Send the quote", "JK", nil),
          card("permit", "Ask for the permit", "AM", nil)
        ]
      },
      %{
        value: "doing",
        label: "In progress",
        tone: "info",
        cards: [
          card("panels", "Order the panels", "LN", "destructive-soft"),
          card("cables", "Lay the cables", "JK", nil)
        ]
      },
      %{
        value: "done",
        label: "Done",
        tone: "success",
        cards: [card("visit", "First visit", "LN", nil)]
      }
    ]
  end

  defp card(value, label, who, urgent),
    do: %{value: value, label: label, who: who, urgent: urgent}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.kanban
        id="board"
        label="Installations"
        columns={@columns}
        column_width="fill"
        on_change="move"
        target={@myself}
      >
        <:card :let={card}>
          <p class="font-medium">{card.label}</p>
          <div class="mt-2 flex items-center gap-2">
            <.badge :if={card.urgent} variant={card.urgent}>
              {if card.urgent == "warning",
                do: "This week",
                else: "Late"}
            </.badge>
            <.avatar size="sm" class="ms-auto">
              <.avatar_fallback>{card.who}</.avatar_fallback>
            </.avatar>
          </div>
        </:card>
      </.kanban>
    </div>
    """
  end
end
```

## Usakinishaji

```bash
mix moja_ui.add kanban
```

## Matumizi

```heex
<.kanban id="board" label="Oda" columns={@columns} on_change="move">
  <:card :let={card}>{card.label}</:card>
  <:empty>Hakuna kitu hapa.</:empty>
</.kanban>
```

`columns` ni orodha ya ramani, kila moja na kadi zake. `value` ya kadi ni ya pekee kwenye ubao mzima.

```elixir
[
  %{value: "todo", label: "Ya kufanya", cards: [%{value: "1", label: "Oda 21"}]},
  %{value: "doing", label: "Inaendelea", limit: 3, cards: [%{value: "2", label: "Oda 22"}]}
]
```

## Jibu tukio

Ukiachia, `on_change` inatumwa mara moja. Bila jibu kadi inateleza kurudi, kwa hiyo iweke kwenye safu yake mpya:

```elixir
def handle_event("move", params, socket),
  do: {:noreply, update(socket, :columns, &MojaUI.Components.Kanban.move(&1, params))}
```

## Muundo

```text
kanban
├── :card, :let={card}
├── :column_action, :let={column}
├── :column_footer, :let={column}
└── :empty, :let={column}
```

## Kataa uhamisho

Acha `columns` zilivyokuwa, na kadi inarudi. Eleza sababu kando ya ubao au kwa taarifa.

Kivinjari kinazuia kadi kwenye safu iliyojaa, lakini ni kumsaidia mtu tu. Angalia `limit` kwenye seva pia.

## Mifano

### Kikomo kwa kila safu

Safu ya katikati inachukua kadi mbili na imejaa: haichukui ya tatu mpaka moja iondoke.

```elixir
defmodule MyAppWeb.KanbanLimits do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kanban

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:columns, fn ->
       [
         column("todo", "To do", nil, [1, 2, 3]),
         column("doing", "In progress", 2, [4, 5]),
         column("done", "Done", nil, [])
       ]
     end)}
  end

  defp column(value, label, limit, numbers) do
    cards =
      for n <- numbers,
          do: %{value: n, label: gettext("Ticket %{number}", number: n)}

    %{value: value, label: label, limit: limit, cards: cards}
  end

  @impl true
  def handle_event("move", %{"from" => from, "to" => to} = params, socket) do
    column = Enum.find(socket.assigns.columns, &(&1.value == to))
    full = column.limit && length(column.cards) >= column.limit

    # The browser helps, the server decides.
    if from != to and full,
      do: {:noreply, socket},
      else: {:noreply, update(socket, :columns, &move(&1, params))}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.kanban
        id="limits"
        label="Tickets"
        columns={@columns}
        column_width="fill"
        variant="outline"
        indicator="gap"
        on_change="move"
        target={@myself}
      >
        <:card :let={card}>{card.label}</:card>
        <:empty>Drop a finished ticket here.</:empty>
      </.kanban>
    </div>
    """
  end
end
```

### Safu zinazohama na kujikunja

Shika safu kwa kishikio chake. Iliyokunjwa bado inapokea kadi, na alama ya kujumlisha inaongeza moja.

```elixir
defmodule MyAppWeb.KanbanColumns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Kanban
  import MyAppWeb.Components.UI.Sortable, only: [reorder: 3]

  @impl true
  def update(assigns, socket),
    do:
      {:ok,
       socket
       |> assign(assigns)
       |> assign_new(:columns, &columns/0)
       |> assign_new(:next, fn -> 6 end)}

  defp columns do
    [
      column("new", "New", "chart-1", [1, 2], false),
      column("called", "Called", "chart-2", [3], false),
      column("quoted", "Quoted", "chart-3", [4], false),
      column("lost", "Lost", "muted", [5], true)
    ]
  end

  defp column(value, label, tone, numbers, collapsed) do
    %{
      value: value,
      label: label,
      tone: tone,
      collapsed: collapsed,
      cards: Enum.map(numbers, &card/1)
    }
  end

  defp card(n), do: %{value: n, label: gettext("Customer %{number}", number: n)}

  @impl true
  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :columns, &move(&1, params))}

  def handle_event("move_column", params, socket),
    do: {:noreply, update(socket, :columns, &reorder(&1, params, :value))}

  def handle_event("fold", %{"value" => value, "open" => open}, socket),
    do: {:noreply, change(socket, value, &%{&1 | collapsed: !open})}

  def handle_event("add", %{"column" => value}, socket) do
    card = card(socket.assigns.next)

    {:noreply,
     socket |> change(value, &%{&1 | cards: &1.cards ++ [card]}) |> update(:next, &(&1 + 1))}
  end

  defp change(socket, value, fun) do
    update(socket, :columns, fn columns ->
      Enum.map(columns, &if(&1.value == value, do: fun.(&1), else: &1))
    end)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.kanban
        id="sales"
        label="Customers"
        columns={@columns}
        column_width="sm"
        on_change="move"
        on_column_change="move_column"
        on_open_change="fold"
        target={@myself}
      >
        <:card :let={card}>{card.label}</:card>
        <:column_action :let={column}>
          <.button
            variant="ghost"
            size="icon-sm"
            phx-click="add"
            phx-value-column={column.value}
            phx-target={@myself}
            label={gettext("Add to %{name}", name: column.label)}
          >
            <.icon name="plus" />
          </.button>
        </:column_action>
      </.kanban>
    </div>
    """
  end
end
```

### Kwa ukaribu

Kadi ndogo zenye kishikio, safu zinazosogea, mstari wa mahali papya na jumla chini.

```elixir
defmodule MyAppWeb.KanbanCompact do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kanban

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:columns, fn ->
       [
         column("open", "Open", 1..12),
         column("sent", "Sent", 13..16),
         column("paid", "Paid", 17..19)
       ]
     end)}
  end

  defp column(value, label, numbers) do
    cards =
      for n <- numbers,
          do: %{
            value: n,
            label: gettext("Invoice %{number}", number: 100 + n),
            sum: n * 25
          }

    %{value: value, label: label, cards: cards}
  end

  @impl true
  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :columns, &move(&1, params))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full">
      <.kanban
        id="invoices"
        label="Invoices"
        columns={@columns}
        size="sm"
        column_width="sm"
        handle="start"
        indicator="line"
        list_class="max-h-64"
        on_change="move"
        target={@myself}
      >
        <:card :let={card}>
          <span class="flex justify-between gap-2">
            <span class="truncate">{card.label}</span>
            <span class="text-muted-foreground tabular-nums">{card.sum}</span>
          </span>
        </:card>
        <:column_footer :let={column}>
          <p class="flex justify-between border-t px-1 pt-2 text-xs text-muted-foreground tabular-nums">
            <span>Total</span>
            <span>{column.cards |> Enum.map(& &1.sum) |> Enum.sum()}</span>
          </p>
        </:column_footer>
      </.kanban>
    </div>
    """
  end
end
```

### Uhamisho ambao seva inakataa

Oda iliyolipwa tu ndiyo inaweza kutumwa. Nyingine inarudi kwenye safu yake.

```elixir
defmodule MyAppWeb.KanbanRefused do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kanban

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:refused, fn -> nil end)
     |> assign_new(:columns, fn ->
       [
         %{
           value: "ready",
           label: "Ready",
           cards: [
             %{
               value: "a",
               label: gettext("Order %{number}", number: 21),
               paid: true
             },
             %{
               value: "b",
               label: gettext("Order %{number}", number: 22),
               paid: false
             }
           ]
         },
         %{value: "sent", label: "Sent", cards: []}
       ]
     end)}
  end

  @impl true
  def handle_event("move", %{"item" => item, "to" => to} = params, socket) do
    card =
      socket.assigns.columns |> Enum.flat_map(& &1.cards) |> Enum.find(&(&1.value == item))

    if to == "sent" and not card.paid do
      {:noreply, assign(socket, refused: card.label)}
    else
      {:noreply, socket |> assign(refused: nil) |> update(:columns, &move(&1, params))}
    end
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="mx-auto grid w-full max-w-2xl gap-3">
      <.kanban
        id="sending"
        label="Orders"
        columns={@columns}
        column_width="fill"
        on_change="move"
        target={@myself}
      >
        <:card :let={card}>
          <p class="font-medium">{card.label}</p>
          <p class="text-xs text-muted-foreground">
            {if card.paid, do: "Paid", else: "Not paid"}
          </p>
        </:card>
      </.kanban>
      <p role="status" class="min-h-5 text-sm text-destructive">
        {if @refused, do: gettext("%{name} is not paid yet.", name: @refused)}
      </p>
    </div>
    """
  end
end
```

### Pamoja na wengine

Seva inabadilisha kadi kila sekunde. Kitufe kinahamisha moja kana kwamba mwenzako amefanya hivyo.

```elixir
defmodule MyAppWeb.KanbanLive do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Kanban

  @impl true
  def mount(socket), do: {:ok, assign(socket, :tick, 0)}

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:tick, fn -> 0 end)
     |> assign_new(:columns, fn ->
       [
         column("waiting", "Waiting", 1..4),
         column("talking", "Talking", 5..6),
         column("closed", "Finished", 7..7)
       ]
     end)}
  end

  defp column(value, label, numbers) do
    cards =
      for n <- numbers,
          do: %{
            value: n,
            label: gettext("Customer %{number}", number: n),
            start: n * 7
          }

    %{value: value, label: label, cards: cards}
  end

  @impl true
  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :columns, &move(&1, params))}

  # The last one that waits goes to the top of the next column.
  def handle_event("colleague", _params, socket) do
    {:noreply,
     update(socket, :columns, fn [waiting | _] = columns ->
       case List.last(waiting.cards) do
         nil -> columns
         card -> move(columns, %{"item" => card.value, "to" => "talking", "index" => 0})
       end
     end)}
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full justify-items-start gap-4">
      <.button variant="outline" size="sm" phx-click="colleague" phx-target={@myself}>
        A colleague takes one
      </.button>
      <.kanban
        id="desk"
        label="Customers"
        columns={@columns}
        column_width="fill"
        class="w-full"
        on_change="move"
        target={@myself}
      >
        <:card :let={card}>
          <span class="flex justify-between gap-2">
            {card.label}
            <span class="text-muted-foreground tabular-nums">
              {gettext("%{count} s", count: card.start + @tick)}
            </span>
          </span>
        </:card>
      </.kanban>
    </div>
    """
  end
end
```

### Kulia kwenda kushoto

Safu zinaanzia kulia, na vitufe vya mishale vinageuka.

```elixir
defmodule MyAppWeb.KanbanRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Kanban

  @impl true
  def update(assigns, socket) do
    {:ok,
     socket
     |> assign(assigns)
     |> assign_new(:columns, fn ->
       [
         %{value: "a", label: "To do", cards: cards(1..3)},
         %{value: "b", label: "Done", cards: cards(4..4)}
       ]
     end)}
  end

  defp cards(numbers) do
    for n <- numbers,
        do: %{value: n, label: gettext("Ticket %{number}", number: n)}
  end

  @impl true
  def handle_event("move", params, socket),
    do: {:noreply, update(socket, :columns, &move(&1, params))}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="w-full">
      <.kanban
        id="board-rtl"
        label="Tickets"
        columns={@columns}
        on_change="move"
        target={@myself}
      >
        <:card :let={card}>{card.label}</:card>
      </.kanban>
    </div>
    """
  end
end
```

## Kuhusu

```heex
<.kanban id="board" label="Oda" columns={@columns} on_change="move">
  <:card :let={card}>{card.label}</:card>
</.kanban>
```

Inahamisha vitu kwa hati ileile ya `sortable`, kwa hiyo kipanya, kidole na vitufe vyote vinafanya kazi, na badiliko la seva katikati ya uhamisho haliukatishi.

`columns` ni orodha ya ramani: `value` na `label`; `cards`, kila moja na `value` ya pekee na `label`; na ukitaka `limit`, `collapsed`, `tone` na `disabled`. Vingine vyote ndani ya kadi ni vyako, kwa slot ya `:card`.

Ukiachia, `on_change` inatumwa mara moja na `item` (kadi), `from` na `to` (safu), `index` (nafasi mpya, kuanzia 0) na `value` (kadi za safu mpya kwa mpangilio):

```elixir
def handle_event("move", params, socket),
  do: {:noreply, update(socket, :columns, &MojaUI.Components.Kanban.move(&1, params))}
```

Kadi inasubiri jibu mahali papya. Seva isipoihamisha, inateleza kurudi. Eleza sababu kwa taarifa au kando ya ubao.

Safu yenye `limit` inaonyesha "3/4". Ikijaa haichukui kadi kutoka safu nyingine, na inasema hivyo. Kivinjari kinasaidia tu: angalia kikomo kwenye seva pia.

Kwa `on_column_change` kila safu ina kishikio, na tukio ni kama la `sortable`: `Sortable.reorder(columns, params, :value)`. Kwa `on_open_change` kila safu ina kitufe cha kuikunja; unaweka `collapsed`.

## Marejeo ya API

### `<.kanban>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | kitambulisho cha ubao. |
| `label` (Inahitajika) | `string` | `—` | jina la ubao kwa kisoma skrini. |
| `columns` (Inahitajika) | `list` | `—` | safu na kadi zake. |
| `on_change` | `any` | `nil` | jina la tukio au `%JS{}`; inapokea `item`, `from`, `to`, `index` na `value`. |
| `on_column_change` | `any` | `nil` | inaruhusu kuhamisha safu; inapokea `item`, `index` na `value`. |
| `on_open_change` | `any` | `nil` | inaruhusu kukunja safu; inapokea `value` na `open`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `handle` | `"item" \| "start" \| "end"` | `"item"` | kadi nzima ni kishikio (`item`), au kishikio mwanzoni au mwishoni. |
| `indicator` | `"placeholder" \| "gap" \| "line"` | `"placeholder"` | kinachoonyesha mahali papya: `placeholder`, `gap` au `line`. |
| `variant` | `"muted" \| "outline" \| "plain"` | `"muted"` | safu ni trei (`muted`), kisanduku chenye mpaka (`outline`) au bila kitu (`plain`). |
| `size` | `"default" \| "sm"` | `"default"` | `sm` ina nafasi ndogo. |
| `column_width` | `"sm" \| "default" \| "lg" \| "fill"` | `"default"` | upana wa safu: `sm`, `default`, `lg`, au `fill` inayogawana nafasi. |
| `when_full` | `"refuse" \| "allow"` | `"refuse"` | kama safu iliyofikia `limit` inachukua kadi (`allow`) au inakataa (`refuse`). |
| `disabled` | `boolean` | `false` | hakuna kinachohamishika. |
| `class` | `any` | `nil` | kwenye kifungashio. |
| `column_class` | `any` | `nil` | kwenye kila safu. |
| `list_class` | `any` | `nil` | kwenye kadi za safu, kama `max-h-96`. |
| `card_class` | `any` | `nil` | kwenye kila kadi. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kifungashio. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `card` (Inahitajika) |  | kinachoonyeshwa na kadi; `:let` ni kadi. |
| `column_action` |  | mwisho wa kichwa cha safu, kama kitufe; `:let` ni safu. |
| `column_footer` |  | chini ya kadi za safu; `:let` ni safu. |
| `empty` |  | ndani ya safu isiyo na kadi; `:let` ni safu. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Inakwenda kwenye kishikio cha kadi inayofuata, kinachoonekana kikiwa na fokasi |
| `Space`, `Enter` | Inachukua kadi au safu; tena, inaiweka chini |
| `ArrowUp`, `ArrowDown` | Inahamisha kadi ndani ya safu yake |
| `ArrowLeft`, `ArrowRight` | Inahamisha kadi kwenda safu inayofuata yenye nafasi, au safu kwa hatua moja |
| `Home`, `End` | Inaipeleka nafasi ya kwanza au ya mwisho |
| `Escape` | Inairudisha ilipokuwa, hata wakati wa kuburuta |
