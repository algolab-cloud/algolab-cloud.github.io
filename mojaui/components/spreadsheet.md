# Spreadsheet

A grid of cells to type, copy, paste, fill and undo in, as in a spreadsheet.

```elixir
defmodule MyAppWeb.SpreadsheetBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, tick: 0, table: TableQuery.new(), goods: goods())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, column, text -> check(column, text) end)
       )}

  def handle_event("discard", _params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.discard/1)}

  def handle_event("save", _params, socket) do
    changes = TableQuery.changes(socket.assigns.table)

    goods =
      for item <- socket.assigns.goods do
        # only the columns that `check/2` lets through can be here
        for {column, value} <- Map.get(changes, to_string(item.id), %{}), into: item do
          {String.to_existing_atom(column), value}
        end
      end

    {:noreply, socket |> assign(goods: goods) |> update(:table, &TableQuery.discard/1)}
  end

  defp check("name", text), do: {:ok, String.trim(text)}

  defp check(column, "") when column in ~w(stock price), do: {:ok, nil}

  defp check(column, text) when column in ~w(stock price) do
    case text |> String.replace([",", " "], "") |> Integer.parse() do
      {number, ""} when number >= 0 -> {:ok, number}
      {_number, ""} -> {:error, "Not below zero."}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check("shelf", shelf) when shelf in ~w(A B C), do: {:ok, shelf}
  defp check("shelf", _shelf), do: {:error, "The shelf is A, B or C."}
  defp check("sold", text) when text in ~w(true false), do: {:ok, text == "true"}
  defp check(_column, _text), do: {:error, "This cannot be changed."}

  defp goods do
    [
      %{
        id: 1,
        name: "Rice, 5 kg",
        stock: 42,
        price: 18_000,
        shelf: "A",
        sold: true
      },
      %{
        id: 2,
        name: "Beans, 1 kg",
        stock: 8,
        price: 3_500,
        shelf: "A",
        sold: true
      },
      %{
        id: 3,
        name: "Cooking oil, 3 l",
        stock: 0,
        price: 16_500,
        shelf: "B",
        sold: false
      },
      %{
        id: 4,
        name: "Tea, 250 g",
        stock: 65,
        price: 4_200,
        shelf: "C",
        sold: true
      },
      %{
        id: 5,
        name: "Sugar, 1 kg",
        stock: 20,
        price: 2_900,
        shelf: "C",
        sold: true
      }
    ]
  end

  defp worth(%{stock: stock, price: price}) when is_integer(stock) and is_integer(price),
    do: (stock * price) |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")

  defp worth(_item), do: "—"

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="w-full p-6">
      <.spreadsheet
        id="sheet"
        label="Stock"
        rows={@goods}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        on_save="save"
        on_discard="discard"
        target={@myself}
      >
        <:col label="Item" key="name" kind="text" width={180} />
        <:col label="In stock" key="stock" kind="number" width={96} />
        <:col label="Price in TZS" key="price" kind="number" />
        <:col :let={g} label="Worth" align="end">{worth(g)}</:col>
        <:col
          label="Shelf"
          key="shelf"
          kind="select"
          options={~w(A B C)}
          width={80}
        />
        <:col label="On sale" key="sold" kind="switch" width={88} />
      </.spreadsheet>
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
	"errors"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSpreadsheetBasic() Example { return newSpreadsheetBasic() }

func newSpreadsheetBasic() *spreadsheetBasic {
	return &spreadsheetBasic{
		table: moja.NewTableQuery(moja.TableQueryOptions{}),
		goods: []spreadsheetGood{
			{id: 1, name: "Rice, 5 kg", stock: new(42), price: new(18_000), shelf: "A", sold: true},
			{id: 2, name: "Beans, 1 kg", stock: new(8), price: new(3_500), shelf: "A", sold: true},
			{id: 3, name: "Cooking oil, 3 l", stock: new(0), price: new(16_500), shelf: "B", sold: false},
			{id: 4, name: "Tea, 250 g", stock: new(65), price: new(4_200), shelf: "C", sold: true},
			{id: 5, name: "Sugar, 1 kg", stock: new(20), price: new(2_900), shelf: "C", sold: true},
		},
	}
}

type spreadsheetGood struct {
	id         int
	name       string
	customName bool
	stock      *int
	price      *int
	shelf      string
	sold       bool
}

type spreadsheetBasic struct {
	count int
	table moja.TableQuery
	goods []spreadsheetGood
}

func (b *spreadsheetBasic) tick(n int) { b.count = n }

func (b *spreadsheetBasic) handle(e *Event) {
	check := func(_id, column, text string) (any, error) {
		return spreadsheetBasicCheck(e.ctx, column, text)
	}
	switch e.Name {
	case "edit":
		b.table = b.table.Edit(e.Form, check)
	case "undo":
		b.table = b.table.Undo(e.Form, check)
	case "discard":
		b.table = b.table.Discard()
	case "save":
		changes := b.table.Changes()
		for i := range b.goods {
			if rowChanges, ok := changes[strconv.Itoa(b.goods[i].id)]; ok {
				b.goods[i] = spreadsheetApplyGoodDrafts(b.goods[i], rowChanges)
			}
		}
		b.table = b.table.Discard()
	}
}

func spreadsheetBasicCheck(ctx context.Context, column, text string) (any, error) {
	switch column {
	case "name":
		return strings.TrimSpace(text), nil
	case "stock", "price":
		if text == "" {
			return nil, nil
		}
		clean := strings.NewReplacer(",", "", " ", "").Replace(text)
		n, err := strconv.Atoi(clean)
		if err != nil {
			return nil, errors.New("Write a whole number.")
		}
		if n < 0 {
			return nil, errors.New("Not below zero.")
		}
		return n, nil
	case "shelf":
		if text == "A" || text == "B" || text == "C" {
			return text, nil
		}
		return nil, errors.New("The shelf is A, B or C.")
	case "sold":
		if text == "true" || text == "false" {
			return text == "true", nil
		}
		return nil, errors.New("This cannot be changed.")
	default:
		return nil, errors.New("This cannot be changed.")
	}
}

func spreadsheetApplyGoodDrafts(g spreadsheetGood, drafts map[string]any) spreadsheetGood {
	for col, val := range drafts {
		switch col {
		case "name":
			if s, ok := val.(string); ok {
				g.name = s
				g.customName = true
			}
		case "stock":
			if val == nil {
				g.stock = nil
			} else if n, ok := val.(int); ok {
				g.stock = new(n)
			}
		case "price":
			if val == nil {
				g.price = nil
			} else if n, ok := val.(int); ok {
				g.price = new(n)
			}
		case "shelf":
			if s, ok := val.(string); ok {
				g.shelf = s
			}
		case "sold":
			if v, ok := val.(bool); ok {
				g.sold = v
			}
		}
	}
	return g
}

func spreadsheetGoodWorth(g spreadsheetGood) string {
	if g.stock == nil || g.price == nil {
		return "—"
	}
	digits := strconv.Itoa(*g.stock * *g.price)
	if len(digits) <= 3 {
		return digits
	}
	var out strings.Builder
	rem := len(digits) % 3
	if rem > 0 {
		out.WriteString(digits[:rem])
	}
	for i := rem; i < len(digits); i += 3 {
		if out.Len() > 0 {
			out.WriteByte(',')
		}
		out.WriteString(digits[i : i+3])
	}
	return out.String()
}

templ spreadsheetTextCell(s string) {
	{ s }
}

templ (b *spreadsheetBasic) view() {
	{{
		rows := make([]spreadsheetGood, len(b.goods))
		for i, g := range b.goods {
			if !g.customName {
				g.name = g.name
			}
			rows[i] = g
		}
	}}
	<div id="example" data-tick={ strconv.Itoa(b.count) } class="w-full p-6">
		@ui.Spreadsheet(ui.SpreadsheetProps[spreadsheetGood]{
			ID:          "sheet",
			Label:       "Stock",
			Rows:        rows,
			Query:       b.table,
			RowKey:      func(g spreadsheetGood) string { return strconv.Itoa(g.id) },
			ApplyDrafts: spreadsheetApplyGoodDrafts,
			OnEdit:      moja.Post("edit"),
			OnUndo:      moja.Post("undo"),
			OnSave:      moja.Post("save"),
			OnDiscard:   moja.Post("discard"),
			Columns: []ui.SpreadsheetCol[spreadsheetGood]{
				{Label: "Item", Key: "name", Kind: "text", Width: 180, Value: func(g spreadsheetGood) any { return g.name }},
				{Label: "In stock", Key: "stock", Kind: "number", Width: 96, Value: func(g spreadsheetGood) any { return g.stock }},
				{Label: "Price in TZS", Key: "price", Kind: "number", Value: func(g spreadsheetGood) any { return g.price }},
				{Label: "Worth", Align: "end", Cell: func(g spreadsheetGood) templ.Component { return spreadsheetTextCell(spreadsheetGoodWorth(g)) }},
				{Label: "Shelf", Key: "shelf", Kind: "select", Options: []string{"A", "B", "C"}, Width: 80, Value: func(g spreadsheetGood) any { return g.shelf }},
				{Label: "On sale", Key: "sold", Kind: "switch", Width: 88, Value: func(g spreadsheetGood) any { return g.sold }},
			},
		})
	</div>
}
```

## Installation

```bash
mix moja_ui.add spreadsheet
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

A column with a `kind` can be changed; one without is only read.

```heex
<.spreadsheet
  id="stock"
  label="Stock"
  rows={@goods}
  query={@query}
  on_edit="edit"
  on_undo="undo"
  on_save="save"
  on_discard="discard"
>
  <:col label="Item" key="name" kind="text" width={200} />
  <:col label="In stock" key="stock" kind="number" />
  <:col label="Shelf" key="shelf" kind="select" options={~w(A B C)} />
</.spreadsheet>
```

```elixir
alias MojaUI.TableQuery

def handle_event("edit", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end))}

def handle_event("undo", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.undo(&1, params, fn _id, column, text -> check(column, text) end))}

def handle_event("discard", _params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.discard/1)}
```

Start with `query: MojaUI.TableQuery.new()` in `mount/3`.

## Composition

```text
spreadsheet
└─ :col
```

## Check every column

`check/2` is yours. It returns `{:ok, value}` or `{:error, message}`, and it needs a last clause that refuses: the name of the column and the text come from the browser. Keep a blank text in mind too, because `Delete` sends one.

## Save the changes yourself

`MojaUI.TableQuery.changes/1` gives what changed, as `%{id => %{column => value}}`. Store it, assign the new `rows`, and call `discard/1`. Without that last step the cells stay marked as not saved.

## Spreadsheet or data table

Use `spreadsheet` to type and paste many values. Use `data_table` with `editable` for a table that is read first and changed now and then.

## Examples

### A budget by month

The line under the grid adds up the cells you choose. The total of a row follows what you type.

```elixir
defmodule MyAppWeb.SpreadsheetBudget do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  @months ~w(jan feb mar apr may jun)

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, month, text -> check(month, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, month, text -> check(month, text) end)
       )}

  defp check(month, "") when month in @months, do: {:ok, nil}

  defp check(month, text) when month in @months do
    case text |> String.replace(",", "") |> Integer.parse() do
      {number, ""} -> {:ok, number}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check(_month, _text), do: {:error, "This cannot be changed."}

  defp rows do
    for {{id, name}, n} <-
          Enum.with_index([
            {"rent", "Rent"},
            {"wages", "Wages"},
            {"power", "Power and water"},
            {"travel", "Travel"},
            {"other", "Other costs"}
          ]) do
      costs = for {month, m} <- Enum.with_index(@months), into: %{}, do: {month, cost(n, m)}
      Map.merge(costs, %{id: id, name: name})
    end
  end

  defp cost(0, _month), do: 600
  defp cost(n, month), do: rem(n * 137 + month * 53, 400) + 80

  defp names do
    [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June"
    ]
  end

  defp total(row), do: @months |> Enum.map(&(row[&1] || 0)) |> Enum.sum()

  def render(assigns) do
    assigns = assign(assigns, months: Enum.zip(@months, names()))

    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="budget"
        label="Budget in thousands"
        rows={rows()}
        row_key={& &1.id}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        target={@myself}
      >
        <:col :let={row} label="Cost" width={150}>{row.name}</:col>
        <:col :for={{key, name} <- @months} label={name} key={key} kind="number" width={92} />
        <:col :let={row} label="Total" align="end" width={96}>
          <span class="font-medium text-foreground">{total(row)}</span>
        </:col>
      </.spreadsheet>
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
	"errors"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSpreadsheetBudget() Example {
	return &spreadsheetBudget{table: moja.NewTableQuery(moja.TableQueryOptions{})}
}

type spreadsheetBudget struct {
	table moja.TableQuery
}

func (b *spreadsheetBudget) handle(e *Event) {
	check := func(_id, month, text string) (any, error) {
		found := false
		for _, m := range spreadsheetBudgetMonths {
			if m == month {
				found = true
				break
			}
		}
		if !found {
			return nil, errors.New("This cannot be changed.")
		}
		if text == "" {
			return nil, nil
		}
		n, err := strconv.Atoi(strings.ReplaceAll(text, ",", ""))
		if err != nil {
			return nil, errors.New("Write a whole number.")
		}
		return n, nil
	}
	switch e.Name {
	case "edit":
		b.table = b.table.Edit(e.Form, check)
	case "undo":
		b.table = b.table.Undo(e.Form, check)
	}
}

templ (b *spreadsheetBudget) view() {
	{{
		monthNames := []string{
			"January",
			"February",
			"March",
			"April",
			"May",
			"June",
		}
		cols := make([]ui.SpreadsheetCol[spreadsheetBudgetRow], 0, len(spreadsheetBudgetMonths)+2)
		cols = append(cols, ui.SpreadsheetCol[spreadsheetBudgetRow]{
			Label: "Cost",
			Width: 150,
			Cell:  func(r spreadsheetBudgetRow) templ.Component { return spreadsheetTextCell(r.name) },
		})
		for i, key := range spreadsheetBudgetMonths {
			k := key
			cols = append(cols, ui.SpreadsheetCol[spreadsheetBudgetRow]{
				Label: monthNames[i],
				Key:   k,
				Kind:  "number",
				Width: 92,
				Value: func(r spreadsheetBudgetRow) any { return r.months[k] },
			})
		}
		cols = append(cols, ui.SpreadsheetCol[spreadsheetBudgetRow]{
			Label: "Total",
			Align: "end",
			Width: 96,
			Cell:  func(r spreadsheetBudgetRow) templ.Component { return spreadsheetBoldCell(spreadsheetBudgetTotal(r)) },
		})
	}}
	<div id="example" class="w-full p-6">
		@ui.Spreadsheet(ui.SpreadsheetProps[spreadsheetBudgetRow]{
			ID:          "budget",
			Label:       "Budget in thousands",
			Rows:        spreadsheetBudgetRows(ctx),
			RowKey:      func(r spreadsheetBudgetRow) string { return r.id },
			ApplyDrafts: spreadsheetApplyBudgetDrafts,
			Query:       b.table,
			OnEdit:      moja.Post("edit"),
			OnUndo:      moja.Post("undo"),
			Columns:     cols,
		})
	</div>
}

templ spreadsheetTextCell(s string) {
	{ s }
}

templ spreadsheetBoldCell(s string) {
	<span class="font-medium text-foreground">{ s }</span>
}

var spreadsheetBudgetMonths = []string{"jan", "feb", "mar", "apr", "may", "jun"}

type spreadsheetBudgetRow struct {
	id     string
	name   string
	months map[string]*int
}

func spreadsheetBudgetRows(ctx context.Context) []spreadsheetBudgetRow {
	items := [][2]string{
		{"rent", "Rent"},
		{"wages", "Wages"},
		{"power", "Power and water"},
		{"travel", "Travel"},
		{"other", "Other costs"},
	}
	rows := make([]spreadsheetBudgetRow, len(items))
	for n, it := range items {
		costs := make(map[string]*int, len(spreadsheetBudgetMonths))
		for m, month := range spreadsheetBudgetMonths {
			v := 600
			if n != 0 {
				v = (n*137+m*53)%400 + 80
			}
			costs[month] = new(v)
		}
		rows[n] = spreadsheetBudgetRow{id: it[0], name: it[1], months: costs}
	}
	return rows
}

func spreadsheetApplyBudgetDrafts(row spreadsheetBudgetRow, drafts map[string]any) spreadsheetBudgetRow {
	copied := make(map[string]*int, len(row.months))
	for k, v := range row.months {
		copied[k] = v
	}
	for col, val := range drafts {
		if val == nil {
			copied[col] = nil
		} else if n, ok := val.(int); ok {
			copied[col] = new(n)
		}
	}
	row.months = copied
	return row
}

func spreadsheetBudgetTotal(row spreadsheetBudgetRow) string {
	sum := 0
	for _, m := range spreadsheetBudgetMonths {
		if v := row.months[m]; v != nil {
			sum += *v
		}
	}
	return strconv.Itoa(sum)
}
```

### Shifts to fill in

Write M, E or N, or leave the day free. Choose a few cells and press Control and D to fill them down. There is no night on Friday, and the server says so.

```elixir
defmodule MyAppWeb.SpreadsheetRoster do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  @days ~w(mon tue wed thu fri)

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  def handle_event("edit", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.edit(&1, params, fn _id, day, text -> check(day, text) end)
       )}

  def handle_event("undo", params, socket),
    do:
      {:noreply,
       update(
         socket,
         :table,
         &TableQuery.undo(&1, params, fn _id, day, text -> check(day, text) end)
       )}

  defp check(day, text) when day in @days do
    case {day, text |> String.trim() |> String.upcase()} do
      {_day, ""} -> {:ok, nil}
      {"fri", "N"} -> {:error, "There is no night on Friday."}
      {_day, shift} when shift in ~w(M E N) -> {:ok, shift}
      _ -> {:error, "Write M, E or N."}
    end
  end

  defp check(_day, _text), do: {:error, "This cannot be changed."}

  defp people do
    [
      %{
        id: "1",
        name: "Counter 1",
        mon: "M",
        tue: "M",
        wed: "E",
        thu: "E",
        fri: nil
      },
      %{
        id: "2",
        name: "Counter 2",
        mon: "E",
        tue: "E",
        wed: "N",
        thu: nil,
        fri: "M"
      },
      %{
        id: "3",
        name: "Store",
        mon: "N",
        tue: nil,
        wed: "M",
        thu: "M",
        fri: "E"
      },
      %{
        id: "4",
        name: "Delivery",
        mon: nil,
        tue: "N",
        wed: nil,
        thu: "M",
        fri: "M"
      }
    ]
  end

  defp days do
    [
      {"mon", "Monday"},
      {"tue", "Tuesday"},
      {"wed", "Wednesday"},
      {"thu", "Thursday"},
      {"fri", "Friday"}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="roster"
        label="Shifts of the week"
        rows={people()}
        query={@table}
        on_edit="edit"
        on_undo="undo"
        target={@myself}
      >
        <:col :let={p} label="Place" width={128}>{p.name}</:col>
        <:col :for={{key, name} <- days()} label={name} key={key} kind="text" width={104} />
      </.spreadsheet>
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
	"errors"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSpreadsheetRoster() Example {
	return &spreadsheetRoster{table: moja.NewTableQuery(moja.TableQueryOptions{})}
}

type spreadsheetRoster struct {
	table moja.TableQuery
}

func (r *spreadsheetRoster) handle(e *Event) {
	check := func(_id, day, text string) (any, error) {
		found := false
		for _, d := range spreadsheetRosterDays {
			if d == day {
				found = true
				break
			}
		}
		if !found {
			return nil, errors.New("This cannot be changed.")
		}
		shift := strings.ToUpper(strings.TrimSpace(text))
		if shift == "" {
			return nil, nil
		}
		if day == "fri" && shift == "N" {
			return nil, errors.New("There is no night on Friday.")
		}
		if shift == "M" || shift == "E" || shift == "N" {
			return shift, nil
		}
		return nil, errors.New("Write M, E or N.")
	}
	switch e.Name {
	case "edit":
		r.table = r.table.Edit(e.Form, check)
	case "undo":
		r.table = r.table.Undo(e.Form, check)
	}
}

templ (r *spreadsheetRoster) view() {
	{{
		dayNames := []string{
			"Monday",
			"Tuesday",
			"Wednesday",
			"Thursday",
			"Friday",
		}
		cols := make([]ui.SpreadsheetCol[spreadsheetPerson], 0, len(spreadsheetRosterDays)+1)
		cols = append(cols, ui.SpreadsheetCol[spreadsheetPerson]{
			Label: "Place",
			Width: 128,
			Cell:  func(p spreadsheetPerson) templ.Component { return spreadsheetTextCell(p.name) },
		})
		for i, key := range spreadsheetRosterDays {
			k := key
			cols = append(cols, ui.SpreadsheetCol[spreadsheetPerson]{
				Label: dayNames[i],
				Key:   k,
				Kind:  "text",
				Width: 104,
				Value: func(p spreadsheetPerson) any { return p.shifts[k] },
			})
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.Spreadsheet(ui.SpreadsheetProps[spreadsheetPerson]{
			ID:      "roster",
			Label:   "Shifts of the week",
			Rows:    spreadsheetRosterPeople(ctx),
			RowKey:  func(p spreadsheetPerson) string { return p.id },
			Query:   r.table,
			OnEdit:  moja.Post("edit"),
			OnUndo:  moja.Post("undo"),
			Columns: cols,
		})
	</div>
}

templ spreadsheetTextCell(s string) {
	{ s }
}

var spreadsheetRosterDays = []string{"mon", "tue", "wed", "thu", "fri"}

type spreadsheetPerson struct {
	id     string
	name   string
	shifts map[string]*string
}

func spreadsheetRosterPeople(ctx context.Context) []spreadsheetPerson {
	s := func(v string) *string { return new(v) }
	return []spreadsheetPerson{
		{id: "1", name: "Counter 1", shifts: map[string]*string{"mon": s("M"), "tue": s("M"), "wed": s("E"), "thu": s("E"), "fri": nil}},
		{id: "2", name: "Counter 2", shifts: map[string]*string{"mon": s("E"), "tue": s("E"), "wed": s("N"), "thu": nil, "fri": s("M")}},
		{id: "3", name: "Store", shifts: map[string]*string{"mon": s("N"), "tue": nil, "wed": s("M"), "thu": s("M"), "fri": s("E")}},
		{id: "4", name: "Delivery", shifts: map[string]*string{"mon": nil, "tue": s("N"), "wed": nil, "thu": s("M"), "fri": s("M")}},
	}
}
```

### To read and copy

No column has a kind, so nothing can be typed. A range still copies and adds up.

```elixir
defmodule MyAppWeb.SpreadsheetReadonly do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Spreadsheet

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new())}

  # nothing can be changed, so an event here is not from the grid
  def handle_event("edit", _params, socket), do: {:noreply, socket}

  defp readings do
    for {place, n} <-
          Enum.with_index([
            "Main tank",
            "Roof tank",
            "Garden"
          ]) do
      %{
        id: n,
        place: place,
        morning: 1240 - n * 310,
        noon: 1105 - n * 280,
        evening: 980 - n * 265
      }
    end
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.spreadsheet
        id="readings"
        label="Water in litres"
        rows={readings()}
        query={@table}
        on_edit="edit"
        target={@myself}
      >
        <:col label="Place" key="place" width={160} />
        <:col label="Morning" key="morning" align="end" />
        <:col label="Noon" key="noon" align="end" />
        <:col label="Evening" key="evening" align="end" />
      </.spreadsheet>
    </div>
    """
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openSpreadsheetReadonly() Example {
	return &spreadsheetReadonly{table: moja.NewTableQuery(moja.TableQueryOptions{})}
}

type spreadsheetReadonly struct {
	table moja.TableQuery
}

func (r *spreadsheetReadonly) handle(_ *Event) {}

templ (r *spreadsheetReadonly) view() {
	{{
		places := []string{"Main tank", "Roof tank", "Garden"}
		rows := make([]spreadsheetReading, len(places))
		for n, p := range places {
			rows[n] = spreadsheetReading{
				id:      n,
				place:   p,
				morning: 1240 - n*310,
				noon:    1105 - n*280,
				evening: 980 - n*265,
			}
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.Spreadsheet(ui.SpreadsheetProps[spreadsheetReading]{
			ID:     "readings",
			Label:  "Water in litres",
			Rows:   rows,
			RowKey: func(x spreadsheetReading) string { return strconv.Itoa(x.id) },
			Query:  r.table,
			OnEdit: moja.Post("edit"),
			Columns: []ui.SpreadsheetCol[spreadsheetReading]{
				{Label: "Place", Key: "place", Width: 160, Value: func(x spreadsheetReading) any { return x.place }},
				{Label: "Morning", Key: "morning", Align: "end", Value: func(x spreadsheetReading) any { return x.morning }},
				{Label: "Noon", Key: "noon", Align: "end", Value: func(x spreadsheetReading) any { return x.noon }},
				{Label: "Evening", Key: "evening", Align: "end", Value: func(x spreadsheetReading) any { return x.evening }},
			},
		})
	</div>
}

type spreadsheetReading struct {
	id      int
	place   string
	morning int
	noon    int
	evening int
}
```

## About

The server owns every value. The cells are drawn from your rows and from the
drafts in a `MojaUI.TableQuery`; a small hook moves between the cells, chooses a
range and sends one event with all the cells that a person changed:

    <.spreadsheet id="stock" label="Stock" rows={@goods} query={@query}
      on_edit="edit" on_undo="undo" on_save="save" on_discard="discard">
      <:col label="Item" key="name" kind="text" width={200} />
      <:col label="In stock" key="stock" kind="number" />
      <:col :let={g} label="Status">{status(g)}</:col>
    </.spreadsheet>

    def handle_event("edit", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.edit(&1, params, fn id, column, text -> check(id, column, text) end))}

    def handle_event("undo", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.undo(&1, params, fn id, column, text -> check(id, column, text) end))}

It is a grid, and so one stop for `Tab`: the arrow keys move inside it. For a table
that is read first and changed now and then, take `data_table` with `editable`.

### Cells

A column with a `kind` can be changed: `text`, `number`, `select` with `options`, or
`switch`. Without one it is only read, and a paste goes past it. The check that you
give to `MojaUI.TableQuery.edit/3` may refuse single cells of a paste: each keeps
its text, is marked, and its message stands under the grid. `:col` may draw the
cell itself; without content it shows the value.

### Copy and paste

A range is copied as text with tabs, which every spreadsheet reads, and pasted
from it. One copied value fills the whole range. What does not fit in the grid is
left out, and a screen reader hears how many cells were pasted. The values are
copied as they are stored, not as `:col` draws them.

### Undo

`Undo` goes back one step, a typed cell or a whole paste, and asks the same check
again. The steps are in the query, so they hold over a reconnect of the page only if
you keep the query. A save does not end them.

### Touch

A tap chooses a cell and a second tap opens it. A range, copy and fill need a
keyboard: a drag with a finger scrolls the grid.

## API Reference

### `<.spreadsheet>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` (Required) | `string` | `—` | The accessible name of the grid. |
| `rows` (Required) | `list` | `—` | The rows, in the order in which they show. |
| `query` (Required) | `any` | `—` | The `MojaUI.TableQuery` that holds what is not saved. |
| `row_key` | `any` | `nil` | A function from a row to its unique key. Defaults to the row's `id`. |
| `on_edit` (Required) | `any` | `—` | Event name or `%JS{}`. Sends `cells`, a list. |
| `on_undo` | `any` | `nil` | Event name or `%JS{}`. Sends `way`: `undo` or `redo`. |
| `on_save` | `any` | `nil` | Event name or `%JS{}` of "Save". |
| `on_discard` | `any` | `nil` | Event name or `%JS{}` of "Discard". |
| `target` | `any` | `nil` | `phx-target` for every event. |
| `scroll_class` | `any` | `"max-h-96"` | The height of the box in which the rows scroll, under a heading that stays. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `col` (Required) | `label`, `key`, `kind`, `options`, `width`, `align` | A column. `:let` gives the row with what was typed in it. |

## API Reference (Go)

### `ui.Spreadsheet`

`Spreadsheet[T any](p SpreadsheetProps[T])`

Spreadsheet renders an editable spreadsheet grid backed by a TableQuery.

## Keyboard

Pattern: Grid

| Key | Action |
| --- | --- |
| `Tab` | Moves into the grid and out of it. While typing, keeps the value and goes to the next cell |
| `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` | Move to the next cell; with `Shift` make the range larger; with `Control` go to the edge |
| `Home`, `End` | Move to the first or last cell of the row; with `Control` of the grid |
| `PageUp`, `PageDown` | Move ten rows |
| `Enter`, `F2` | Opens the cell for typing. While typing, `Enter` keeps the value and goes down |
| A letter or a digit | Starts typing in place of the value |
| `Escape` | Gives up what is being typed, or the range |
| `Space` | Turns a switch |
| `Delete`, `Backspace` | Clear the range |
| `Control+A` | Chooses every cell |
| `Control+C`, `Control+X`, `Control+V` | Copy, cut and paste the range |
| `Control+D` | Fills the range down from its first row |
| `Control+Z`, `Control+Y` | Undo and redo, also `Control+Shift+Z` |
