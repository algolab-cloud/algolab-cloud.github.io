# Kanban

A board of columns whose cards a person moves within a column and to another one.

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

## Installation

```bash
mix moja_ui.add kanban
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.kanban id="board" label="Orders" columns={@columns} on_change="move">
  <:card :let={card}>{card.label}</:card>
  <:empty>Nothing here.</:empty>
</.kanban>
```

`columns` is a list of maps, each with its cards. The `value` of a card is unique on the whole board.

```elixir
[
  %{value: "todo", label: "To do", cards: [%{value: "1", label: "Order 21"}]},
  %{value: "doing", label: "In progress", limit: 3, cards: [%{value: "2", label: "Order 22"}]}
]
```

## Answer the event

Letting go sends `on_change` once. Without an answer the card slides back, so put it in its new column:

```elixir
def handle_event("move", params, socket),
  do: {:noreply, update(socket, :columns, &MojaUI.Components.Kanban.move(&1, params))}
```

## Composition

```text
kanban
├── :card, :let={card}
├── :column_action, :let={column}
├── :column_footer, :let={column}
└── :empty, :let={column}
```

## Refuse a move

Leave `columns` as they were, and the card goes back. Say why beside the board or in a toast.

The browser stops a card at a full column, but only to help the person. Check the `limit` in your event handler too.

## Examples

### A limit per column

The column in the middle holds two cards and is full: it takes no third one until a card leaves.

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

### Columns that move and fold

Take a column by its grip. A folded one still takes cards, and the plus adds one.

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

### Close together

Small cards with a grip, columns that scroll, a line for the new place and a sum below.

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

### A move the server refuses

Only a paid order may be sent. Another one goes back to its column.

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

### With other people

The server changes the cards every second. The button moves one as if a colleague did.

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

### Right to left

The columns begin at the right, and the arrow keys turn round.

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

## About

<.kanban id="board" label="Orders" columns={@columns} on_change="move">
      <:card :let={card}>{card.label}</:card>
    </.kanban>

It moves things with the same script as `sortable`, so a mouse, a finger and the keys all
work, and a patch from the server in the middle of a move does not end it.

### Columns and cards

`columns` is a list of maps (atom or string keys):

  * `value` (unique) and `label`;
  * `cards`: a list of maps with `value` (unique on the board) and `label`, the name that
    is announced. Anything else in them is yours, for the `:card` slot. A card with
    `disabled` stays where it is;
  * `limit`: how many cards the column should hold;
  * `collapsed`: folded to a narrow strip, which still takes cards;
  * `tone`: a dot before the name, a chart or a status colour of the theme;
  * `disabled`: the column itself cannot be moved.

### The event

Letting go sends `on_change` once, with `item` (the card), `from` and `to` (columns),
`index` (the place in the new column, from 0) and `value` (the cards of the new column in
order). `move/2` puts the card there:

    def handle_event("move", params, socket),
      do: {:noreply, update(socket, :columns, &MojaUI.Components.Kanban.move(&1, params))}

The card waits at its new place for the answer. If the server does not move it, it slides
back, so a change is refused by doing nothing. Say why in a toast or beside the board.

### A limit

A column with `limit` shows "3/4". A full one takes no card from another column, and says
so. With `when_full="allow"` it does, and the count turns red. The browser only
helps here: check the limit in your event handler too.

### Columns in another order, and folded

With `on_column_change` every column has a grip in its head, and the event is as in
`sortable`: `MojaUI.Components.Sortable.reorder(columns, params, :value)`. With
`on_open_change` each has a button that folds it; the event has `value` (the column) and
`open`, and you set `collapsed`.

### Size

`column_width` is `sm`, `default`, `lg` or `fill`, which shares the room among them. `size="sm"` puts
the cards closer together. With `list_class="max-h-96"` the cards of a long column scroll in
it. On a phone a column is almost as wide as the screen, and the next one looks round the corner.

## API Reference

### `<.kanban>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` (Required) | `string` | `—` | The board's name for a screen reader. |
| `columns` (Required) | `list` | `—` | The columns with their cards, see above. |
| `on_change` | `any` | `nil` | Event name or `%JS{}`; receives `item`, `from`, `to`, `index` and `value`. |
| `on_column_change` | `any` | `nil` | Lets a person move the columns; receives `item`, `index` and `value`. |
| `on_open_change` | `any` | `nil` | Lets a person fold a column; receives `value` and `open`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `handle` | `"item" \| "start" \| "end"` | `"item"` | The whole card is the grip, or a grip at its start or end. |
| `indicator` | `"placeholder" \| "gap" \| "line"` | `"placeholder"` | What shows the new place: a faded copy, an empty box or a line. |
| `variant` | `"muted" \| "outline" \| "plain"` | `"muted"` | The column: a tray, a box with a border, or nothing. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` has less space. |
| `column_width` | `"sm" \| "default" \| "lg" \| "fill"` | `"default"` | How wide a column is. `fill` shares the room. |
| `when_full` | `"refuse" \| "allow"` | `"refuse"` | Whether a column at its `limit` takes a card from another one. |
| `disabled` | `boolean` | `false` | Nothing can be moved. |
| `class` | `any` | `nil` | On the wrapper. |
| `column_class` | `any` | `nil` | On every column. |
| `list_class` | `any` | `nil` | On the cards of a column, such as `max-h-96`. |
| `card_class` | `any` | `nil` | On every card. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `card` (Required) |  | What a card shows; `:let` is the card. |
| `column_action` |  | At the end of a column's head, such as a button; `:let` is the column. |
| `column_footer` |  | Under the cards of a column; `:let` is the column. |
| `empty` |  | In a column without cards; `:let` is the column. |

## API Reference (Go)

### `ui.Kanban`

`Kanban(p KanbanProps)`

Kanban renders a board of columns whose cards can be moved within and across columns.

| Field | Type | Description |
| --- | --- | --- |
| `ID` | `string` | The id of the element. |
| `Label` | `string` | The board's name for a screen reader. |
| `Columns` | `[]KanbanColumn` | The columns with their cards, see above. |
| `OnChange` | `moja.JS` | What is done then, such as `moja.Post("/save")`. |
| `OnColumnChange` | `moja.JS` | Lets a person move the columns; receives `item`, `index` and `value`. |
| `OnOpenChange` | `moja.JS` | OnOpenChange must be a moja.Post(...) when set; value and open are attached per column. |
| `Handle` | `string` | "item" (default), "start", or "end". |
| `Indicator` | `string` | "placeholder" (default), "gap", or "line". |
| `Variant` | `string` | "muted" (default), "outline", or "plain". |
| `Size` | `string` | "default" or "sm". |
| `ColumnWidth` | `string` | "default" (default), "sm", "lg", or "fill". |
| `WhenFull` | `string` | "refuse" (default) or "allow". |
| `Disabled` | `bool` | Nothing can be moved. |
| `Class` | `string` | On the wrapper. |
| `ColumnClass` | `string` | On every column. |
| `ListClass` | `string` |  |
| `CardClass` | `string` | On every card. |
| `Empty` | `templ.Component` | Empty is the default content for empty columns when a column's own Empty is nil. |
| `Attrs` | `templ.Attributes` | More attributes of the element, such as `hx-get`. |

### `ui.KanbanColumn`

KanbanColumn is one column of a Kanban board.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Tone` | `string` | Tone draws a coloured dot before the label (chart-1..chart-5, primary, muted, success, warning, info, destructive). |
| `Limit` | `*int` |  |
| `Collapsed` | `bool` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Cards` | `[]KanbanCard` |  |
| `Action` | `templ.Component` |  |
| `Footer` | `templ.Component` |  |
| `Empty` | `templ.Component` |  |

### `ui.KanbanCard`

KanbanCard is one card inside a KanbanColumn.

| Field | Type | Description |
| --- | --- | --- |
| `Value` | `string` |  |
| `Label` | `string` |  |
| `Disabled` | `bool` | Whether it is switched off. |
| `Content` | `templ.Component` |  |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Tab` | Moves to the grip of the next card, which shows while it has the focus |
| `Space`, `Enter` | Picks the card or the column up; again, puts it down |
| `ArrowUp`, `ArrowDown` | Moves the held card within its column |
| `ArrowLeft`, `ArrowRight` | Moves the held card to the next column that has room, or the held column by one |
| `Home`, `End` | Moves it to the first or the last place |
| `Escape` | Puts it back where it was, also while dragging |
