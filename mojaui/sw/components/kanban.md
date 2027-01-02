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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"slices"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanBasic() Example { return newKanbanBasic() }

func newKanbanBasic() *kanbanBasic {
	return &kanbanBasic{
		cols: []kanbanExCol{
			{
				value: "todo", label: "To do", tone: "muted",
				cards: []kanbanExCard{
					{value: "roof", label: "Measure the roof", who: "AM", urgent: "warning"},
					{value: "quote", label: "Send the quote", who: "JK"},
					{value: "permit", label: "Ask for the permit", who: "AM"},
				},
			},
			{
				value: "doing", label: "In progress", tone: "info",
				cards: []kanbanExCard{
					{value: "panels", label: "Order the panels", who: "LN", urgent: "destructive-soft"},
					{value: "cables", label: "Lay the cables", who: "JK"},
				},
			},
			{
				value: "done", label: "Done", tone: "success",
				cards: []kanbanExCard{
					{value: "visit", label: "First visit", who: "LN"},
				},
			},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

type kanbanBasic struct {
	cols []kanbanExCol
}

func (k *kanbanBasic) handle(e *Event) {
	if e.Name == "move" {
		kanbanMoveCard(k.cols, e.get("item"), e.get("to"), e.int("index"))
	}
}

templ kanbanBasicCard(label, who, urgent string) {
	<p class="font-medium">{ label }</p>
	<div class="mt-2 flex items-center gap-2">
		if urgent != "" {
			@ui.Badge(ui.BadgeProps{Variant: urgent}) {
				if urgent == "warning" {
					This week
				} else {
					Late
				}
			}
		}
		@ui.Avatar(ui.AvatarProps{Size: "sm", Class: "ms-auto"}) {
			@ui.AvatarFallback(ui.PartProps{}) {
				{ who }
			}
		}
	</div>
}

templ (k *kanbanBasic) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			for _, card := range c.cards {
				lbl := card.label
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanBasicCard(lbl, card.who, card.urgent),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value: c.value,
				Label: c.label,
				Tone:  c.tone,
				Cards: cards,
			})
		}
	}}
	<div id="example" class="w-full">
		@ui.Kanban(ui.KanbanProps{
			ID:          "board",
			Label:       "Installations",
			Columns:     cols,
			ColumnWidth: "fill",
			OnChange:    moja.Post("move"),
		})
	</div>
}
```

## Usakinishaji

```bash
mix moja_ui.add kanban
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanLimits() Example { return newKanbanLimits() }

func newKanbanLimits() *kanbanLimits {
	makeTickets := func(nums ...int) []kanbanExCard {
		out := make([]kanbanExCard, 0, len(nums))
		for _, n := range nums {
			out = append(out, kanbanExCard{value: strconv.Itoa(n), num: n})
		}
		return out
	}
	return &kanbanLimits{
		cols: []kanbanExCol{
			{value: "todo", label: "To do", cards: makeTickets(1, 2, 3)},
			{value: "doing", label: "In progress", limit: new(2), cards: makeTickets(4, 5)},
			{value: "done", label: "Done", cards: nil},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

templ kanbanText(s string) {
	{ s }
}

type kanbanLimits struct {
	cols []kanbanExCol
}

func (k *kanbanLimits) handle(e *Event) {
	if e.Name == "move" {
		from, to := e.get("from"), e.get("to")
		for _, c := range k.cols {
			if c.value == to && from != to && c.limit != nil && len(c.cards) >= *c.limit {
				return
			}
		}
		kanbanMoveCard(k.cols, e.get("item"), to, e.int("index"))
	}
}

templ (k *kanbanLimits) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			for _, card := range c.cards {
				lbl := fmt.Sprintf("Ticket %v", card.num)
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanText(lbl),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value: c.value,
				Label: c.label,
				Limit: c.limit,
				Cards: cards,
			})
		}
	}}
	<div id="example" class="w-full">
		@ui.Kanban(ui.KanbanProps{
			ID:          "limits",
			Label:       "Tickets",
			Columns:     cols,
			ColumnWidth: "fill",
			Variant:     "outline",
			Indicator:   "gap",
			OnChange:    moja.Post("move"),
			Empty:       kanbanText("Drop a finished ticket here."),
		})
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanColumns() Example { return newKanbanColumns() }

func newKanbanColumns() *kanbanColumns {
	makeCards := func(nums ...int) []kanbanExCard {
		out := make([]kanbanExCard, 0, len(nums))
		for _, n := range nums {
			out = append(out, kanbanExCard{value: strconv.Itoa(n), num: n})
		}
		return out
	}
	return &kanbanColumns{
		next: 6,
		cols: []kanbanExCol{
			{value: "new", label: "New", tone: "chart-1", cards: makeCards(1, 2)},
			{value: "called", label: "Called", tone: "chart-2", cards: makeCards(3)},
			{value: "quoted", label: "Quoted", tone: "chart-3", cards: makeCards(4)},
			{value: "lost", label: "Lost", tone: "muted", collapsed: true, cards: makeCards(5)},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

type kanbanColumns struct {
	cols []kanbanExCol
	next int
}

func (k *kanbanColumns) handle(e *Event) {
	switch e.Name {
	case "move":
		kanbanMoveCard(k.cols, e.get("item"), e.get("to"), e.int("index"))
	case "move_column":
		k.cols = ui.SortableReorder(k.cols, e.all("value"), func(c kanbanExCol) string { return c.value })
	case "fold":
		val := e.get("value")
		open := e.get("open") == "true"
		for i := range k.cols {
			if k.cols[i].value == val {
				k.cols[i].collapsed = !open
			}
		}
	case "add":
		val := e.get("column")
		for i := range k.cols {
			if k.cols[i].value == val {
				k.cols[i].cards = append(k.cols[i].cards, kanbanExCard{value: strconv.Itoa(k.next), num: k.next})
				k.next++
			}
		}
	}
}

templ kanbanText(s string) {
	{ s }
}

templ kanbanColumnsAction(colValue, colLabel string) {
	@ui.Button(ui.ButtonProps{
		Variant: "ghost",
		Size:    "icon-sm",
		Label:   fmt.Sprintf("Add to %v", colLabel),
		Attrs:   moja.Attrs(moja.OnClick(moja.Post("add")), templ.Attributes{"phx-value-column": colValue}),
	}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
	}
}

templ (k *kanbanColumns) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			colLabel := c.label
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			for _, card := range c.cards {
				lbl := fmt.Sprintf("Customer %v", card.num)
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanText(lbl),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value:     c.value,
				Label:     colLabel,
				Tone:      c.tone,
				Collapsed: c.collapsed,
				Cards:     cards,
				Action:    kanbanColumnsAction(c.value, colLabel),
			})
		}
	}}
	<div id="example" class="w-full">
		@ui.Kanban(ui.KanbanProps{
			ID:             "sales",
			Label:          "Customers",
			Columns:        cols,
			ColumnWidth:    "sm",
			OnChange:       moja.Post("move"),
			OnColumnChange: moja.Post("move_column"),
			OnOpenChange:   moja.Post("fold"),
		})
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanCompact() Example { return newKanbanCompact() }

func newKanbanCompact() *kanbanCompact {
	makeRange := func(from, to int) []kanbanExCard {
		out := make([]kanbanExCard, 0, to-from+1)
		for n := from; n <= to; n++ {
			out = append(out, kanbanExCard{value: strconv.Itoa(n), num: 100 + n, sum: n * 25})
		}
		return out
	}
	return &kanbanCompact{
		cols: []kanbanExCol{
			{value: "open", label: "Open", cards: makeRange(1, 12)},
			{value: "sent", label: "Sent", cards: makeRange(13, 16)},
			{value: "paid", label: "Paid", cards: makeRange(17, 19)},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

type kanbanCompact struct {
	cols []kanbanExCol
}

func (k *kanbanCompact) handle(e *Event) {
	if e.Name == "move" {
		kanbanMoveCard(k.cols, e.get("item"), e.get("to"), e.int("index"))
	}
}

templ kanbanCompactCard(label string, sum int) {
	<span class="flex justify-between gap-2">
		<span class="truncate">{ label }</span>
		<span class="text-muted-foreground tabular-nums">{ strconv.Itoa(sum) }</span>
	</span>
}

templ kanbanCompactFooter(total int) {
	<p class="flex justify-between border-t px-1 pt-2 text-xs text-muted-foreground tabular-nums">
		<span>Total</span>
		<span>{ strconv.Itoa(total) }</span>
	</p>
}

templ (k *kanbanCompact) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			total := 0
			for _, card := range c.cards {
				total += card.sum
				lbl := fmt.Sprintf("Invoice %v", card.num)
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanCompactCard(lbl, card.sum),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value:  c.value,
				Label:  c.label,
				Cards:  cards,
				Footer: kanbanCompactFooter(total),
			})
		}
	}}
	<div id="example" class="w-full">
		@ui.Kanban(ui.KanbanProps{
			ID:          "invoices",
			Label:       "Invoices",
			Columns:     cols,
			Size:        "sm",
			ColumnWidth: "sm",
			Handle:      "start",
			Indicator:   "line",
			ListClass:   "max-h-64",
			OnChange:    moja.Post("move"),
		})
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanRefused() Example { return newKanbanRefused() }

func newKanbanRefused() *kanbanRefused {
	return &kanbanRefused{
		cols: []kanbanExCol{
			{
				value: "ready", label: "Ready",
				cards: []kanbanExCard{
					{value: "a", num: 21, paid: true},
					{value: "b", num: 22, paid: false},
				},
			},
			{value: "sent", label: "Sent", cards: nil},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

type kanbanRefused struct {
	cols    []kanbanExCol
	refused string
}

func (k *kanbanRefused) handle(e *Event) {
	if e.Name == "move" {
		item, to := e.get("item"), e.get("to")
		for _, c := range k.cols {
			for _, card := range c.cards {
				if card.value == item {
					if to == "sent" && !card.paid {
						k.refused = fmt.Sprintf("Order %v", card.num)
						return
					}
				}
			}
		}
		k.refused = ""
		kanbanMoveCard(k.cols, item, to, e.int("index"))
	}
}

templ kanbanRefusedCard(label string, paid bool) {
	<p class="font-medium">{ label }</p>
	<p class="text-xs text-muted-foreground">
		if paid {
			Paid
		} else {
			Not paid
		}
	</p>
}

templ (k *kanbanRefused) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			for _, card := range c.cards {
				lbl := fmt.Sprintf("Order %v", card.num)
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanRefusedCard(lbl, card.paid),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value: c.value,
				Label: c.label,
				Cards: cards,
			})
		}
	}}
	<div id="example" class="mx-auto grid w-full max-w-2xl gap-3">
		@ui.Kanban(ui.KanbanProps{
			ID:          "sending",
			Label:       "Orders",
			Columns:     cols,
			ColumnWidth: "fill",
			OnChange:    moja.Post("move"),
		})
		<p role="status" class="min-h-5 text-sm text-destructive">
			if k.refused != "" {
				{ fmt.Sprintf("%v is not paid yet.", k.refused) }
			}
		</p>
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanLive() Example { return newKanbanLive() }

func newKanbanLive() *kanbanLive {
	makeRange := func(from, to int) []kanbanExCard {
		out := make([]kanbanExCard, 0, to-from+1)
		for n := from; n <= to; n++ {
			out = append(out, kanbanExCard{value: strconv.Itoa(n), num: n, start: n * 7})
		}
		return out
	}
	return &kanbanLive{
		cols: []kanbanExCol{
			{value: "waiting", label: "Waiting", cards: makeRange(1, 4)},
			{value: "talking", label: "Talking", cards: makeRange(5, 6)},
			{value: "closed", label: "Finished", cards: makeRange(7, 7)},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

type kanbanLive struct {
	cols  []kanbanExCol
	count int
}

func (k *kanbanLive) tick(n int) { k.count = n }

func (k *kanbanLive) handle(e *Event) {
	switch e.Name {
	case "move":
		kanbanMoveCard(k.cols, e.get("item"), e.get("to"), e.int("index"))
	case "colleague":
		if len(k.cols) > 0 && len(k.cols[0].cards) > 0 {
			last := k.cols[0].cards[len(k.cols[0].cards)-1]
			kanbanMoveCard(k.cols, last.value, "talking", 0)
		}
	}
}

templ kanbanLiveCard(label string, seconds int) {
	<span class="flex justify-between gap-2">
		{ label }
		<span class="text-muted-foreground tabular-nums">
			{ fmt.Sprintf("%v s", seconds) }
		</span>
	</span>
}

templ (k *kanbanLive) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			for _, card := range c.cards {
				lbl := fmt.Sprintf("Customer %v", card.num)
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanLiveCard(lbl, card.start+k.count),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value: c.value,
				Label: c.label,
				Cards: cards,
			})
		}
	}}
	<div id="example" class="grid w-full justify-items-start gap-4">
		@ui.Button(ui.ButtonProps{
			Variant: "outline",
			Size:    "sm",
			Attrs:   moja.OnClick(moja.Post("colleague")),
		}) {
			A colleague takes one
		}
		@ui.Kanban(ui.KanbanProps{
			ID:          "desk",
			Label:       "Customers",
			Columns:     cols,
			ColumnWidth: "fill",
			Class:       "w-full",
			OnChange:    moja.Post("move"),
		})
	</div>
}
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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openKanbanRtl() Example { return newKanbanRTL() }

func newKanbanRTL() *kanbanRTL {
	makeTickets := func(nums ...int) []kanbanExCard {
		out := make([]kanbanExCard, 0, len(nums))
		for _, n := range nums {
			out = append(out, kanbanExCard{value: strconv.Itoa(n), num: n})
		}
		return out
	}
	return &kanbanRTL{
		cols: []kanbanExCol{
			{value: "a", label: "To do", cards: makeTickets(1, 2, 3)},
			{value: "b", label: "Done", cards: makeTickets(4)},
		},
	}
}

type kanbanExCard struct {
	value  string
	label  string // the text in English
	num    int    // when > 0, label is formatted with number
	who    string
	urgent string
	sum    int
	start  int
	paid   bool
}

type kanbanExCol struct {
	value     string
	label     string
	tone      string
	limit     *int
	collapsed bool
	cards     []kanbanExCard
}

func kanbanMoveCard(cols []kanbanExCol, item, to string, index int) {
	var found *kanbanExCard
	toIdx := -1
	for i := range cols {
		if cols[i].value == to {
			toIdx = i
		}
		for j := range cols[i].cards {
			if cols[i].cards[j].value == item {
				c := cols[i].cards[j]
				found = &c
			}
		}
	}
	if found == nil || toIdx < 0 {
		return
	}
	for i := range cols {
		cols[i].cards = slices.DeleteFunc(cols[i].cards, func(c kanbanExCard) bool { return c.value == item })
	}
	idx := max(index, 0)
	if idx > len(cols[toIdx].cards) {
		idx = len(cols[toIdx].cards)
	}
	cols[toIdx].cards = slices.Insert(cols[toIdx].cards, idx, *found)
}

templ kanbanText(s string) {
	{ s }
}

type kanbanRTL struct {
	cols []kanbanExCol
}

func (k *kanbanRTL) handle(e *Event) {
	if e.Name == "move" {
		kanbanMoveCard(k.cols, e.get("item"), e.get("to"), e.int("index"))
	}
}

templ (k *kanbanRTL) view() {
	{{
		cols := make([]ui.KanbanColumn, 0, len(k.cols))
		for _, c := range k.cols {
			cards := make([]ui.KanbanCard, 0, len(c.cards))
			for _, card := range c.cards {
				lbl := fmt.Sprintf("Ticket %v", card.num)
				cards = append(cards, ui.KanbanCard{
					Value:   card.value,
					Label:   lbl,
					Content: kanbanText(lbl),
				})
			}
			cols = append(cols, ui.KanbanColumn{
				Value: c.value,
				Label: c.label,
				Cards: cards,
			})
		}
	}}
	<div id="example" dir="rtl" class="w-full">
		@ui.Kanban(ui.KanbanProps{
			ID:       "board-rtl",
			Label:    "Tickets",
			Columns:  cols,
			OnChange: moja.Post("move"),
		})
	</div>
}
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

## Marejeo ya API (Go)

### `ui.Kanban`

`Kanban(p KanbanProps)`

Kanban renders a board of columns whose cards can be moved within and across columns.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `ID` | `string` | kitambulisho cha ubao. |
| `Label` | `string` | jina la ubao kwa kisoma skrini. |
| `Columns` | `[]KanbanColumn` | safu na kadi zake. |
| `OnChange` | `moja.JS` | Kinachofanyika hapo, kama `moja.Post("/save")`. |
| `OnColumnChange` | `moja.JS` | inaruhusu kuhamisha safu; inapokea `item`, `index` na `value`. |
| `OnOpenChange` | `moja.JS` | inaruhusu kukunja safu; inapokea `value` na `open`. |
| `Handle` | `string` | kadi nzima ni kishikio (`item`), au kishikio mwanzoni au mwishoni. |
| `Indicator` | `string` | kinachoonyesha mahali papya: `placeholder`, `gap` au `line`. |
| `Variant` | `string` | safu ni trei (`muted`), kisanduku chenye mpaka (`outline`) au bila kitu (`plain`). |
| `Size` | `string` | `sm` ina nafasi ndogo. |
| `ColumnWidth` | `string` | upana wa safu: `sm`, `default`, `lg`, au `fill` inayogawana nafasi. |
| `WhenFull` | `string` | kama safu iliyofikia `limit` inachukua kadi (`allow`) au inakataa (`refuse`). |
| `Disabled` | `bool` | hakuna kinachohamishika. |
| `Class` | `string` | kwenye kifungashio. |
| `ColumnClass` | `string` | kwenye kila safu. |
| `ListClass` | `string` | kwenye kadi za safu, kama `max-h-96`. |
| `CardClass` | `string` | kwenye kila kadi. |
| `Empty` | `templ.Component` | Empty is the default content for empty columns when a column's own Empty is nil. |
| `Attrs` | `templ.Attributes` | Sifa za ziada za elementi, kama `hx-get`. |

### `ui.KanbanColumn`

KanbanColumn is one column of a Kanban board.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Tone` | `string` | Tone draws a coloured dot before the label (chart-1..chart-5, primary, muted, success, warning, info, destructive). |
| `Limit` | `*int` |  |
| `Collapsed` | `bool` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Cards` | `[]KanbanCard` |  |
| `Action` | `templ.Component` |  |
| `Footer` | `templ.Component` |  |
| `Empty` | `templ.Component` |  |

### `ui.KanbanCard`

KanbanCard is one card inside a KanbanColumn.

| Sehemu | Aina | Maelezo |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Disabled` | `bool` | Kama kimezimwa. |
| `Content` | `templ.Component` |  |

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
