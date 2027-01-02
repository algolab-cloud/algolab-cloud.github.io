# Spreadsheet

Gridi ya seli za kuandika, kunakili, kubandika, kujaza na kutendua, kama kwenye lahajedwali.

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

## Usakinishaji

```bash
mix moja_ui.add spreadsheet
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Matumizi

Safu wima yenye `kind` inaweza kubadilishwa; isiyo nayo inasomwa tu.

```heex
<.spreadsheet
  id="stock"
  label="Bidhaa"
  rows={@goods}
  query={@query}
  on_edit="edit"
  on_undo="undo"
  on_save="save"
  on_discard="discard"
>
  <:col label="Bidhaa" key="name" kind="text" width={200} />
  <:col label="Ipo" key="stock" kind="number" />
  <:col label="Rafu" key="shelf" kind="select" options={~w(A B C)} />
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

Anza na `query: MojaUI.TableQuery.new()` ndani ya `mount/3`.

## Muundo

```text
spreadsheet
└─ :col
```

## Kagua kila safu wima

`check/2` ni yako. Inarudisha `{:ok, value}` au `{:error, message}`, na inahitaji kipengele cha mwisho kinachokataa: jina la safu wima na maandishi vinatoka kwenye kivinjari. Kumbuka pia maandishi matupu, kwa sababu `Delete` inayatuma.

## Hifadhi mabadiliko mwenyewe

`MojaUI.TableQuery.changes/1` inatoa kilichobadilika, kama `%{id => %{column => value}}`. Kihifadhi, weka `rows` mpya, kisha ita `discard/1`. Bila hatua hiyo ya mwisho seli zinabaki na alama ya kutohifadhiwa.

## Spreadsheet au data table

Tumia `spreadsheet` kuandika na kubandika thamani nyingi. Tumia `data_table` yenye `editable` kwa jedwali linalosomwa kwanza na kubadilishwa mara chache.

## Mifano

### Bajeti kwa mwezi

Mstari chini ya gridi unajumlisha seli unazochagua. Jumla ya safu inafuata unachoandika.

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

### Zamu za kujaza

Andika M, E au N, au acha siku wazi. Chagua seli chache na ubonyeze Control na D kuzijaza kwenda chini. Hakuna zamu ya usiku Ijumaa, na seva inasema hivyo.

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

### Kusoma na kunakili

Hakuna safu wima yenye aina, kwa hiyo huwezi kuandika. Bado unaweza kunakili na kujumlisha seli.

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

## Kuhusu

Seva inamiliki kila thamani. Seli zinachorwa kutoka safu zako na kutoka rasimu zilizo kwenye `MojaUI.TableQuery`; hook ndogo inasogea kati ya seli, inachagua eneo na kutuma tukio moja lenye seli zote ambazo mtu amebadilisha:

```heex
<.spreadsheet id="stock" label="Stock" rows={@goods} query={@query}
  on_edit="edit" on_undo="undo" on_save="save" on_discard="discard">
  <:col label="Item" key="name" kind="text" width={200} />
  <:col label="In stock" key="stock" kind="number" />
  <:col :let={g} label="Status">{status(g)}</:col>
</.spreadsheet>
```

```elixir
def handle_event("edit", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.edit(&1, params, fn id, column, text -> check(id, column, text) end))}

def handle_event("undo", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.undo(&1, params, fn id, column, text -> check(id, column, text) end))}
```

Ni gridi, kwa hiyo ni kituo kimoja cha `Tab`: vitufe vya mishale vinasogea ndani yake. Kwa jedwali linalosomwa kwanza na kubadilishwa mara chache, tumia `data_table` yenye `editable`.

### Seli

Safu wima yenye `kind` inaweza kubadilishwa: `text`, `number`, `select` yenye `options`, au `switch`. Bila hiyo inasomwa tu, na kubandika kunaipita. Ukaguzi unaoipa `MojaUI.TableQuery.edit/3` unaweza kukataa seli mojamoja za ulichobandika: kila moja inabaki na maandishi yake, inawekwa alama, na ujumbe wake unasimama chini ya gridi. `:col` inaweza kuchora seli yenyewe; bila maudhui inaonyesha thamani.

### Nakili na bandika

Eneo linanakiliwa kama maandishi yenye tab, ambayo kila lahajedwali linasoma, na linabandikwa kutoka humo. Thamani moja iliyonakiliwa inajaza eneo lote. Kisichoenea kwenye gridi kinaachwa, na msomaji wa skrini anasikia seli ngapi zimebandikwa. Thamani zinanakiliwa jinsi zilivyohifadhiwa, si jinsi `:col` inavyozichora.

### Kutendua

`Undo` inarudi hatua moja, seli iliyoandikwa au ulichobandika chote, na inauliza ukaguzi uleule tena. Hatua ziko kwenye query. Kuhifadhi hakuziondoi.

### Kugusa

Mguso mmoja unachagua seli na wa pili unaifungua. Eneo, kunakili na kujaza vinahitaji kibodi: kuburuta kwa kidole kunasogeza gridi.

## Marejeo ya API

### `<.spreadsheet>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` |  |
| `label` (Inahitajika) | `string` | `—` | jina la gridi kwa teknolojia saidizi. |
| `rows` (Inahitajika) | `list` | `—` | safu, kwa mpangilio zinavyoonekana. |
| `query` (Inahitajika) | `any` | `—` | `MojaUI.TableQuery` inayoshika ambacho hakijahifadhiwa. |
| `row_key` | `any` | `nil` | function inayotoa ufunguo wa kipekee wa safu. Kawaida ni `id` ya safu. |
| `on_edit` (Inahitajika) | `any` | `—` | jina la tukio au `%JS{}`. Inatuma `cells`, orodha. |
| `on_undo` | `any` | `nil` | jina la tukio au `%JS{}`. Inatuma `way`: `undo` au `redo`. |
| `on_save` | `any` | `nil` | jina la tukio au `%JS{}` ya "Hifadhi". |
| `on_discard` | `any` | `nil` | jina la tukio au `%JS{}` ya "Acha mabadiliko". |
| `target` | `any` | `nil` | `phx-target` ya kila tukio. |
| `scroll_class` | `any` | `"max-h-96"` | urefu wa kisanduku ambamo safu zinasogea, chini ya kichwa kinachobaki. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `col` (Inahitajika) | `label`, `key`, `kind`, `options`, `width`, `align` | safu wima. `:let` inatoa safu pamoja na kilichoandikwa ndani yake. |

## Marejeo ya API (Go)

### `ui.Spreadsheet`

`Spreadsheet[T any](p SpreadsheetProps[T])`

Spreadsheet renders an editable spreadsheet grid backed by a TableQuery.

## Kibodi

Mtindo: Grid

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huingia kwenye gridi na kutoka. Unapoandika, huweka thamani na kwenda seli inayofuata |
| `ArrowUp`, `ArrowDown`, `ArrowLeft`, `ArrowRight` | Huenda seli inayofuata; kwa `Shift` hupanua eneo; kwa `Control` huenda ukingoni |
| `Home`, `End` | Huenda seli ya kwanza au ya mwisho ya safu; kwa `Control` ya gridi |
| `PageUp`, `PageDown` | Husogea safu kumi |
| `Enter`, `F2` | Hufungua seli kwa kuandika. Unapoandika, `Enter` huweka thamani na kushuka |
| Herufi au tarakimu | Huanza kuandika mahali pa thamani |
| `Escape` | Huacha kinachoandikwa, au eneo |
| `Space` | Hubadilisha swichi |
| `Delete`, `Backspace` | Hufuta thamani za eneo |
| `Control+A` | Huchagua kila seli |
| `Control+C`, `Control+X`, `Control+V` | Hunakili, hukata na kubandika eneo |
| `Control+D` | Hujaza eneo kwenda chini kutoka safu yake ya kwanza |
| `Control+Z`, `Control+Y` | Hutendua na kutenda tena, pia `Control+Shift+Z` |

Kwenye Mac, `Command` ni `Control`.
