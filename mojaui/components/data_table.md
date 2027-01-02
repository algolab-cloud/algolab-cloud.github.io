# Data Table

A table with sorting, selection, bulk actions and pages, which becomes cards on a narrow screen.

```elixir
defmodule MyAppWeb.DataTableBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  alias MojaUI.TableQuery

  # The assign is `table`, because the docs page hands every example its URL as
  # `query`. Call it what you like.

  def mount(socket) do
    table = TableQuery.new(page_size: 5, sort_keys: ~w(number date amount))

    {:ok,
     assign(socket,
       tick: 0,
       table: table,
       invoices: invoices(),
       term: "",
       columns: ~w(status date amount)
     )}
  end

  # Another filter starts at its first page.
  def handle_event("filter", %{"term" => term}, socket),
    do: {:noreply, socket |> assign(term: term) |> update(:table, &TableQuery.paginate(&1, 1))}

  def handle_event("column", %{"value" => column, "checked" => checked}, socket) do
    columns = List.delete(socket.assigns.columns, column)
    {:noreply, assign(socket, columns: if(checked, do: [column | columns], else: columns))}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  def handle_event("select", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params))}

  # The keys come from the server's own query, cut to the rows the person sees.
  def handle_event("delete", _params, socket) do
    %{table: table, invoices: invoices, term: term} = socket.assigns
    shown = for invoice <- matching(invoices, term), do: invoice.id
    keys = table |> TableQuery.keep(shown) |> TableQuery.selected()
    invoices = Enum.reject(invoices, &(to_string(&1.id) in keys))

    {:noreply,
     assign(socket, invoices: invoices, table: TableQuery.select(table, %{"none" => ""}))}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <div class="flex items-center gap-2">
        <form
          id="invoices-filter"
          phx-change="filter"
          phx-submit="filter"
          phx-target={@myself}
          class="min-w-0 flex-1"
        >
          <.input
            name="term"
            value={@term}
            aria-label="Filter invoices"
            placeholder="Filter invoices…"
            autocomplete="off"
            phx-debounce="200"
            class="max-w-xs"
          />
        </form>
        <.dropdown_menu id="invoices-columns">
          <.dropdown_menu_trigger>
            <.button variant="outline">
              Columns<.icon name="chevron-down" />
            </.button>
          </.dropdown_menu_trigger>
          <.dropdown_menu_content align="end">
            <.dropdown_menu_checkbox_item
              :for={{column, text} <- columns()}
              value={column}
              checked={column in @columns}
              on_change="column"
              target={@myself}
            >
              {text}
            </.dropdown_menu_checkbox_item>
          </.dropdown_menu_content>
        </.dropdown_menu>
      </div>
      <.data_table
        id="invoices"
        label="Invoices"
        rows={matching(@invoices, @term)}
        query={@table}
        on_sort="sort"
        on_page="page"
        on_select="select"
        target={@myself}
      >
        <:col :let={i} label="Invoice" sort_key="number" class="font-medium">
          {i.number}
        </:col>
        <:col :let={i} :if={"status" in @columns} label="Status">
          <.badge variant={if i.paid, do: "secondary", else: "outline"}>
            {if i.paid, do: "Paid", else: "Pending"}
          </.badge>
        </:col>
        <:col
          :let={i}
          :if={"date" in @columns}
          label="Date"
          sort_key="date"
        >
          {Calendar.strftime(i.date, "%d/%m/%Y")}
        </:col>
        <:col
          :let={i}
          :if={"amount" in @columns}
          label="Amount"
          sort_key="amount"
          align="end"
        >
          {i.amount}.00
        </:col>
        <:bulk>
          <.button
            variant="outline"
            size="sm"
            phx-click={JS.push("delete") |> JS.focus(to: "#invoices-select-all")}
            phx-target={@myself}
          >
            Delete
          </.button>
        </:bulk>
        <:empty title={empty(@term)} />
      </.data_table>
    </div>
    """
  end

  defp columns do
    [
      {"status", "Status"},
      {"date", "Date"},
      {"amount", "Amount"}
    ]
  end

  defp empty(""), do: "No invoices yet"
  defp empty(_term), do: "No invoice matches"

  defp matching(invoices, term) do
    term = term |> String.trim() |> String.downcase()
    Enum.filter(invoices, &String.contains?(String.downcase(&1.number), term))
  end

  defp invoices do
    for {amount, n} <-
          Enum.with_index([250, 150, 350, 450, 90, 550, 200, 300, 1200, 75, 640, 180], 1) do
      %{
        id: n,
        number: "INV" <> String.pad_leading("#{n}", 3, "0"),
        paid: rem(n, 3) != 0,
        date: Date.add(~D[2026-01-05], rem(n * 37, 100)),
        amount: amount
      }
    end
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"net/url"
	"slices"
	"strconv"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableBasic() Example {
	return &dataTableBasic{
		table:    moja.NewTableQuery(moja.TableQueryOptions{PageSize: 5, SortKeys: []string{"number", "date", "amount"}}),
		invoices: dataTableBasicInvoices(),
		columns:  []string{"status", "date", "amount"},
	}
}

func dataTableBasicInvoices() []dataTableBasicInvoice {
	amounts := []int{250, 150, 350, 450, 90, 550, 200, 300, 1200, 75, 640, 180}
	base := time.Date(2026, 1, 5, 0, 0, 0, 0, time.UTC)
	out := make([]dataTableBasicInvoice, len(amounts))
	for i, amt := range amounts {
		n := i + 1
		out[i] = dataTableBasicInvoice{
			id:     n,
			number: fmt.Sprintf("INV%03d", n),
			paid:   n%3 != 0,
			date:   base.AddDate(0, 0, (n*37)%100),
			amount: amt,
		}
	}
	return out
}

type dataTableBasic struct {
	table    moja.TableQuery
	invoices []dataTableBasicInvoice
	term     string
	columns  []string
}

func (b *dataTableBasic) matching() []dataTableBasicInvoice {
	term := strings.ToLower(strings.TrimSpace(b.term))
	if term == "" {
		return b.invoices
	}
	out := make([]dataTableBasicInvoice, 0, len(b.invoices))
	for _, inv := range b.invoices {
		if strings.Contains(strings.ToLower(inv.number), term) {
			out = append(out, inv)
		}
	}
	return out
}

func (b *dataTableBasic) handle(e *Event) {
	switch e.Name {
	case "filter":
		b.term = e.get("term")
		b.table = b.table.GoToPage(1)
	case "column":
		col := e.get("value")
		checked := e.get("checked") == "true"
		b.columns = slices.DeleteFunc(b.columns, func(s string) bool { return s == col })
		if checked {
			b.columns = append([]string{col}, b.columns...)
		}
	case "sort":
		b.table = b.table.Sort(e.Form)
	case "page":
		b.table = b.table.Paginate(e.Form)
	case "select":
		b.table = b.table.Select(e.Form)
	case "delete":
		shown := b.matching()
		keys := make([]string, len(shown))
		for i, inv := range shown {
			keys[i] = strconv.Itoa(inv.id)
		}
		del := b.table.Keep(keys).Selected()
		b.invoices = slices.DeleteFunc(b.invoices, func(inv dataTableBasicInvoice) bool {
			return slices.Contains(del, strconv.Itoa(inv.id))
		})
		b.table = b.table.Select(url.Values{"none": {""}})
	}
}

templ (b *dataTableBasic) view() {
	{{
		cols := []ui.DataTableCol[dataTableBasicInvoice]{
			{
				Label:   "Invoice",
				SortKey: "number",
				Field:   func(i dataTableBasicInvoice) any { return i.number },
				Class:   "font-medium",
				Cell:    func(i dataTableBasicInvoice) templ.Component { return dataTableText(i.number) },
			},
		}
		if slices.Contains(b.columns, "status") {
			cols = append(cols, ui.DataTableCol[dataTableBasicInvoice]{
				Label: "Status",
				Cell:  func(i dataTableBasicInvoice) templ.Component { return dataTableBasicBadge(i.paid) },
			})
		}
		if slices.Contains(b.columns, "date") {
			cols = append(cols, ui.DataTableCol[dataTableBasicInvoice]{
				Label:   "Date",
				SortKey: "date",
				Field:   func(i dataTableBasicInvoice) any { return i.date },
				Cell:    func(i dataTableBasicInvoice) templ.Component { return dataTableText(i.date.Format("02/01/2006")) },
			})
		}
		if slices.Contains(b.columns, "amount") {
			cols = append(cols, ui.DataTableCol[dataTableBasicInvoice]{
				Label:   "Amount",
				SortKey: "amount",
				Field:   func(i dataTableBasicInvoice) any { return i.amount },
				Align:   "end",
				Cell:    func(i dataTableBasicInvoice) templ.Component { return dataTableText(fmt.Sprintf("%d.00", i.amount)) },
			})
		}
		emptyTitle := "No invoices yet"
		if b.term != "" {
			emptyTitle = "No invoice matches"
		}
		menuCols := []struct{ key, text string }{
			{"status", "Status"},
			{"date", "Date"},
			{"amount", "Amount"},
		}
		q := b.table
	}}
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		<div class="flex items-center gap-2">
			<form
				id="invoices-filter"
				{ moja.On("change", moja.Post("filter"))... }
				{ moja.On("submit", moja.Post("filter"))... }
				class="min-w-0 flex-1"
			>
				@ui.Input(ui.InputProps{
					Control: ui.Control{Name: "term", Value: b.term},
					Class:   "max-w-xs",
					Attrs: templ.Attributes{
						"aria-label":   "Filter invoices",
						"placeholder":  "Filter invoices…",
						"autocomplete": "off",
						"phx-debounce": "200",
					},
				})
			</form>
			@ui.DropdownMenu(ui.DropdownMenuProps{ID: "invoices-columns"}) {
				@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
					@ui.Button(ui.ButtonProps{Variant: "outline"}) {
						Columns
						@ui.Icon(ui.IconProps{Name: "chevron-down"})
					}
				}
				@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
					for _, mc := range menuCols {
						@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
							Value:    mc.key,
							Checked:  slices.Contains(b.columns, mc.key),
							OnChange: moja.Post("column"),
						}) {
							{ mc.text }
						}
					}
				}
			}
		</div>
		@ui.DataTable(ui.DataTableProps[dataTableBasicInvoice]{
			ID:       "invoices",
			Label:    "Invoices",
			Rows:     b.matching(),
			Query:    &q,
			RowKey:   func(i dataTableBasicInvoice) string { return strconv.Itoa(i.id) },
			OnSort:   moja.Post("sort"),
			OnPage:   moja.Post("page"),
			OnSelect: moja.Post("select"),
			Columns:  cols,
			Bulk:     func([]string) templ.Component { return dataTableBasicBulk() },
			Empty:    &ui.DataTableEmpty{Title: emptyTitle},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableBasicInvoice struct {
	id     int
	number string
	paid   bool
	date   time.Time
	amount int
}

templ dataTableBasicBadge(paid bool) {
	if paid {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Paid
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			Pending
		}
	}
}

templ dataTableBasicBulk() {
	@ui.Button(ui.ButtonProps{
		Variant: "outline",
		Size:    "sm",
		Attrs:   moja.OnClick(moja.Post("delete").Then(moja.Focus("#invoices-select-all"))),
	}) {
		Delete
	}
}
```

## Installation

```bash
mix moja_ui.add data_table
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
```

## Usage

```heex
<.data_table id="team" label="Team" rows={@members}>
  <:col :let={m} label="Name">{m.name}</:col>
</.data_table>
```

Add `query` with `on_sort`, `on_page` and `on_select` for sorting, pages and selection.

## Composition

```text
data_table
├─ :toolbar
├─ :filters
├─ :group
├─ :col
├─ :detail
├─ :action
├─ :bulk
└─ :empty
```

## Groups

```heex
<.data_table id="shops" label="Shops" rows={@shops} query={@query} group_by={:region} on_group="group">
  <:col :let={s} label="Shop">{s.name}</:col>
  <:col :let={s} label="Orders" align="end" subtotal={fn rows -> Enum.sum(Enum.map(rows, & &1.orders)) end}>{s.orders}</:col>
</.data_table>
```

`on_group` lets a person close a group. With `total` the table sees one page only: give `group_count`, and a `subtotal` that takes the key of the group as a second argument.

## Rows under rows

```heex
<.data_table id="plan" label="Plan" rows={@tasks} query={@query} children={:tasks} on_branch="branch">
  <:col :let={t} label="Task">{t.name}</:col>
</.data_table>
```

`rows` holds the top rows, and each names its own under `children`. The selection holds the rows at the ends only, not the parents.

## Editing in place

```heex
<.data_table id="stock" label="Stock" rows={@goods} query={@query} on_edit="edit" on_save="save" on_discard="discard">
  <:col :let={g} label="Item">{g.name}</:col>
  <:col :let={g} label="In stock" key="stock" editable="number">{g.stock}</:col>
</.data_table>
```

```elixir
alias MojaUI.TableQuery

def handle_event("group", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.toggle_group(&1, params))}

def handle_event("branch", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.toggle_branch(&1, params))}

def handle_event("edit", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.edit(&1, params, fn _id, column, text -> check(column, text) end))}
```

`check/2` is yours and returns `{:ok, value}` or `{:error, message}`. Give it a last clause that refuses: the name of the column comes from the browser. On "Save" store `TableQuery.changes/1`, assign the new rows and call `TableQuery.discard/1`.

## Accessibility

Give the table a `label`. On a narrow screen the rows become cards.

## Data table or table

`table` is markup only. `data_table` adds sorting, selection, pages and states.

## Examples

### In a frame

The rows on a raised panel, with a toolbar above and the pager below.

```elixir
defmodule MyAppWeb.DataTableFrame do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Input

  alias MojaUI.TableQuery

  def mount(socket) do
    table = TableQuery.new(page_size: 3, sort_keys: ~w(number customer amount))
    {:ok, assign(socket, table: table, term: "")}
  end

  def handle_event("search", %{"term" => term}, socket),
    do: {:noreply, socket |> assign(term: term) |> update(:table, &TableQuery.paginate(&1, 1))}

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  defp matching(term) do
    term = term |> String.trim() |> String.downcase()
    Enum.filter(orders(), &String.contains?(String.downcase(&1.customer <> &1.number), term))
  end

  defp orders do
    [
      %{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
      %{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
      %{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
      %{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500}
    ]
  end

  defp status(%{status: "paid"} = assigns),
    do: ~H|<.badge variant="success">Paid</.badge>|

  defp status(%{status: "pending"} = assigns),
    do: ~H|<.badge variant="warning">Pending</.badge>|

  defp status(assigns),
    do: ~H|<.badge variant="destructive-soft">Overdue</.badge>|

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="orders-frame"
        variant="frame"
        label="Orders"
        rows={matching(@term)}
        query={@table}
        on_sort="sort"
        on_page="page"
        target={@myself}
      >
        <:toolbar>
          <p class="me-auto text-sm font-medium">Orders</p>
          <form
            id="orders-frame-search"
            phx-change="search"
            phx-submit="search"
            phx-target={@myself}
          >
            <.input
              name="term"
              value={@term}
              size="sm"
              aria-label="Search orders"
              placeholder="Search orders…"
              autocomplete="off"
              phx-debounce="200"
              class="w-44"
            />
          </form>
          <.button variant="outline" size="sm"><.icon name="plus" />New order</.button>
        </:toolbar>
        <:col
          :let={o}
          label="Order number"
          sort_key="number"
          class="font-medium"
        >
          {o.number}
        </:col>
        <:col :let={o} label="Customer" sort_key="customer">
          {o.customer}
        </:col>
        <:col :let={o} label="Status"><.status status={o.status} /></:col>
        <:col :let={o} label="Amount" sort_key="amount" align="end">
          {money(o.amount)}
        </:col>
        <:empty title="No order matches" />
      </.data_table>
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableFrame() Example {
	return &dataTableFrame{
		table: moja.NewTableQuery(moja.TableQueryOptions{PageSize: 3, SortKeys: []string{"number", "customer", "amount"}}),
	}
}

type dataTableFrame struct {
	table moja.TableQuery
	term  string
}

func (f *dataTableFrame) handle(e *Event) {
	switch e.Name {
	case "search":
		f.term = e.get("term")
		f.table = f.table.GoToPage(1)
	case "sort":
		f.table = f.table.Sort(e.Form)
	case "page":
		f.table = f.table.Paginate(e.Form)
	}
}

templ (f *dataTableFrame) view() {
	{{
		term := strings.ToLower(strings.TrimSpace(f.term))
		var rows []dataTableOrder
		for _, o := range dataTableOrders() {
			if term == "" || strings.Contains(strings.ToLower(o.customer+o.number), term) {
				rows = append(rows, o)
			}
		}
		q := f.table
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableOrder]{
			ID:      "orders-frame",
			Variant: "frame",
			Label:   "Orders",
			Rows:    rows,
			Query:   &q,
			RowKey:  func(o dataTableOrder) string { return strconv.Itoa(o.id) },
			OnSort:  moja.Post("sort"),
			OnPage:  moja.Post("page"),
			Toolbar: dataTableFrameToolbar(f.term),
			Columns: []ui.DataTableCol[dataTableOrder]{
				{Label: "Order number", SortKey: "number", Field: func(o dataTableOrder) any { return o.number }, Class: "font-medium", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.number) }},
				{Label: "Customer", SortKey: "customer", Field: func(o dataTableOrder) any { return o.customer }, Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.customer) }},
				{Label: "Status", Cell: func(o dataTableOrder) templ.Component { return dataTableOrderStatus(o.status) }},
				{Label: "Amount", SortKey: "amount", Field: func(o dataTableOrder) any { return o.amount }, Align: "end", Cell: func(o dataTableOrder) templ.Component { return dataTableText(dataTableMoney(o.amount)) }},
			},
			Empty: &ui.DataTableEmpty{Title: "No order matches"},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableOrder struct {
	id       int
	number   string
	customer string
	status   string
	amount   int
}

func dataTableOrders() []dataTableOrder {
	return []dataTableOrder{
		{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
		{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
		{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
		{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500},
	}
}

templ dataTableOrderStatus(status string) {
	if status == "paid" {
		@ui.Badge(ui.BadgeProps{Variant: "success"}) {
			Paid
		}
	} else if status == "pending" {
		@ui.Badge(ui.BadgeProps{Variant: "warning"}) {
			Pending
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			Overdue
		}
	}
}

templ dataTableFrameToolbar(term string) {
	<p class="me-auto text-sm font-medium">Orders</p>
	<form
		id="orders-frame-search"
		{ moja.On("change", moja.Post("search"))... }
		{ moja.On("submit", moja.Post("search"))... }
	>
		@ui.Input(ui.InputProps{
			Control: ui.Control{Name: "term", Value: term},
			Size:    "sm",
			Class:   "w-44",
			Attrs: templ.Attributes{
				"aria-label":   "Search orders",
				"placeholder":  "Search orders…",
				"autocomplete": "off",
				"phx-debounce": "200",
			},
		})
	</form>
	@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm"}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
		New order
	}
}
```

### A detail under a row

A button on each row opens a line under it with the rest.

```elixir
defmodule MyAppWeb.DataTableDetail do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new(expanded: [1]))}

  def handle_event("expand", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.expand(&1, params))}

  defp lines(order) do
    delivery = 5_000

    [
      {"Goods", order.amount - delivery},
      {"Delivery", delivery}
    ]
  end

  defp orders do
    [
      %{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
      %{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
      %{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
      %{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500}
    ]
  end

  defp status(%{status: "paid"} = assigns),
    do: ~H|<.badge variant="success">Paid</.badge>|

  defp status(%{status: "pending"} = assigns),
    do: ~H|<.badge variant="warning">Pending</.badge>|

  defp status(assigns),
    do: ~H|<.badge variant="destructive-soft">Overdue</.badge>|

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="orders-detail"
        label="Orders"
        rows={orders()}
        query={@table}
        on_expand="expand"
        target={@myself}
      >
        <:col :let={o} label="Order number" class="font-medium">
          {o.number}
        </:col>
        <:col :let={o} label="Customer">{o.customer}</:col>
        <:col :let={o} label="Status"><.status status={o.status} /></:col>
        <:col :let={o} label="Amount" align="end">{money(o.amount)}</:col>
        <:detail :let={o}>
          <dl class="grid gap-2 text-sm">
            <div :for={{text, amount} <- lines(o)} class="flex justify-between gap-4">
              <dt class="text-muted-foreground">{text}</dt>
              <dd class="tabular-nums">{money(amount)}</dd>
            </div>
          </dl>
        </:detail>
      </.data_table>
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableDetail() Example {
	return &dataTableDetail{
		table: moja.NewTableQuery(moja.TableQueryOptions{Expanded: []string{"1"}}),
	}
}

type dataTableDetail struct {
	table moja.TableQuery
}

func (d *dataTableDetail) handle(e *Event) {
	if e.Name == "expand" {
		d.table = d.table.Expand(e.Form)
	}
}

templ (d *dataTableDetail) view() {
	{{ q := d.table }}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableOrder]{
			ID:       "orders-detail",
			Label:    "Orders",
			Rows:     dataTableOrders(),
			Query:    &q,
			RowKey:   func(o dataTableOrder) string { return strconv.Itoa(o.id) },
			OnExpand: moja.Post("expand"),
			Columns: []ui.DataTableCol[dataTableOrder]{
				{Label: "Order number", Class: "font-medium", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.number) }},
				{Label: "Customer", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.customer) }},
				{Label: "Status", Cell: func(o dataTableOrder) templ.Component { return dataTableOrderStatus(o.status) }},
				{Label: "Amount", Align: "end", Cell: func(o dataTableOrder) templ.Component { return dataTableText(dataTableMoney(o.amount)) }},
			},
			Detail: func(o dataTableOrder) templ.Component { return dataTableDetailPanel(o) },
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableOrder struct {
	id       int
	number   string
	customer string
	status   string
	amount   int
}

func dataTableOrders() []dataTableOrder {
	return []dataTableOrder{
		{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
		{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
		{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
		{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500},
	}
}

templ dataTableOrderStatus(status string) {
	if status == "paid" {
		@ui.Badge(ui.BadgeProps{Variant: "success"}) {
			Paid
		}
	} else if status == "pending" {
		@ui.Badge(ui.BadgeProps{Variant: "warning"}) {
			Pending
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			Overdue
		}
	}
}

templ dataTableDetailPanel(o dataTableOrder) {
	{{
		delivery := 5_000
		lines := []struct {
			text   string
			amount int
		}{
			{"Goods", o.amount - delivery},
			{"Delivery", delivery},
		}
	}}
	<dl class="grid gap-2 text-sm">
		for _, line := range lines {
			<div class="flex justify-between gap-4">
				<dt class="text-muted-foreground">{ line.text }</dt>
				<dd class="tabular-nums">{ dataTableMoney(line.amount) }</dd>
			</div>
		}
	</dl>
}
```

### Totals

A last row holds the sum of a column.

```elixir
defmodule MyAppWeb.DataTableTotals do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  defp sum, do: orders() |> Enum.map(& &1.amount) |> Enum.sum()

  defp orders do
    [
      %{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
      %{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
      %{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
      %{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500}
    ]
  end

  defp status(%{status: "paid"} = assigns),
    do: ~H|<.badge variant="success">Paid</.badge>|

  defp status(%{status: "pending"} = assigns),
    do: ~H|<.badge variant="warning">Pending</.badge>|

  defp status(assigns),
    do: ~H|<.badge variant="destructive-soft">Overdue</.badge>|

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table id="orders-totals" label="Orders" rows={orders()}>
        <:col
          :let={o}
          label="Order number"
          class="font-medium"
          foot="Total"
        >
          {o.number}
        </:col>
        <:col :let={o} label="Customer">{o.customer}</:col>
        <:col :let={o} label="Status"><.status status={o.status} /></:col>
        <:col :let={o} label="Amount" align="end" foot={money(sum())}>
          {money(o.amount)}
        </:col>
      </.data_table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

// --- totals ---
templ dataTableTotals() {
	{{
		orders := dataTableOrders()
		sum := 0
		for _, o := range orders {
			sum += o.amount
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableOrder]{
			ID:     "orders-totals",
			Label:  "Orders",
			Rows:   orders,
			RowKey: func(o dataTableOrder) string { return strconv.Itoa(o.id) },
			Columns: []ui.DataTableCol[dataTableOrder]{
				{Label: "Order number", Class: "font-medium", Foot: "Total", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.number) }},
				{Label: "Customer", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.customer) }},
				{Label: "Status", Cell: func(o dataTableOrder) templ.Component { return dataTableOrderStatus(o.status) }},
				{Label: "Amount", Align: "end", Foot: dataTableMoney(sum), Cell: func(o dataTableOrder) templ.Component { return dataTableText(dataTableMoney(o.amount)) }},
			},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableOrder struct {
	id       int
	number   string
	customer string
	status   string
	amount   int
}

func dataTableOrders() []dataTableOrder {
	return []dataTableOrder{
		{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
		{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
		{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
		{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500},
	}
}

templ dataTableOrderStatus(status string) {
	if status == "paid" {
		@ui.Badge(ui.BadgeProps{Variant: "success"}) {
			Paid
		}
	} else if status == "pending" {
		@ui.Badge(ui.BadgeProps{Variant: "warning"}) {
			Pending
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			Overdue
		}
	}
}
```

### Dense, striped and lined

Low rows with shade, lines between the cells, or no lines.

```elixir
defmodule MyAppWeb.DataTableLooks do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  defp orders do
    [
      %{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
      %{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
      %{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
      %{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500}
    ]
  end

  defp status(%{status: "paid"} = assigns),
    do: ~H|<.badge variant="success">Paid</.badge>|

  defp status(%{status: "pending"} = assigns),
    do: ~H|<.badge variant="warning">Pending</.badge>|

  defp status(assigns),
    do: ~H|<.badge variant="destructive-soft">Overdue</.badge>|

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-8 p-6">
      <.data_table
        id="orders-striped"
        size="sm"
        striped
        lines="none"
        label="Striped orders"
        rows={orders()}
      >
        <:col :let={o} label="Order number" class="font-medium">
          {o.number}
        </:col>
        <:col :let={o} label="Customer">{o.customer}</:col>
        <:col :let={o} label="Status"><.status status={o.status} /></:col>
        <:col :let={o} label="Amount" align="end">{money(o.amount)}</:col>
      </.data_table>
      <.data_table
        id="orders-cells"
        lines="cells"
        label="Orders with cell lines"
        rows={orders()}
      >
        <:col :let={o} label="Order number" class="font-medium">
          {o.number}
        </:col>
        <:col :let={o} label="Customer">{o.customer}</:col>
        <:col :let={o} label="Status"><.status status={o.status} /></:col>
        <:col :let={o} label="Amount" align="end">{money(o.amount)}</:col>
      </.data_table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

// --- looks ---
templ dataTableLooks() {
	{{
		cols := []ui.DataTableCol[dataTableOrder]{
			{Label: "Order number", Class: "font-medium", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.number) }},
			{Label: "Customer", Cell: func(o dataTableOrder) templ.Component { return dataTableText(o.customer) }},
			{Label: "Status", Cell: func(o dataTableOrder) templ.Component { return dataTableOrderStatus(o.status) }},
			{Label: "Amount", Align: "end", Cell: func(o dataTableOrder) templ.Component { return dataTableText(dataTableMoney(o.amount)) }},
		}
	}}
	<div id="example" class="grid w-full gap-8 p-6">
		@ui.DataTable(ui.DataTableProps[dataTableOrder]{
			ID:      "orders-striped",
			Size:    "sm",
			Striped: true,
			Lines:   "none",
			Label:   "Striped orders",
			Rows:    dataTableOrders(),
			RowKey:  func(o dataTableOrder) string { return strconv.Itoa(o.id) },
			Columns: cols,
		})
		@ui.DataTable(ui.DataTableProps[dataTableOrder]{
			ID:      "orders-cells",
			Lines:   "cells",
			Label:   "Orders with cell lines",
			Rows:    dataTableOrders(),
			RowKey:  func(o dataTableOrder) string { return strconv.Itoa(o.id) },
			Columns: cols,
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableOrder struct {
	id       int
	number   string
	customer string
	status   string
	amount   int
}

func dataTableOrders() []dataTableOrder {
	return []dataTableOrder{
		{id: 1, number: "ORD-104", customer: "Amina Juma", status: "paid", amount: 350_000},
		{id: 2, number: "ORD-103", customer: "Baraka Mushi", status: "pending", amount: 120_000},
		{id: 3, number: "ORD-102", customer: "Neema Kileo", status: "late", amount: 45_000},
		{id: 4, number: "ORD-101", customer: "Juma Salim", status: "paid", amount: 980_500},
	}
}

templ dataTableOrderStatus(status string) {
	if status == "paid" {
		@ui.Badge(ui.BadgeProps{Variant: "success"}) {
			Paid
		}
	} else if status == "pending" {
		@ui.Badge(ui.BadgeProps{Variant: "warning"}) {
			Pending
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			Overdue
		}
	}
}
```

### A heading and a column that stay

The rows scroll under the heading, and the months beside the name.

```elixir
defmodule MyAppWeb.DataTableScroll do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket), do: {:ok, assign(socket, table: TableQuery.new(sort_keys: ~w(name)))}

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  defp months do
    [
      "January",
      "February",
      "March",
      "April",
      "May",
      "June"
    ]
  end

  defp branches do
    names = ~w(Arusha Dodoma Iringa Kigoma Mbeya Morogoro Moshi Mtwara Mwanza Songea Tabora Tanga)

    for {name, n} <- Enum.with_index(names, 1) do
      %{id: n, name: name, income: for(m <- 1..6, do: 100_000 * n + 35_000 * m)}
    end
  end

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full max-w-xl p-6">
      <.data_table
        id="branches"
        scroll_class="max-h-72"
        label="Income by branch"
        rows={branches()}
        query={@table}
        on_sort="sort"
        target={@myself}
      >
        <:col
          :let={b}
          label="Branch"
          sort_key="name"
          class="font-medium"
          pinned
        >
          {b.name}
        </:col>
        <:col
          :let={b}
          :for={{month, index} <- Enum.with_index(months())}
          label={month}
          align="end"
        >
          {money(Enum.at(b.income, index))}
        </:col>
      </.data_table>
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
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableScroll() Example {
	return &dataTableScroll{
		table: moja.NewTableQuery(moja.TableQueryOptions{SortKeys: []string{"name"}}),
	}
}

type dataTableScroll struct {
	table moja.TableQuery
}

func (s *dataTableScroll) handle(e *Event) {
	if e.Name == "sort" {
		s.table = s.table.Sort(e.Form)
	}
}

templ (s *dataTableScroll) view() {
	{{
		months := []string{
			"January", "February", "March",
			"April", "May", "June",
		}
		cols := make([]ui.DataTableCol[dataTableBranch], 0, 7)
		cols = append(cols, ui.DataTableCol[dataTableBranch]{
			Label:   "Branch",
			SortKey: "name",
			Field:   func(b dataTableBranch) any { return b.name },
			Class:   "font-medium",
			Pinned:  true,
			Cell:    func(b dataTableBranch) templ.Component { return dataTableText(b.name) },
		})
		for idx, month := range months {
			mIdx := idx
			cols = append(cols, ui.DataTableCol[dataTableBranch]{
				Label: month,
				Align: "end",
				Cell:  func(b dataTableBranch) templ.Component { return dataTableText(dataTableMoney(b.income[mIdx])) },
			})
		}
		q := s.table
	}}
	<div id="example" class="w-full max-w-xl p-6">
		@ui.DataTable(ui.DataTableProps[dataTableBranch]{
			ID:          "branches",
			ScrollClass: "max-h-72",
			Label:       "Income by branch",
			Rows:        dataTableBranches(),
			Query:       &q,
			RowKey:      func(b dataTableBranch) string { return strconv.Itoa(b.id) },
			OnSort:      moja.Post("sort"),
			Columns:     cols,
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableBranch struct {
	id     int
	name   string
	income [6]int
}

func dataTableBranches() []dataTableBranch {
	names := []string{"Arusha", "Dodoma", "Iringa", "Kigoma", "Mbeya", "Morogoro", "Moshi", "Mtwara", "Mwanza", "Songea", "Tabora", "Tanga"}
	out := make([]dataTableBranch, len(names))
	for i, name := range names {
		n := i + 1
		var inc [6]int
		for m := 0; m < 6; m++ {
			inc[m] = 100_000*n + 35_000*(m+1)
		}
		out[i] = dataTableBranch{id: n, name: name, income: inc}
	}
	return out
}
```

### Cell formatting

Money, badges and alignment are whatever each column renders.

```elixir
defmodule MyAppWeb.DataTableFormatting do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.Badge

  defp members do
    [
      %{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
      %{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
      %{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
      %{id: 4, name: "Juma Salim", role: "owner", paid: 980_500}
    ]
  end

  defp role("owner"), do: "Owner"
  defp role("admin"), do: "Admin"
  defp role("agent"), do: "Agent"

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-4 p-6">
      <.data_table id="data-table-formatting" label="Team" rows={members()}>
        <:col :let={m} label="Name" class="font-medium">{m.name}</:col>
        <:col :let={m} label="Role">
          <.badge variant="secondary">{role(m.role)}</.badge>
        </:col>
        <:col :let={m} label="Paid" align="end">
          <span class={["tabular-nums", m.paid == 0 && "text-muted-foreground"]}>{money(m.paid)}</span>
        </:col>
      </.data_table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ dataTableFormatting() {
	<div id="example" class="grid w-full gap-4 p-6">
		@ui.DataTable(ui.DataTableProps[dataTableMember]{
			ID:     "data-table-formatting",
			Label:  "Team",
			Rows:   dataTableMembers(),
			RowKey: func(m dataTableMember) string { return strconv.Itoa(m.id) },
			Columns: []ui.DataTableCol[dataTableMember]{
				{Label: "Name", Class: "font-medium", Cell: func(m dataTableMember) templ.Component { return dataTableText(m.name) }},
				{Label: "Role", Cell: func(m dataTableMember) templ.Component { return dataTableFormattingRole(m.role) }},
				{Label: "Paid", Align: "end", Cell: func(m dataTableMember) templ.Component { return dataTableFormattingPaid(m.paid) }},
			},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableMember struct {
	id   int
	name string
	role string
	paid int
}

func dataTableMembers() []dataTableMember {
	return []dataTableMember{
		{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
		{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
		{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
		{id: 4, name: "Juma Salim", role: "owner", paid: 980_500},
	}
}

func dataTableRoleLabel(ctx context.Context, role string) string {
	switch role {
	case "owner":
		return "Owner"
	case "admin":
		return "Admin"
	default:
		return "Agent"
	}
}

// --- formatting ---
templ dataTableFormattingRole(role string) {
	@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
		{ dataTableRoleLabel(ctx, role) }
	}
}

templ dataTableFormattingPaid(paid int) {
	<span class={ "tabular-nums", templ.KV("text-muted-foreground", paid == 0) }>
		{ dataTableMoney(paid) }
	</span>
}
```

### Row actions

A menu at the end of each row.

```elixir
defmodule MyAppWeb.DataTableRowActions do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  defp members do
    [
      %{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
      %{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
      %{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
      %{id: 4, name: "Juma Salim", role: "owner", paid: 980_500}
    ]
  end

  defp role("owner"), do: "Owner"
  defp role("admin"), do: "Admin"
  defp role("agent"), do: "Agent"

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-4 p-6">
      <.data_table id="data-table-row-actions" label="Team" rows={members()}>
        <:col :let={m} label="Name" class="font-medium">{m.name}</:col>
        <:col :let={m} label="Role">{role(m.role)}</:col>
        <:col :let={m} label="Paid" align="end">{money(m.paid)}</:col>
        <:action :let={m}>
          <.dropdown_menu id={"data-table-actions-#{m.id}"}>
            <.dropdown_menu_trigger>
              <.button
                variant="ghost"
                size="icon-sm"
                label={gettext("Actions for %{name}", name: m.name)}
              ><.icon name="ellipsis" /></.button>
            </.dropdown_menu_trigger>
            <.dropdown_menu_content align="end">
              <.dropdown_menu_item>View</.dropdown_menu_item>
              <.dropdown_menu_item variant="destructive">
                Remove
              </.dropdown_menu_item>
            </.dropdown_menu_content>
          </.dropdown_menu>
        </:action>
      </.data_table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"
	"fmt"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ dataTableRowActions() {
	<div id="example" class="grid w-full gap-4 p-6">
		@ui.DataTable(ui.DataTableProps[dataTableMember]{
			ID:     "data-table-row-actions",
			Label:  "Team",
			Rows:   dataTableMembers(),
			RowKey: func(m dataTableMember) string { return strconv.Itoa(m.id) },
			Columns: []ui.DataTableCol[dataTableMember]{
				{Label: "Name", Class: "font-medium", Cell: func(m dataTableMember) templ.Component { return dataTableText(m.name) }},
				{Label: "Role", Cell: func(m dataTableMember) templ.Component { return dataTableText(dataTableRoleLabel(ctx, m.role)) }},
				{Label: "Paid", Align: "end", Cell: func(m dataTableMember) templ.Component { return dataTableText(dataTableMoney(m.paid)) }},
			},
			Action: func(m dataTableMember) templ.Component { return dataTableRowActionMenu(m) },
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableMember struct {
	id   int
	name string
	role string
	paid int
}

func dataTableMembers() []dataTableMember {
	return []dataTableMember{
		{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
		{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
		{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
		{id: 4, name: "Juma Salim", role: "owner", paid: 980_500},
	}
}

func dataTableRoleLabel(ctx context.Context, role string) string {
	switch role {
	case "owner":
		return "Owner"
	case "admin":
		return "Admin"
	default:
		return "Agent"
	}
}

// --- row_actions ---
templ dataTableRowActionMenu(m dataTableMember) {
	@ui.DropdownMenu(ui.DropdownMenuProps{ID: fmt.Sprintf("data-table-actions-%d", m.id)}) {
		@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
			@ui.Button(ui.ButtonProps{
				Variant: "ghost",
				Size:    "icon-sm",
				Label:   fmt.Sprintf("Actions for %v", m.name),
			}) {
				@ui.Icon(ui.IconProps{Name: "ellipsis"})
			}
		}
		@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
			@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
				View
			}
			@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Variant: "destructive"}) {
				Remove
			}
		}
	}
}
```

### Filtering

The server filters the rows while the person types.

```elixir
defmodule MyAppWeb.DataTableFiltering do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.Input

  def mount(socket), do: {:ok, assign(socket, tick: 0, term: "")}

  def handle_event("filter", %{"term" => term}, socket),
    do: {:noreply, assign(socket, :term, term)}

  defp matching(term),
    do: Enum.filter(members(), &String.contains?(String.downcase(&1.name), String.downcase(term)))

  defp members do
    [
      %{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
      %{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
      %{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
      %{id: 4, name: "Juma Salim", role: "owner", paid: 980_500}
    ]
  end

  defp role("owner"), do: "Owner"
  defp role("admin"), do: "Admin"
  defp role("agent"), do: "Agent"

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-4 p-6">
      <form id="data-table-filter-form" phx-change="filter" phx-submit="filter" phx-target={@myself}>
        <.input
          name="term"
          value={@term}
          aria-label="Filter by name"
          placeholder="Filter by name…"
          phx-debounce="200"
          class="max-w-xs"
        />
      </form>
      <.data_table
        id="data-table-filtering"
        label="Team"
        rows={matching(@term)}
      >
        <:col :let={m} label="Name" class="font-medium">{m.name}</:col>
        <:col :let={m} label="Role">{role(m.role)}</:col>
        <:col :let={m} label="Paid" align="end">{money(m.paid)}</:col>
        <:empty title="Nobody matches" />
      </.data_table>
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
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableFiltering() Example { return &dataTableFiltering{} }

type dataTableFiltering struct {
	term string
}

func (f *dataTableFiltering) handle(e *Event) {
	if e.Name == "filter" {
		f.term = e.get("term")
	}
}

templ (f *dataTableFiltering) view() {
	{{
		term := strings.ToLower(f.term)
		var rows []dataTableMember
		for _, m := range dataTableMembers() {
			if strings.Contains(strings.ToLower(m.name), term) {
				rows = append(rows, m)
			}
		}
	}}
	<div id="example" class="grid w-full gap-4 p-6">
		<form
			id="data-table-filter-form"
			{ moja.On("change", moja.Post("filter"))... }
			{ moja.On("submit", moja.Post("filter"))... }
		>
			@ui.Input(ui.InputProps{
				Control: ui.Control{Name: "term", Value: f.term},
				Class:   "max-w-xs",
				Attrs: templ.Attributes{
					"aria-label":   "Filter by name",
					"placeholder":  "Filter by name…",
					"phx-debounce": "200",
				},
			})
		</form>
		@ui.DataTable(ui.DataTableProps[dataTableMember]{
			ID:     "data-table-filtering",
			Label:  "Team",
			Rows:   rows,
			RowKey: func(m dataTableMember) string { return strconv.Itoa(m.id) },
			Columns: []ui.DataTableCol[dataTableMember]{
				{Label: "Name", Class: "font-medium", Cell: func(m dataTableMember) templ.Component { return dataTableText(m.name) }},
				{Label: "Role", Cell: func(m dataTableMember) templ.Component { return dataTableText(dataTableRoleLabel(ctx, m.role)) }},
				{Label: "Paid", Align: "end", Cell: func(m dataTableMember) templ.Component { return dataTableText(dataTableMoney(m.paid)) }},
			},
			Empty: &ui.DataTableEmpty{Title: "Nobody matches"},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableMember struct {
	id   int
	name string
	role string
	paid int
}

func dataTableMembers() []dataTableMember {
	return []dataTableMember{
		{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
		{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
		{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
		{id: 4, name: "Juma Salim", role: "owner", paid: 980_500},
	}
}

func dataTableRoleLabel(ctx context.Context, role string) string {
	switch role {
	case "owner":
		return "Owner"
	case "admin":
		return "Admin"
	default:
		return "Agent"
	}
}
```

### Column visibility

A menu chooses which columns show.

```elixir
defmodule MyAppWeb.DataTableVisibility do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.DropdownMenuExtras
  import MyAppWeb.Components.UI.Icon

  def mount(socket), do: {:ok, assign(socket, tick: 0, columns: ["role", "paid"])}

  def handle_event("column", %{"value" => value, "checked" => checked}, socket) do
    columns = List.delete(socket.assigns.columns, value)
    columns = if checked in [true, "true"], do: [value | columns], else: columns
    {:noreply, assign(socket, :columns, columns)}
  end

  defp members do
    [
      %{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
      %{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
      %{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
      %{id: 4, name: "Juma Salim", role: "owner", paid: 980_500}
    ]
  end

  defp role("owner"), do: "Owner"
  defp role("admin"), do: "Admin"
  defp role("agent"), do: "Agent"

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="grid w-full gap-4 p-6">
      <.dropdown_menu id="data-table-columns">
        <.dropdown_menu_trigger>
          <.button variant="outline" size="sm" class="justify-self-end">Columns<.icon name="chevron-down" /></.button>
        </.dropdown_menu_trigger>
        <.dropdown_menu_content align="end">
          <.dropdown_menu_checkbox_item
            value="role"
            checked={"role" in @columns}
            on_change="column"
            target={@myself}
          >
            Role
          </.dropdown_menu_checkbox_item>
          <.dropdown_menu_checkbox_item
            value="paid"
            checked={"paid" in @columns}
            on_change="column"
            target={@myself}
          >
            Paid
          </.dropdown_menu_checkbox_item>
        </.dropdown_menu_content>
      </.dropdown_menu>
      <.data_table id="data-table-visibility" label="Team" rows={members()}>
        <:col :let={m} label="Name" class="font-medium">{m.name}</:col>
        <:col :let={m} :if={"role" in @columns} label="Role">
          {role(m.role)}
        </:col>
        <:col :let={m} :if={"paid" in @columns} label="Paid" align="end">
          {money(m.paid)}
        </:col>
      </.data_table>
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
	"slices"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableVisibility() Example {
	return &dataTableVisibility{columns: []string{"role", "paid"}}
}

type dataTableVisibility struct {
	columns []string
}

func (v *dataTableVisibility) handle(e *Event) {
	if e.Name == "column" {
		col := e.get("value")
		checked := e.get("checked") == "true"
		v.columns = slices.DeleteFunc(v.columns, func(s string) bool { return s == col })
		if checked {
			v.columns = append([]string{col}, v.columns...)
		}
	}
}

templ (v *dataTableVisibility) view() {
	{{
		cols := []ui.DataTableCol[dataTableMember]{
			{Label: "Name", Class: "font-medium", Cell: func(m dataTableMember) templ.Component { return dataTableText(m.name) }},
		}
		if slices.Contains(v.columns, "role") {
			cols = append(cols, ui.DataTableCol[dataTableMember]{
				Label: "Role",
				Cell:  func(m dataTableMember) templ.Component { return dataTableText(dataTableRoleLabel(ctx, m.role)) },
			})
		}
		if slices.Contains(v.columns, "paid") {
			cols = append(cols, ui.DataTableCol[dataTableMember]{
				Label: "Paid",
				Align: "end",
				Cell:  func(m dataTableMember) templ.Component { return dataTableText(dataTableMoney(m.paid)) },
			})
		}
	}}
	<div id="example" class="grid w-full gap-4 p-6">
		@ui.DropdownMenu(ui.DropdownMenuProps{ID: "data-table-columns"}) {
			@ui.DropdownMenuTrigger(ui.DropdownMenuTriggerProps{}) {
				@ui.Button(ui.ButtonProps{Variant: "outline", Size: "sm", Class: "justify-self-end"}) {
					Columns
					@ui.Icon(ui.IconProps{Name: "chevron-down"})
				}
			}
			@ui.DropdownMenuContent(ui.DropdownMenuContentProps{Align: "end"}) {
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "role",
					Checked:  slices.Contains(v.columns, "role"),
					OnChange: moja.Post("column"),
				}) {
					Role
				}
				@ui.DropdownMenuCheckboxItem(ui.DropdownMenuCheckboxItemProps{
					Value:    "paid",
					Checked:  slices.Contains(v.columns, "paid"),
					OnChange: moja.Post("column"),
				}) {
					Paid
				}
			}
		}
		@ui.DataTable(ui.DataTableProps[dataTableMember]{
			ID:      "data-table-visibility",
			Label:   "Team",
			Rows:    dataTableMembers(),
			RowKey:  func(m dataTableMember) string { return strconv.Itoa(m.id) },
			Columns: cols,
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableMember struct {
	id   int
	name string
	role string
	paid int
}

func dataTableMembers() []dataTableMember {
	return []dataTableMember{
		{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
		{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
		{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
		{id: 4, name: "Juma Salim", role: "owner", paid: 980_500},
	}
}

func dataTableRoleLabel(ctx context.Context, role string) string {
	switch role {
	case "owner":
		return "Owner"
	case "admin":
		return "Admin"
	default:
		return "Agent"
	}
}
```

### Open a row

Each row opens its record.

```elixir
defmodule MyAppWeb.DataTableOpen do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable

  @contacts [
    %{id: 1, name: "Amina", phone: "0712 000 001", calls: 12},
    %{id: 2, name: "Baraka", phone: "0712 000 002", calls: 7},
    %{id: 3, name: "Chausiku", phone: "0712 000 003", calls: 3}
  ]

  # A plain table: no `query`, so no sorting, selection or pager. `row_link` puts
  # a link in the name, which `Tab` reaches and `Enter` follows; a click on the
  # other cells goes to the same place. In your app it is one route, such as
  # `row_link={&"/contacts/#{&1.id}"}`; here it is this page, with the row in
  # its query.
  def update(assigns, socket) do
    socket = socket |> assign(assigns) |> assign_new(:this_page, fn -> "" end)
    params = socket.assigns[:query] || %{}
    opened = Enum.find(@contacts, &(to_string(&1.id) == params["open"]))
    {:ok, assign(socket, params: params, opened: opened, contacts: @contacts)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <.data_table
        id="people"
        label="Contacts"
        rows={@contacts}
        row_link={&path(@this_page, @params, &1)}
      >
        <:col :let={c} label="Name" class="font-medium">{c.name}</:col>
        <:col :let={c} label="Phone number">{c.phone}</:col>
        <:col :let={c} label="Calls" align="end">{c.calls}</:col>
      </.data_table>
      <p :if={@opened} id="opened-person" role="status" class="text-sm text-muted-foreground">
        {gettext("Opened %{name}", name: @opened.name)}
      </p>
    </div>
    """
  end

  defp path(page, params, contact),
    do: page <> "?" <> URI.encode_query(Map.put(params, "open", contact.id))
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"net/url"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableOpen() Example {
	return &dataTableOpen{contacts: dataTableOpenContacts()}
}

func dataTableOpenContacts() []dataTableContact {
	return []dataTableContact{
		{id: 1, name: "Amina", phone: "0712 000 001", calls: 12},
		{id: 2, name: "Baraka", phone: "0712 000 002", calls: 7},
		{id: 3, name: "Chausiku", phone: "0712 000 003", calls: 3},
	}
}

type dataTableOpen struct {
	contacts []dataTableContact
	query    url.Values
	opened   *dataTableContact
}

func (o *dataTableOpen) params(query url.Values) {
	o.query = query
	o.opened = nil
	if id := query.Get("open"); id != "" {
		for i := range o.contacts {
			if strconv.Itoa(o.contacts[i].id) == id {
				o.opened = &o.contacts[i]
				break
			}
		}
	}
}

templ (o *dataTableOpen) view() {
	{{
		rowLink := func(c dataTableContact) string {
			q := url.Values{}
			for k, vals := range o.query {
				q[k] = slices.Clone(vals)
			}
			q.Set("open", strconv.Itoa(c.id))
			return "?" + q.Encode()
		}
	}}
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		@ui.DataTable(ui.DataTableProps[dataTableContact]{
			ID:      "people",
			Label:   "Contacts",
			Rows:    o.contacts,
			RowKey:  func(c dataTableContact) string { return strconv.Itoa(c.id) },
			RowLink: rowLink,
			Columns: []ui.DataTableCol[dataTableContact]{
				{Label: "Name", Class: "font-medium", Cell: func(c dataTableContact) templ.Component { return dataTableText(c.name) }},
				{Label: "Phone number", Cell: func(c dataTableContact) templ.Component { return dataTableText(c.phone) }},
				{Label: "Calls", Align: "end", Cell: func(c dataTableContact) templ.Component { return dataTableText(strconv.Itoa(c.calls)) }},
			},
		})
		if o.opened != nil {
			<p id="opened-person" role="status" class="text-sm text-muted-foreground">
				{ fmt.Sprintf("Opened %v", o.opened.name) }
			</p>
		}
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableContact struct {
	id    int
	name  string
	phone string
	calls int
}
```

### Sort and page in the URL

The sort and page are kept in the URL.

```elixir
defmodule MyAppWeb.DataTablePatch do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  @contacts ~w(Amina Baraka Chausiku Daudi Eshe Faraji Goma Hadija Imara)

  # The headers and the pager are links that patch. The LiveView hands the query
  # string down, and `put_params/2` reads the sort and the page from it. The rows
  # are one page, as a database would give them, so the table gets `total`.
  def update(assigns, socket) do
    socket = assign(socket, assigns)
    params = socket.assigns[:query] || %{}
    table = TableQuery.new(page_size: 4, sort_by: "name", sort_keys: ~w(name))
    table = TableQuery.put_params(table, params)

    all = for {name, n} <- Enum.with_index(@contacts, 1), do: %{id: n, name: name, calls: n * 3}
    {rows, info} = TableQuery.page(table, all)
    {:ok, assign(socket, params: params, table: table, rows: rows, total: info.total)}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="contacts"
        label="Contacts"
        rows={@rows}
        total={@total}
        query={@table}
        patch={&url(@params, &1)}
      >
        <:col :let={c} label="Name" sort_key="name" class="font-medium">
          {c.name}
        </:col>
        <:col :let={c} label="Calls" align="end">{c.calls}</:col>
        <:action :let={c}>
          <.button
            variant="ghost"
            size="sm"
            aria-label={gettext("Edit %{name}", name: c.name)}
          >
            Edit
          </.button>
        </:action>
      </.data_table>
    </div>
    """
  end

  # Keeps what else is in the query string, such as the language.
  defp url(params, query) do
    "?" <>
      (params
       |> Map.drop(~w(sort dir page))
       |> Map.merge(TableQuery.to_params(query))
       |> URI.encode_query())
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"fmt"
	"net/url"
	"slices"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTablePatch() Example {
	return &dataTablePatch{
		table: moja.NewTableQuery(moja.TableQueryOptions{PageSize: 4, SortBy: "name", SortKeys: []string{"name"}}),
	}
}

type dataTablePatch struct {
	query url.Values
	table moja.TableQuery
}

func (p *dataTablePatch) params(query url.Values) {
	p.query = query
	base := moja.NewTableQuery(moja.TableQueryOptions{PageSize: 4, SortBy: "name", SortKeys: []string{"name"}})
	p.table = base.PutParams(query)
}

templ (p *dataTablePatch) view() {
	{{
		names := []string{"Amina", "Baraka", "Chausiku", "Daudi", "Eshe", "Faraji", "Goma", "Hadija", "Imara"}
		all := make([]dataTablePatchContact, len(names))
		for i, name := range names {
			all[i] = dataTablePatchContact{id: i + 1, name: name, calls: (i + 1) * 3}
		}
		rows, info := moja.TablePage(p.table, all, func(c dataTablePatchContact) any { return c.name })
		q := p.table
		patchURL := func(next moja.TableQuery) string {
			out := url.Values{}
			for k, vals := range p.query {
				if k != "sort" && k != "dir" && k != "page" {
					out[k] = slices.Clone(vals)
				}
			}
			for k, vals := range next.ToParams() {
				out[k] = vals
			}
			return "?" + out.Encode()
		}
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTablePatchContact]{
			ID:     "contacts",
			Label:  "Contacts",
			Rows:   rows,
			Total:  new(info.Total),
			Query:  &q,
			RowKey: func(c dataTablePatchContact) string { return strconv.Itoa(c.id) },
			Patch:  patchURL,
			Columns: []ui.DataTableCol[dataTablePatchContact]{
				{Label: "Name", SortKey: "name", Class: "font-medium", Cell: func(c dataTablePatchContact) templ.Component { return dataTableText(c.name) }},
				{Label: "Calls", Align: "end", Cell: func(c dataTablePatchContact) templ.Component { return dataTableText(strconv.Itoa(c.calls)) }},
			},
			Action: func(c dataTablePatchContact) templ.Component { return dataTablePatchAction(c.name) },
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTablePatchContact struct {
	id    int
	name  string
	calls int
}

templ dataTablePatchAction(name string) {
	@ui.Button(ui.ButtonProps{
		Variant: "ghost",
		Size:    "sm",
		Attrs:   templ.Attributes{"aria-label": fmt.Sprintf("Edit %v", name)},
	}) {
		Edit
	}
}
```

### Loading, failed, empty and rows

Loading, failed, empty and filled.

```elixir
defmodule MyAppWeb.DataTableStates do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket),
    do: {:ok, assign(socket, tick: 0, state: "empty", table: TableQuery.new(page_size: 5))}

  def handle_event("show", %{"state" => state}, socket),
    do: {:noreply, assign(socket, :state, state)}

  def handle_event("retry", _params, socket), do: {:noreply, assign(socket, :state, "rows")}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <div class="flex flex-wrap gap-2">
        <.button
          :for={{state, name} <- states()}
          id={"show-" <> state}
          size="sm"
          variant={if state == @state, do: "default", else: "outline"}
          aria-pressed={to_string(state == @state)}
          phx-click="show"
          phx-value-state={state}
          phx-target={@myself}
        >
          {name}
        </.button>
      </div>
      <.data_table
        id="state-calls"
        label="Calls"
        rows={if @state == "rows", do: [%{id: 1, from: "Amina", length: "2:14"}], else: []}
        query={@table}
        loading={@state == "loading"}
        error={@state == "error"}
        on_retry="retry"
        target={@myself}
      >
        <:col :let={c} label="Caller">{c.from}</:col>
        <:col :let={c} label="Length" align="end">{c.length}</:col>
        <:empty
          icon="phone"
          title="No calls yet"
          description="Calls to your number will show up here."
        >
          <.button variant="outline">Make a test call</.button>
        </:empty>
      </.data_table>
    </div>
    """
  end

  defp states do
    [
      {"rows", "Rows"},
      {"empty", "Empty"},
      {"error", "Failed"},
      {"loading", "Loading"}
    ]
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

func openDataTableStates() Example {
	return &dataTableStates{
		state: "empty",
		table: moja.NewTableQuery(moja.TableQueryOptions{PageSize: 5}),
	}
}

type dataTableStates struct {
	state string
	table moja.TableQuery
}

func (s *dataTableStates) handle(e *Event) {
	switch e.Name {
	case "show":
		if st := e.get("state"); st != "" {
			s.state = st
		}
	case "retry":
		s.state = "rows"
	}
}

templ (s *dataTableStates) view() {
	{{
		buttons := []struct{ key, name string }{
			{"rows", "Rows"},
			{"empty", "Empty"},
			{"error", "Failed"},
			{"loading", "Loading"},
		}
		var rows []dataTableStateCall
		if s.state == "rows" {
			rows = []dataTableStateCall{{id: 1, from: "Amina", length: "2:14"}}
		}
		q := s.table
	}}
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		<div class="flex flex-wrap gap-2">
			for _, btn := range buttons {
				@ui.Button(ui.ButtonProps{
					ID:      "show-" + btn.key,
					Size:    "sm",
					Variant: dataTableBtnVariant(btn.key == s.state),
					Attrs: moja.Attrs(
						templ.Attributes{
							"aria-pressed":    strconv.FormatBool(btn.key == s.state),
							"phx-value-state": btn.key,
						},
						moja.OnClick(moja.Post("show")),
					),
				}) {
					{ btn.name }
				}
			}
		</div>
		@ui.DataTable(ui.DataTableProps[dataTableStateCall]{
			ID:       "state-calls",
			Label:    "Calls",
			Rows:     rows,
			Query:    &q,
			RowKey:   func(c dataTableStateCall) string { return strconv.Itoa(c.id) },
			Loading:  s.state == "loading",
			HasError: s.state == "error",
			OnRetry:  moja.Post("retry"),
			Columns: []ui.DataTableCol[dataTableStateCall]{
				{Label: "Caller", Cell: func(c dataTableStateCall) templ.Component { return dataTableText(c.from) }},
				{Label: "Length", Align: "end", Cell: func(c dataTableStateCall) templ.Component { return dataTableText(c.length) }},
			},
			Empty: &ui.DataTableEmpty{
				Icon:        "phone",
				Title:       "No calls yet",
				Description: "Calls to your number will show up here.",
				Action:      dataTableStatesEmptyAction(),
			},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableStateCall struct {
	id     int
	from   string
	length string
}

templ dataTableStatesEmptyAction() {
	@ui.Button(ui.ButtonProps{Variant: "outline"}) {
		Make a test call
	}
}

func dataTableBtnVariant(active bool) string {
	if active {
		return "default"
	}
	return "outline"
}
```

### Rows from a stream

Rows from a LiveView stream.

```elixir
defmodule MyAppWeb.DataTableStream do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable

  # Calls come in one at a time, so they are a stream. The table does not sort,
  # select or page them: it has no `query`. `row_click` gives the name a button,
  # and `row_attrs` marks the row that is open. A stream row is drawn when it is
  # inserted, so opening a call inserts that row again, and the one that was open.
  def mount(socket) do
    calls = [
      %{id: 1, from: "Amina", missed: false},
      %{id: 2, from: "Baraka", missed: true}
    ]

    {:ok, socket |> assign(tick: 0, next: 3, open: nil, calls: calls) |> stream(:calls, calls)}
  end

  def handle_event("add", _params, socket) do
    id = socket.assigns.next
    call = %{id: id, from: Enum.at(~w(Chausiku Daudi Eshe), rem(id, 3)), missed: rem(id, 2) == 0}
    socket = assign(socket, next: id + 1, calls: [call | socket.assigns.calls])
    {:noreply, stream_insert(socket, :calls, call, at: 0)}
  end

  def handle_event("clear", _params, socket),
    do: {:noreply, socket |> assign(open: nil, calls: []) |> stream(:calls, [], reset: true)}

  def handle_event("open", %{"id" => id}, socket) do
    %{calls: calls, open: was} = socket.assigns

    socket =
      for call <- calls, call.id in [id, was], reduce: assign(socket, :open, id) do
        socket -> stream_insert(socket, :calls, call)
      end

    {:noreply, socket}
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <div class="flex flex-wrap gap-2">
        <.button id="add-call" size="sm" phx-click="add" phx-target={@myself}>
          Add a call
        </.button>
        <.button id="clear-calls" size="sm" variant="outline" phx-click="clear" phx-target={@myself}>
          Clear
        </.button>
      </div>
      <.data_table
        id="live-calls"
        label="Calls"
        rows={@streams.calls}
        row_click={&JS.push("open", value: %{id: &1.id}, target: @myself)}
        row_attrs={&%{class: &1.id == @open && "bg-muted"}}
      >
        <:col :let={c} label="Caller" class="font-medium">{c.from}</:col>
        <:col :let={c} label="Status">
          <.badge variant={if c.missed, do: "outline", else: "secondary"}>
            {if c.missed,
              do: "Missed call",
              else: "Answered call"}
          </.badge>
        </:col>
        <:empty
          icon="phone"
          title="No calls yet"
          description="Calls to your number will show up here."
        />
      </.data_table>
      <p :if={@open} id="opened" role="status" class="text-sm text-muted-foreground">
        {gettext("Opened the call from %{name}", name: open_name(@calls, @open))}
      </p>
    </div>
    """
  end

  defp open_name(calls, id), do: Enum.find(calls, &(&1.id == id)).from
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

func openDataTableStream() Example {
	calls := []dataTableStreamCall{
		{id: 1, from: "Amina", missed: false},
		{id: 2, from: "Baraka", missed: true},
	}
	return &dataTableStream{
		next:  3,
		calls: calls,
		delta: []ui.DataTableStreamRow[dataTableStreamCall]{
			{ID: "calls-1", Row: calls[0]},
			{ID: "calls-2", Row: calls[1]},
		},
	}
}

type dataTableStreamCall struct {
	id     int
	from   string
	missed bool
}

type dataTableStream struct {
	next  int
	open  int
	calls []dataTableStreamCall
	delta []ui.DataTableStreamRow[dataTableStreamCall]
	reset bool
}

func (s *dataTableStream) handle(e *Event) {
	s.reset = false
	switch e.Name {
	case "add":
		id := s.next
		s.next++
		names := []string{"Chausiku", "Daudi", "Eshe"}
		call := dataTableStreamCall{id: id, from: names[id%3], missed: id%2 == 0}
		s.calls = append([]dataTableStreamCall{call}, s.calls...)
		s.delta = []ui.DataTableStreamRow[dataTableStreamCall]{
			{ID: fmt.Sprintf("calls-%d", id), Row: call, Attrs: moja.StreamAt(0)},
		}
	case "clear":
		s.open = 0
		s.calls = nil
		s.delta = nil
		s.reset = true
	case "open":
		id := e.int("id")
		was := s.open
		s.open = id
		s.delta = nil
		for _, c := range s.calls {
			if c.id == id || c.id == was {
				s.delta = append(s.delta, ui.DataTableStreamRow[dataTableStreamCall]{
					ID:  fmt.Sprintf("calls-%d", c.id),
					Row: c,
				})
			}
		}
	}
}

func (s *dataTableStream) openName() string {
	for _, c := range s.calls {
		if c.id == s.open {
			return c.from
		}
	}
	return ""
}

templ (s *dataTableStream) view() {
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		<div class="flex flex-wrap gap-2">
			@ui.Button(ui.ButtonProps{ID: "add-call", Size: "sm", Attrs: moja.OnClick(moja.Post("add"))}) {
				Add a call
			}
			@ui.Button(ui.ButtonProps{ID: "clear-calls", Size: "sm", Variant: "outline", Attrs: moja.OnClick(moja.Post("clear"))}) {
				Clear
			}
		</div>
		@ui.DataTable(ui.DataTableProps[dataTableStreamCall]{
			ID:            "live-calls",
			Label:         "Calls",
			Stream:        true,
			StreamOptions: moja.StreamOptions{Reset: s.reset},
			StreamRows:    s.delta,
			RowClick: func(c dataTableStreamCall) moja.JS {
				return moja.Post("open").Value("id", c.id)
			},
			RowAttrs: func(c dataTableStreamCall) templ.Attributes {
				if c.id == s.open {
					return templ.Attributes{"class": "bg-muted"}
				}
				return nil
			},
			Columns: []ui.DataTableCol[dataTableStreamCall]{
				{Label: "Caller", Class: "font-medium", Cell: func(c dataTableStreamCall) templ.Component { return dataTableText(c.from) }},
				{Label: "Status", Cell: func(c dataTableStreamCall) templ.Component { return dataTableCallStatusBadge(c.missed) }},
			},
			Empty: &ui.DataTableEmpty{
				Icon:        "phone",
				Title:       "No calls yet",
				Description: "Calls to your number will show up here.",
			},
		})
		if s.open > 0 {
			<p id="opened" role="status" class="text-sm text-muted-foreground">
				{ fmt.Sprintf("Opened the call from %v", s.openName()) }
			</p>
		}
	</div>
}

templ dataTableText(s string) {
	{ s }
}

templ dataTableCallStatusBadge(missed bool) {
	if missed {
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			Missed call
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Answered call
		}
	}
}
```

### Calls: filters, pages and a bulk action

A full screen of calls with filters, pages and bulk actions.

```elixir
defmodule MyAppWeb.DataTableWorkspace do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable
  import MyAppWeb.Components.UI.DateRangeFilter
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.Label
  import MyAppWeb.Components.UI.Select
  import MyAppWeb.Components.UI.Stat
  import MyAppWeb.Components.UI.TimeChart
  import MyAppWeb.Components.UI.Toolbar

  alias MyAppWeb.Components.UI.Calendar, as: Cal
  alias MojaUI.TableQuery

  @callers ~w(Amina Baraka Chausiku Daudi Eshe Faraji Goma Hadija)
  @agents ~w(Neema Joel Rehema)

  # One page, many parts. The toolbar, the date range and the table all change the
  # same list; the figures and the chart above are worked out from that list, so
  # they follow it. The table pages the rows it is given.
  def mount(socket) do
    table =
      TableQuery.new(
        page_size: 5,
        sort_by: "date",
        sort_dir: "desc",
        sort_keys: ~w(caller date minutes)
      )

    {:ok,
     assign(socket,
       tick: 0,
       calls: calls(),
       table: table,
       q: "",
       status: nil,
       agent: "",
       preset: "this_month",
       from: ~D[2026-10-01],
       to: ~D[2026-10-31],
       archived: 0
     )}
  end

  def handle_event("filter", %{"filters" => f}, socket) do
    {:noreply,
     socket
     |> assign(q: f["q"] || "", status: blank(f["status"]), agent: f["agent"] || "")
     |> first_page()}
  end

  def handle_event("filter", _params, socket), do: {:noreply, socket}

  def handle_event("clear", _params, socket),
    do: {:noreply, socket |> assign(q: "", status: nil, agent: "") |> first_page()}

  def handle_event("date_range", %{"date_range" => params}, socket) do
    preset = params["range"] || socket.assigns.preset

    {from, to} =
      case preset do
        "this_month" -> {~D[2026-10-01], ~D[2026-10-31]}
        "last_month" -> {~D[2026-09-01], ~D[2026-09-30]}
        _ -> {parse(params["from"], socket.assigns.from), parse(params["to"], socket.assigns.to)}
      end

    {:noreply, socket |> assign(preset: preset, from: from, to: to) |> first_page()}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  def handle_event("select", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params))}

  # The selection holds across pages and filters, so it can hold calls the list
  # no longer shows. `keep/2` cuts it to the calls on the list now.
  def handle_event("archive", _params, socket) do
    %{table: table, calls: calls} = socket.assigns

    keys =
      table
      |> TableQuery.keep(Enum.map(filtered(socket.assigns), & &1.id))
      |> TableQuery.selected()

    {:noreply,
     assign(socket,
       calls: Enum.reject(calls, &(to_string(&1.id) in keys)),
       table: %{table | selected: MapSet.difference(table.selected, MapSet.new(keys))},
       archived: socket.assigns.archived + length(keys)
     )}
  end

  defp first_page(socket), do: update(socket, :table, &TableQuery.paginate(&1, 1))

  defp blank(""), do: nil
  defp blank(value), do: value

  defp parse(nil, default), do: default

  defp parse(iso, default) do
    case Date.from_iso8601(iso) do
      {:ok, date} -> date
      _ -> default
    end
  end

  defp in_words(date), do: Cal.format_date(Date.to_iso8601(date), Cal.date_pattern())

  defp filtered(a) do
    q = String.downcase(a.q)
    agent = String.downcase(a.agent)

    Enum.filter(a.calls, fn c ->
      Date.compare(c.date, a.from) != :lt and Date.compare(c.date, a.to) != :gt and
        (q == "" or String.contains?(String.downcase(c.caller <> " " <> c.phone), q)) and
        (agent == "" or String.contains?(String.downcase(c.agent), agent)) and
        (a.status == nil or a.status == "missed" == c.missed)
    end)
  end

  defp by_weekday(rows) do
    days = [
      "Mon",
      "Tue",
      "Wed",
      "Thu",
      "Fri",
      "Sat",
      "Sun"
    ]

    for {label, n} <- Enum.with_index(days, 1) do
      day = Enum.filter(rows, &(Date.day_of_week(&1.date) == n))
      missed = Enum.count(day, & &1.missed)
      %{label: label, values: [length(day) - missed, missed]}
    end
  end

  def render(assigns) do
    rows = filtered(assigns)
    missed = Enum.count(rows, & &1.missed)
    total = length(rows)

    assigns =
      assign(assigns,
        form: to_form(%{}, as: :filters),
        rows: rows,
        total: total,
        missed: missed,
        rate:
          if(total == 0, do: "0", else: Integer.to_string(round((total - missed) * 100 / total))),
        weekdays: by_weekday(rows),
        more_count: if(assigns.agent == "", do: 0, else: 1),
        statuses: [
          {"Answered", "answered"},
          {"Missed", "missed"}
        ],
        presets: [
          {"This month", "this_month"},
          {"Last month", "last_month"},
          {"Custom", "custom"}
        ]
      )

    ~H"""
    <div id={@id} class="flex w-full flex-col gap-8 p-6">
      <.stat_band id="workspace-stats" cols={3}>
        <.stat id="workspace-total" label="Calls" value={@total} />
        <.stat id="workspace-missed" label="Missed" value={@missed} />
        <.stat
          id="workspace-rate"
          label="Answer rate"
          value={@rate}
          unit="%"
          tone="accent"
        />
      </.stat_band>
      <.time_chart
        id="workspace-chart"
        title="Calls by weekday"
        x_label="Day"
        series={[
          %{name: "Answered", color: "chart-1"},
          %{name: "Missed", color: "destructive", hatch: true}
        ]}
        data={@weekdays}
      />
      <div class="flex flex-col gap-4">
        <.date_range_filter
          id="workspace-range"
          preset={@preset}
          from={@from}
          to={@to}
          options={@presets}
          summary={"#{in_words(@from)} - #{in_words(@to)}"}
          on_change="date_range"
          target={@myself}
        />
        <.toolbar
          for={@form}
          id="workspace-toolbar"
          phx-change="filter"
          phx-target={@myself}
          more_count={@more_count}
          active={@q != "" or @status != nil or @agent != ""}
          on_clear="clear"
          target={@myself}
        >
          <.toolbar_search
            id="workspace-q"
            name="filters[q]"
            value={@q}
            label="Search calls"
            placeholder="Search calls"
            on_clear="clear"
            target={@myself}
            phx-debounce="100"
          />
          <div class="w-44">
            <.select
              id="workspace-status"
              name="filters[status]"
              value={@status}
              label="Status"
              placeholder="All statuses"
              options={@statuses}
            />
          </div>
          <:more>
            <div class="grid gap-2">
              <.label for="workspace-agent">Agent</.label>
              <.input id="workspace-agent" name="filters[agent]" value={@agent} />
            </div>
          </:more>
        </.toolbar>
        <.data_table
          id="calls"
          label="Calls"
          rows={@rows}
          query={@table}
          on_sort="sort"
          on_page="page"
          on_select="select"
          target={@myself}
        >
          <:col :let={c} label="Caller" sort_key="caller" class="font-medium">
            {c.caller}
          </:col>
          <:col :let={c} label="Phone number">{c.phone}</:col>
          <:col :let={c} label="Agent">{c.agent}</:col>
          <:col :let={c} label="Status">
            <.badge variant={if c.missed, do: "outline", else: "secondary"}>
              {if c.missed,
                do: "Missed call",
                else: "Answered call"}
            </.badge>
          </:col>
          <:col :let={c} label="Date" sort_key="date">
            {Cal.format_date(Date.to_iso8601(c.date), Cal.date_pattern())}
          </:col>
          <:col :let={c} label="Minutes" sort_key="minutes" align="end">
            {c.minutes}
          </:col>
          <:bulk>
            <.button
              variant="outline"
              size="sm"
              phx-click={JS.push("archive") |> JS.focus(to: "#calls-select-all")}
              phx-target={@myself}
            >
              Archive
            </.button>
          </:bulk>
          <:empty title="No calls match these filters" />
        </.data_table>
        <p id="workspace-archived" role="status" class="text-sm text-muted-foreground">
          {gettext("Archived: %{count}", count: @archived)}
        </p>
      </div>
    </div>
    """
  end

  defp calls do
    for n <- 1..48 do
      missed = rem(n, 4) == 0

      %{
        id: n,
        caller: Enum.at(@callers, rem(n * 3, 8)),
        phone: "0712 000 " <> String.pad_leading("#{n}", 3, "0"),
        agent: Enum.at(@agents, rem(n, 3)),
        missed: missed,
        minutes: if(missed, do: 0, else: rem(n * 5, 17) + 1),
        date: Date.add(~D[2026-09-01], rem(n * 7, 60))
      }
    end
  end
end
```

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"fmt"
	"math"
	"slices"
	"strconv"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableWorkspace() Example {
	return &dataTableWorkspace{
		calls: dataTableWorkspaceCalls(),
		table: moja.NewTableQuery(moja.TableQueryOptions{
			PageSize: 5,
			SortBy:   "date",
			SortDir:  "desc",
			SortKeys: []string{"caller", "date", "minutes"},
		}),
		preset: "this_month",
		from:   time.Date(2026, 10, 1, 0, 0, 0, 0, time.UTC),
		to:     time.Date(2026, 10, 31, 0, 0, 0, 0, time.UTC),
	}
}

func dataTableWorkspaceCalls() []dataTableWorkspaceCall {
	callers := []string{"Amina", "Baraka", "Chausiku", "Daudi", "Eshe", "Faraji", "Goma", "Hadija"}
	agents := []string{"Neema", "Joel", "Rehema"}
	base := time.Date(2026, 9, 1, 0, 0, 0, 0, time.UTC)
	out := make([]dataTableWorkspaceCall, 48)
	for n := 1; n <= 48; n++ {
		missed := n%4 == 0
		mins := (n*5)%17 + 1
		if missed {
			mins = 0
		}
		out[n-1] = dataTableWorkspaceCall{
			id:      n,
			caller:  callers[(n*3)%8],
			phone:   fmt.Sprintf("0712 000 %03d", n),
			agent:   agents[n%3],
			missed:  missed,
			minutes: mins,
			date:    base.AddDate(0, 0, (n*7)%60),
		}
	}
	return out
}

type dataTableWorkspace struct {
	calls    []dataTableWorkspaceCall
	table    moja.TableQuery
	q        string
	status   string
	agent    string
	preset   string
	from     time.Time
	to       time.Time
	archived int
}

func (w *dataTableWorkspace) filtered() []dataTableWorkspaceCall {
	q := strings.ToLower(w.q)
	agent := strings.ToLower(w.agent)
	var out []dataTableWorkspaceCall
	for _, c := range w.calls {
		if c.date.Before(w.from) || c.date.After(w.to) {
			continue
		}
		if q != "" && !strings.Contains(strings.ToLower(c.caller+" "+c.phone), q) {
			continue
		}
		if agent != "" && !strings.Contains(strings.ToLower(c.agent), agent) {
			continue
		}
		if w.status != "" && (w.status == "missed") != c.missed {
			continue
		}
		out = append(out, c)
	}
	return out
}

func (w *dataTableWorkspace) handle(e *Event) {
	switch e.Name {
	case "filter":
		if e.has("filters[q]") || e.has("filters[status]") || e.has("filters[agent]") {
			w.q = e.get("filters[q]")
			w.status = e.get("filters[status]")
			w.agent = e.get("filters[agent]")
			w.table = w.table.GoToPage(1)
		}
	case "clear":
		w.q, w.status, w.agent = "", "", ""
		w.table = w.table.GoToPage(1)
	case "date_range":
		if v := e.get("date_range[range]"); v != "" {
			w.preset = v
		}
		switch w.preset {
		case "this_month":
			w.from = time.Date(2026, 10, 1, 0, 0, 0, 0, time.UTC)
			w.to = time.Date(2026, 10, 31, 0, 0, 0, 0, time.UTC)
		case "last_month":
			w.from = time.Date(2026, 9, 1, 0, 0, 0, 0, time.UTC)
			w.to = time.Date(2026, 9, 30, 0, 0, 0, 0, time.UTC)
		default:
			if t, err := time.Parse("2006-01-02", e.get("date_range[from]")); err == nil {
				w.from = t
			}
			if t, err := time.Parse("2006-01-02", e.get("date_range[to]")); err == nil {
				w.to = t
			}
		}
		w.table = w.table.GoToPage(1)
	case "sort":
		w.table = w.table.Sort(e.Form)
	case "page":
		w.table = w.table.Paginate(e.Form)
	case "select":
		w.table = w.table.Select(e.Form)
	case "archive":
		shown := w.filtered()
		shownKeys := make([]string, len(shown))
		for i, c := range shown {
			shownKeys[i] = strconv.Itoa(c.id)
		}
		keys := w.table.Keep(shownKeys).Selected()
		w.calls = slices.DeleteFunc(w.calls, func(c dataTableWorkspaceCall) bool {
			return slices.Contains(keys, strconv.Itoa(c.id))
		})
		// Remove archived keys from selection.
		remaining := make([]string, 0, len(w.calls))
		for _, c := range w.calls {
			remaining = append(remaining, strconv.Itoa(c.id))
		}
		w.table = w.table.Keep(remaining)
		w.archived += len(keys)
	}
}

templ (w *dataTableWorkspace) view() {
	{{
		rows := w.filtered()
		missed := 0
		for _, c := range rows {
			if c.missed {
				missed++
			}
		}
		total := len(rows)
		rate := "0"
		if total > 0 {
			rate = strconv.Itoa(int(math.Round(float64(total-missed) * 100.0 / float64(total))))
		}
		dayNames := []string{
			"Mon", "Tue", "Wed",
			"Thu", "Fri", "Sat", "Sun",
		}
		weekdays := make([]ui.TimeChartColumn, 7)
		for i, label := range dayNames {
			dayCount, dayMissed := 0, 0
			for _, c := range rows {
				wd := int(c.date.Weekday())
				if wd == 0 {
					wd = 7
				}
				if wd == i+1 {
					dayCount++
					if c.missed {
						dayMissed++
					}
				}
			}
			ans := float64(dayCount - dayMissed)
			mis := float64(dayMissed)
			weekdays[i] = ui.TimeChartColumn{Label: label, Values: []*float64{&ans, &mis}}
		}
		moreCount := 0
		if w.agent != "" {
			moreCount = 1
		}
		statuses := []ui.SelectOption{
			{Label: "Answered", Value: "answered"},
			{Label: "Missed", Value: "missed"},
		}
		presets := []ui.SelectOption{
			{Label: "This month", Value: "this_month"},
			{Label: "Last month", Value: "last_month"},
			{Label: "Custom", Value: "custom"},
		}
		q := w.table
	}}
	<div id="example" class="flex w-full flex-col gap-8 p-6">
		@ui.StatBand(ui.StatBandProps{ID: "workspace-stats", Cols: 3}) {
			@ui.Stat(ui.StatProps{ID: "workspace-total", Label: "Calls", Value: total})
			@ui.Stat(ui.StatProps{ID: "workspace-missed", Label: "Missed", Value: missed})
			@ui.Stat(ui.StatProps{ID: "workspace-rate", Label: "Answer rate", Value: rate, Unit: "%", Tone: "accent"})
		}
		@ui.TimeChart(ui.TimeChartProps{
			ID:     "workspace-chart",
			Title:  "Calls by weekday",
			XLabel: "Day",
			Series: []ui.TimeChartSeries{
				{Name: "Answered", Color: "chart-1"},
				{Name: "Missed", Color: "destructive", Hatch: true},
			},
			Data: weekdays,
		})
		<div class="flex flex-col gap-4">
			@ui.DateRangeFilter(ui.DateRangeFilterProps{
				ID:       "workspace-range",
				Preset:   w.preset,
				From:     w.from.Format("2006-01-02"),
				To:       w.to.Format("2006-01-02"),
				Options:  presets,
				Summary:  dataTableInWords(ctx, w.from) + " - " + dataTableInWords(ctx, w.to),
				OnChange: moja.Post("date_range"),
			})
			@ui.Toolbar(ui.ToolbarProps{
				ID:        "workspace-toolbar",
				OnChange:  moja.Post("filter"),
				MoreCount: moreCount,
				Active:    w.q != "" || w.status != "" || w.agent != "",
				OnClear:   moja.Post("clear"),
				More:      dataTableWorkspaceMore(w.agent),
			}) {
				@ui.ToolbarSearch(ui.ToolbarSearchProps{
					ID:          "workspace-q",
					Name:        "filters[q]",
					Value:       w.q,
					Label:       "Search calls",
					Placeholder: "Search calls",
					OnClear:     moja.Post("clear"),
					Attrs:       templ.Attributes{"phx-debounce": "100"},
				})
				<div class="w-44">
					@ui.Select(ui.SelectProps{
						Control:     ui.Control{ID: "workspace-status", Name: "filters[status]", Value: w.status},
						Label:       "Status",
						Placeholder: "All statuses",
						Options:     statuses,
					})
				</div>
			}
			@ui.DataTable(ui.DataTableProps[dataTableWorkspaceCall]{
				ID:       "calls",
				Label:    "Calls",
				Rows:     rows,
				Query:    &q,
				RowKey:   func(c dataTableWorkspaceCall) string { return strconv.Itoa(c.id) },
				OnSort:   moja.Post("sort"),
				OnPage:   moja.Post("page"),
				OnSelect: moja.Post("select"),
				Columns: []ui.DataTableCol[dataTableWorkspaceCall]{
					{Label: "Caller", SortKey: "caller", Field: func(c dataTableWorkspaceCall) any { return c.caller }, Class: "font-medium", Cell: func(c dataTableWorkspaceCall) templ.Component { return dataTableText(c.caller) }},
					{Label: "Phone number", Cell: func(c dataTableWorkspaceCall) templ.Component { return dataTableText(c.phone) }},
					{Label: "Agent", Cell: func(c dataTableWorkspaceCall) templ.Component { return dataTableText(c.agent) }},
					{Label: "Status", Cell: func(c dataTableWorkspaceCall) templ.Component { return dataTableCallStatusBadge(c.missed) }},
					{Label: "Date", SortKey: "date", Field: func(c dataTableWorkspaceCall) any { return c.date }, Cell: func(c dataTableWorkspaceCall) templ.Component { return dataTableText(dataTableInWords(ctx, c.date)) }},
					{Label: "Minutes", SortKey: "minutes", Field: func(c dataTableWorkspaceCall) any { return c.minutes }, Align: "end", Cell: func(c dataTableWorkspaceCall) templ.Component { return dataTableText(strconv.Itoa(c.minutes)) }},
				},
				Bulk:  func([]string) templ.Component { return dataTableWorkspaceBulk() },
				Empty: &ui.DataTableEmpty{Title: "No calls match these filters"},
			})
			<p id="workspace-archived" role="status" class="text-sm text-muted-foreground">
				{ fmt.Sprintf("Archived: %v", w.archived) }
			</p>
		</div>
	</div>
}

templ dataTableText(s string) {
	{ s }
}

var dataTableMonths = [...]string{
	"January", "February", "March", "April", "May", "June",
	"July", "August", "September", "October", "November", "December",
}

func dataTableInWords(ctx context.Context, t time.Time) string {
	r := strings.NewReplacer(
		"{month}", moja.T(ctx, dataTableMonths[t.Month()-1]),
		"{day}", strconv.Itoa(t.Day()),
		"{year}", strconv.Itoa(t.Year()),
	)
	return r.Replace(moja.T(ctx, "{month} {day}, {year}"))
}

templ dataTableCallStatusBadge(missed bool) {
	if missed {
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			Missed call
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Answered call
		}
	}
}

type dataTableWorkspaceCall struct {
	id      int
	caller  string
	phone   string
	agent   string
	missed  bool
	minutes int
	date    time.Time
}

templ dataTableWorkspaceMore(agent string) {
	<div class="grid gap-2">
		@ui.Label(ui.LabelProps{For: "workspace-agent"}) {
			Agent
		}
		@ui.Input(ui.InputProps{Control: ui.Control{ID: "workspace-agent", Name: "filters[agent]", Value: agent}})
	</div>
}

templ dataTableWorkspaceBulk() {
	@ui.Button(ui.ButtonProps{
		Variant: "outline",
		Size:    "sm",
		Attrs:   moja.OnClick(moja.Post("archive").Then(moja.Focus("#calls-select-all"))),
	}) {
		Archive
	}
}
```

### Groups with subtotals

Rows stand under their region. A closed region still shows its sum, and its row stays while the shops scroll.

```elixir
defmodule MyAppWeb.DataTableGroups do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket) do
    query = TableQuery.new(sort_keys: ~w(shop orders income))
    {:ok, assign(socket, table: query, printed: nil)}
  end

  def handle_event("group", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.toggle_group(&1, params))}

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("select", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params))}

  def handle_event("print", _params, socket) do
    count =
      socket.assigns.table
      |> TableQuery.keep(Enum.map(shops(), & &1.id))
      |> TableQuery.selected()
      |> length()

    {:noreply,
     socket |> assign(printed: count) |> update(:table, &TableQuery.select(&1, %{"none" => ""}))}
  end

  defp shops do
    for {{region, shop, orders, income}, id} <-
          Enum.with_index(
            [
              {"coast", "Kariakoo", 412, 18_400},
              {"coast", "Tanga", 188, 7_250},
              {"coast", "Bagamoyo", 96, 3_100},
              {"north", "Arusha", 301, 14_900},
              {"north", "Moshi", 154, 6_800},
              {"lake", "Mwanza", 267, 11_300},
              {"lake", "Bukoba", 73, 2_450},
              {"south", "Mbeya", 205, 8_900},
              {"south", "Songea", 61, 1_980}
            ],
            1
          ),
        do: %{id: id, region: region, shop: shop, orders: orders, income: income * 1000}
  end

  defp region("coast"), do: "Coast"
  defp region("north"), do: "North"
  defp region("lake"), do: "Lake"
  defp region("south"), do: "South"

  defp sum(rows, key), do: rows |> Enum.map(&Map.fetch!(&1, key)) |> Enum.sum() |> grouped()

  defp grouped(number),
    do: number |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <.data_table
        id="regions"
        label="Income by region"
        rows={shops()}
        query={@table}
        group_by={:region}
        group_sticky
        scroll_class="max-h-96"
        on_group="group"
        on_sort="sort"
        on_select="select"
        target={@myself}
      >
        <:group :let={g}>{region(g.key)}</:group>
        <:col
          :let={s}
          label="Shop"
          sort_key="shop"
          foot="Total"
        >
          {s.shop}
        </:col>
        <:col
          :let={s}
          label="Orders"
          sort_key="orders"
          align="end"
          subtotal={&sum(&1, :orders)}
          foot={sum(shops(), :orders)}
        >
          {s.orders}
        </:col>
        <:col
          :let={s}
          label="Income in TZS"
          sort_key="income"
          align="end"
          subtotal={&sum(&1, :income)}
          foot={sum(shops(), :income)}
        >
          {grouped(s.income)}
        </:col>
        <:bulk>
          <.button
            size="sm"
            variant="outline"
            phx-click={JS.push("print") |> JS.focus(to: "#regions-select-all")}
            phx-target={@myself}
          >
            Print
          </.button>
        </:bulk>
      </.data_table>
      <p id="regions-printed" role="status" class="text-sm text-muted-foreground">
        {if @printed, do: gettext("Shops to print: %{count}", count: @printed)}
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
	"context"
	"fmt"
	"net/url"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableGroups() Example {
	return &dataTableGroups{
		table: moja.NewTableQuery(moja.TableQueryOptions{SortKeys: []string{"shop", "orders", "income"}}),
	}
}

type dataTableGroups struct {
	table   moja.TableQuery
	printed *int
}

func (g *dataTableGroups) handle(e *Event) {
	switch e.Name {
	case "group":
		g.table = g.table.ToggleGroup(e.Form)
	case "sort":
		g.table = g.table.Sort(e.Form)
	case "select":
		g.table = g.table.Select(e.Form)
	case "print":
		shops := dataTableShops()
		keys := make([]string, len(shops))
		for i, s := range shops {
			keys[i] = strconv.Itoa(s.id)
		}
		count := len(g.table.Keep(keys).Selected())
		g.printed = &count
		g.table = g.table.Select(url.Values{"none": {""}})
	}
}

templ (g *dataTableGroups) view() {
	{{
		shops := dataTableShops()
		q := g.table
	}}
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		@ui.DataTable(ui.DataTableProps[dataTableShop]{
			ID:          "regions",
			Label:       "Income by region",
			Rows:        shops,
			Query:       &q,
			RowKey:      func(s dataTableShop) string { return strconv.Itoa(s.id) },
			GroupBy:     func(s dataTableShop) string { return s.region },
			GroupSticky: true,
			ScrollClass: "max-h-96",
			OnGroup:     moja.Post("group"),
			OnSort:      moja.Post("sort"),
			OnSelect:    moja.Post("select"),
			Group: func(gr ui.DataTableGroup[dataTableShop]) templ.Component {
				return dataTableText(dataTableRegionLabel(ctx, gr.Key))
			},
			Columns: []ui.DataTableCol[dataTableShop]{
				{Label: "Shop", SortKey: "shop", Field: func(s dataTableShop) any { return s.shop }, Foot: "Total", Cell: func(s dataTableShop) templ.Component { return dataTableText(s.shop) }},
				{Label: "Orders", SortKey: "orders", Field: func(s dataTableShop) any { return s.orders }, Align: "end", Subtotal: dataTableSumOrders, Foot: dataTableSumOrders(shops), Cell: func(s dataTableShop) templ.Component { return dataTableText(strconv.Itoa(s.orders)) }},
				{Label: "Income in TZS", SortKey: "income", Field: func(s dataTableShop) any { return s.income }, Align: "end", Subtotal: dataTableSumIncome, Foot: dataTableSumIncome(shops), Cell: func(s dataTableShop) templ.Component { return dataTableText(dataTableGroupedInt(s.income)) }},
			},
			Bulk: func([]string) templ.Component { return dataTableGroupsBulk() },
		})
		<p id="regions-printed" role="status" class="text-sm text-muted-foreground">
			if g.printed != nil {
				{ fmt.Sprintf("Shops to print: %v", *g.printed) }
			}
		</p>
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

templ dataTableText(s string) {
	{ s }
}

type dataTableShop struct {
	id     int
	region string
	shop   string
	orders int
	income int
}

func dataTableShops() []dataTableShop {
	raw := []struct {
		region, shop   string
		orders, income int
	}{
		{"coast", "Kariakoo", 412, 18_400},
		{"coast", "Tanga", 188, 7_250},
		{"coast", "Bagamoyo", 96, 3_100},
		{"north", "Arusha", 301, 14_900},
		{"north", "Moshi", 154, 6_800},
		{"lake", "Mwanza", 267, 11_300},
		{"lake", "Bukoba", 73, 2_450},
		{"south", "Mbeya", 205, 8_900},
		{"south", "Songea", 61, 1_980},
	}
	out := make([]dataTableShop, len(raw))
	for i, r := range raw {
		out[i] = dataTableShop{id: i + 1, region: r.region, shop: r.shop, orders: r.orders, income: r.income * 1000}
	}
	return out
}

func dataTableRegionLabel(ctx context.Context, r string) string {
	switch r {
	case "coast":
		return "Coast"
	case "north":
		return "North"
	case "lake":
		return "Lake"
	default:
		return "South"
	}
}

func dataTableSumOrders(rows []dataTableShop) string {
	total := 0
	for _, s := range rows {
		total += s.orders
	}
	return dataTableGroupedInt(total)
}

func dataTableSumIncome(rows []dataTableShop) string {
	total := 0
	for _, s := range rows {
		total += s.income
	}
	return dataTableGroupedInt(total)
}

templ dataTableGroupsBulk() {
	@ui.Button(ui.ButtonProps{
		Size:    "sm",
		Variant: "outline",
		Attrs:   moja.OnClick(moja.Post("print").Then(moja.Focus("#regions-select-all"))),
	}) {
		Print
	}
}
```

### A plan as a tree

Tasks under tasks, in the same columns. Choosing a task chooses the ones under it.

```elixir
defmodule MyAppWeb.DataTablePlan do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.CellChart
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket),
    do: {:ok, assign(socket, table: TableQuery.new(branches: ["build", "walls"]), moved: nil)}

  def handle_event("branch", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.toggle_branch(&1, params))}

  def handle_event("select", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params))}

  def handle_event("move", _params, socket) do
    count = length(TableQuery.selected(socket.assigns.table))

    {:noreply,
     socket |> assign(moved: count) |> update(:table, &TableQuery.select(&1, %{"none" => ""}))}
  end

  defp tasks do
    [
      task(
        "prepare",
        "Prepare",
        "Amina",
        ~D[2026-02-02],
        ~D[2026-02-13],
        100,
        [
          task(
            "measure",
            "Measure the plot",
            "Amina",
            ~D[2026-02-02],
            ~D[2026-02-04],
            100
          ),
          task(
            "permit",
            "Get the permit",
            "Baraka",
            ~D[2026-02-05],
            ~D[2026-02-13],
            100
          )
        ]
      ),
      task("build", "Build", "Baraka", ~D[2026-02-16], ~D[2026-04-24], 45, [
        task(
          "base",
          "Lay the base",
          "Juma",
          ~D[2026-02-16],
          ~D[2026-02-27],
          100
        ),
        task("walls", "Walls", "Juma", ~D[2026-03-02], ~D[2026-03-27], 50, [
          task(
            "bricks",
            "Order bricks",
            "Neema",
            ~D[2026-03-02],
            ~D[2026-03-04],
            100
          ),
          task(
            "lay",
            "Lay bricks",
            "Juma",
            ~D[2026-03-05],
            ~D[2026-03-27],
            25
          )
        ]),
        task("roof", "Roof", "Baraka", ~D[2026-03-30], ~D[2026-04-24], 0)
      ]),
      task(
        "open",
        "Open the shop",
        "Neema",
        ~D[2026-05-04],
        ~D[2026-05-04],
        0
      )
    ]
  end

  defp task(id, name, who, from, to, done, tasks \\ []),
    do: %{id: id, name: name, who: who, from: from, to: to, done: done, tasks: tasks}

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-4 p-6">
      <.data_table
        id="plan"
        label="Plan"
        rows={tasks()}
        query={@table}
        children={:tasks}
        on_branch="branch"
        on_select="select"
        target={@myself}
      >
        <:col :let={t} label="Task">{t.name}</:col>
        <:col :let={t} label="Who">{t.who}</:col>
        <:col :let={t} label="Start">
          {Calendar.strftime(t.from, "%d/%m")}
        </:col>
        <:col :let={t} label="End">{Calendar.strftime(t.to, "%d/%m")}</:col>
        <:col :let={t} label="Done"><.cell_ring value={t.done} /></:col>
        <:bulk>
          <.button
            size="sm"
            variant="outline"
            phx-click={JS.push("move") |> JS.focus(to: "#plan-select-all")}
            phx-target={@myself}
          >
            One week later
          </.button>
        </:bulk>
      </.data_table>
      <p id="plan-moved" role="status" class="text-sm text-muted-foreground">
        {if @moved, do: gettext("Tasks moved: %{count}", count: @moved)}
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
	"net/url"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTablePlan() Example {
	return &dataTablePlan{
		table: moja.NewTableQuery(moja.TableQueryOptions{OpenBranches: []string{"build", "walls"}}),
	}
}

type dataTablePlan struct {
	table moja.TableQuery
	moved *int
}

func (p *dataTablePlan) handle(e *Event) {
	switch e.Name {
	case "branch":
		p.table = p.table.ToggleBranch(e.Form)
	case "select":
		p.table = p.table.Select(e.Form)
	case "move":
		count := len(p.table.Selected())
		p.moved = &count
		p.table = p.table.Select(url.Values{"none": {""}})
	}
}

templ (p *dataTablePlan) view() {
	{{
		d := func(m time.Month, day int) time.Time { return time.Date(2026, m, day, 0, 0, 0, 0, time.UTC) }
		tasks := []dataTablePlanTask{
			{
				id: "prepare", name: "Prepare", who: "Amina", from: d(2, 2), to: d(2, 13), done: 100,
				tasks: []dataTablePlanTask{
					{id: "measure", name: "Measure the plot", who: "Amina", from: d(2, 2), to: d(2, 4), done: 100},
					{id: "permit", name: "Get the permit", who: "Baraka", from: d(2, 5), to: d(2, 13), done: 100},
				},
			},
			{
				id: "build", name: "Build", who: "Baraka", from: d(2, 16), to: d(4, 24), done: 45,
				tasks: []dataTablePlanTask{
					{id: "base", name: "Lay the base", who: "Juma", from: d(2, 16), to: d(2, 27), done: 100},
					{
						id: "walls", name: "Walls", who: "Juma", from: d(3, 2), to: d(3, 27), done: 50,
						tasks: []dataTablePlanTask{
							{id: "bricks", name: "Order bricks", who: "Neema", from: d(3, 2), to: d(3, 4), done: 100},
							{id: "lay", name: "Lay bricks", who: "Juma", from: d(3, 5), to: d(3, 27), done: 25},
						},
					},
					{id: "roof", name: "Roof", who: "Baraka", from: d(3, 30), to: d(4, 24), done: 0},
				},
			},
			{id: "open", name: "Open the shop", who: "Neema", from: d(5, 4), to: d(5, 4), done: 0},
		}
		q := p.table
	}}
	<div id="example" class="flex w-full flex-col gap-4 p-6">
		@ui.DataTable(ui.DataTableProps[dataTablePlanTask]{
			ID:       "plan",
			Label:    "Plan",
			Rows:     tasks,
			Query:    &q,
			RowKey:   func(t dataTablePlanTask) string { return t.id },
			Children: func(t dataTablePlanTask) []dataTablePlanTask { return t.tasks },
			OnBranch: moja.Post("branch"),
			OnSelect: moja.Post("select"),
			Columns: []ui.DataTableCol[dataTablePlanTask]{
				{Label: "Task", Cell: func(t dataTablePlanTask) templ.Component { return dataTableText(t.name) }},
				{Label: "Who", Cell: func(t dataTablePlanTask) templ.Component { return dataTableText(t.who) }},
				{Label: "Start", Cell: func(t dataTablePlanTask) templ.Component { return dataTableText(t.from.Format("02/01")) }},
				{Label: "End", Cell: func(t dataTablePlanTask) templ.Component { return dataTableText(t.to.Format("02/01")) }},
				{Label: "Done", Cell: func(t dataTablePlanTask) templ.Component { return ui.CellRing(ui.CellRingProps{Value: t.done}) }},
			},
			Bulk: func([]string) templ.Component { return dataTablePlanBulk() },
		})
		<p id="plan-moved" role="status" class="text-sm text-muted-foreground">
			if p.moved != nil {
				{ fmt.Sprintf("Tasks moved: %v", *p.moved) }
			}
		</p>
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTablePlanTask struct {
	id    string
	name  string
	who   string
	from  time.Time
	to    time.Time
	done  int
	tasks []dataTablePlanTask
}

templ dataTablePlanBulk() {
	@ui.Button(ui.ButtonProps{
		Size:    "sm",
		Variant: "outline",
		Attrs:   moja.OnClick(moja.Post("move").Then(moja.Focus("#plan-select-all"))),
	}) {
		One week later
	}
}
```

### Late invoices stay on top

A pinned row is on every page. The late ones start pinned, and every row can be pinned or let go.

```elixir
defmodule MyAppWeb.DataTableLate do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket) do
    late = for %{id: id, late: true} <- invoices(), into: %{}, do: {id, "top"}

    query =
      TableQuery.new(
        page_size: 4,
        sort_by: "due",
        sort_keys: ~w(number due amount),
        pins: late
      )

    {:ok, assign(socket, table: query)}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  def handle_event("pin", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.pin(&1, params))}

  defp invoices do
    for {amount, n} <-
          Enum.with_index([84, 260, 145, 90, 320, 75, 410, 130, 55, 220], 1) do
      %{
        id: n,
        number: "INV-#{200 + n}",
        due: Date.add(~D[2026-03-02], n * 3),
        amount: amount * 1000,
        late: n in [1, 2]
      }
    end
  end

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="late"
        label="Late invoices"
        rows={invoices()}
        query={@table}
        on_sort="sort"
        on_page="page"
        target={@myself}
      >
        <:col
          :let={i}
          label="Invoice"
          sort_key="number"
          class="font-medium"
        >
          {i.number}
        </:col>
        <:col :let={i} label="Status">
          <.badge variant={if i.late, do: "destructive-soft", else: "secondary"}>
            {if i.late, do: "Overdue", else: "Pending"}
          </.badge>
        </:col>
        <:col :let={i} label="Due" sort_key="due">
          {Calendar.strftime(i.due, "%d/%m/%Y")}
        </:col>
        <:col :let={i} label="Amount" sort_key="amount" align="end">
          {money(i.amount)}
        </:col>
        <:action :let={i}>
          <.button
            id={"late-pin-#{i.id}"}
            variant="ghost"
            size="xs"
            phx-click="pin"
            phx-target={@myself}
            phx-value-id={i.id}
            phx-value-to={if TableQuery.pinned(@table, i.id), do: "none", else: "top"}
            aria-labelledby={"late-pin-#{i.id} late-row-#{i.id}-title"}
          >
            {if TableQuery.pinned(@table, i.id),
              do: "Unpin",
              else: "Pin"}
          </.button>
        </:action>
      </.data_table>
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
	"strconv"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableLate() Example {
	return &dataTableLate{
		table: moja.NewTableQuery(moja.TableQueryOptions{
			PageSize: 4,
			SortBy:   "due",
			SortKeys: []string{"number", "due", "amount"},
			Pins:     map[string]string{"1": "top", "2": "top"},
		}),
	}
}

type dataTableLate struct {
	table moja.TableQuery
}

func (l *dataTableLate) handle(e *Event) {
	switch e.Name {
	case "sort":
		l.table = l.table.Sort(e.Form)
	case "page":
		l.table = l.table.Paginate(e.Form)
	case "pin":
		l.table = l.table.Pin(e.Form)
	}
}

templ (l *dataTableLate) view() {
	{{ q := l.table }}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableLateInvoice]{
			ID:     "late",
			Label:  "Late invoices",
			Rows:   dataTableLateInvoices(),
			Query:  &q,
			RowKey: func(i dataTableLateInvoice) string { return strconv.Itoa(i.id) },
			OnSort: moja.Post("sort"),
			OnPage: moja.Post("page"),
			Columns: []ui.DataTableCol[dataTableLateInvoice]{
				{Label: "Invoice", SortKey: "number", Field: func(i dataTableLateInvoice) any { return i.number }, Class: "font-medium", Cell: func(i dataTableLateInvoice) templ.Component { return dataTableText(i.number) }},
				{Label: "Status", Cell: func(i dataTableLateInvoice) templ.Component { return dataTableLateBadge(i.late) }},
				{Label: "Due", SortKey: "due", Field: func(i dataTableLateInvoice) any { return i.due }, Cell: func(i dataTableLateInvoice) templ.Component { return dataTableText(i.due.Format("02/01/2006")) }},
				{Label: "Amount", SortKey: "amount", Field: func(i dataTableLateInvoice) any { return i.amount }, Align: "end", Cell: func(i dataTableLateInvoice) templ.Component { return dataTableText(dataTableMoney(i.amount)) }},
			},
			Action: func(i dataTableLateInvoice) templ.Component {
				return dataTableLatePinBtn(i.id, l.table.Pinned(strconv.Itoa(i.id)) != "")
			},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableLateInvoice struct {
	id     int
	number string
	due    time.Time
	amount int
	late   bool
}

func dataTableLateInvoices() []dataTableLateInvoice {
	amounts := []int{84, 260, 145, 90, 320, 75, 410, 130, 55, 220}
	base := time.Date(2026, 3, 2, 0, 0, 0, 0, time.UTC)
	out := make([]dataTableLateInvoice, len(amounts))
	for i, amt := range amounts {
		n := i + 1
		out[i] = dataTableLateInvoice{
			id:     n,
			number: fmt.Sprintf("INV-%d", 200+n),
			due:    base.AddDate(0, 0, n*3),
			amount: amt * 1000,
			late:   n == 1 || n == 2,
		}
	}
	return out
}

templ dataTableLateBadge(late bool) {
	if late {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			Overdue
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Pending
		}
	}
}

templ dataTableLatePinBtn(id int, pinned bool) {
	{{
		idStr := strconv.Itoa(id)
		to := "top"
		if pinned {
			to = "none"
		}
	}}
	@ui.Button(ui.ButtonProps{
		ID:      "late-pin-" + idStr,
		Variant: "ghost",
		Size:    "xs",
		Attrs: moja.Attrs(
			moja.OnClick(moja.Post("pin")),
			templ.Attributes{
				"phx-value-id":    idStr,
				"phx-value-to":    to,
				"aria-labelledby": "late-pin-" + idStr + " late-row-" + idStr + "-title",
			},
		),
	}) {
		if pinned {
			Unpin
		} else {
			Pin
		}
	}
}
```

### A queue with time left

The most urgent request first. Filter under a heading, and choose what the table shows.

```elixir
defmodule MyAppWeb.DataTableQueue do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket) do
    query =
      TableQuery.new(
        sort_by: "left",
        sort_keys: ~w(subject left),
        filter_keys: ~w(subject priority)
      )

    {:ok, assign(socket, tick: 0, table: query)}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("filter", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.filter(&1, params))}

  def handle_event("view", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.view(&1, params))}

  # The time left is worked out when the table is drawn, from the moment it is due.
  defp requests(tick) do
    for {id, subject, from, priority, seconds} <- [
          {31, "The invoice shows the wrong month", "Amina Juma", "high",
           254},
          {28, "A parcel did not arrive", "Baraka Mushi", "high", -340},
          {35, "How do I add a second branch?", "Neema Kileo", "low",
           13_500},
          {33, "The app closes when I print", "Juma Salim", "normal",
           2_780},
          {30, "Change the name on my account", "Eshe Omari", "normal",
           5_460}
        ],
        do: %{id: id, subject: subject, from: from, priority: priority, left: seconds - tick}
  end

  defp priorities do
    [
      {"High", "high"},
      {"Normal", "normal"},
      {"Low priority", "low"}
    ]
  end

  defp name(priority),
    do: Enum.find_value(priorities(), &(elem(&1, 1) == priority && elem(&1, 0)))

  attr :seconds, :integer, required: true

  defp time_left(assigns) do
    ~H"""
    <span class={[
      "tabular-nums",
      @seconds < 0 && "font-medium text-destructive",
      @seconds in 0..900 && "font-medium text-warning"
    ]}>
      <%= if @seconds < 0 do %>
        {gettext("%{time} late", time: clock(-@seconds))}
      <% else %>
        {clock(@seconds)}
      <% end %>
    </span>
    """
  end

  defp clock(seconds) do
    [div(seconds, 3600), seconds |> rem(3600) |> div(60), rem(seconds, 60)]
    |> Enum.map_join(":", &String.pad_leading("#{&1}", 2, "0"))
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="queue"
        label="Requests"
        rows={requests(@tick)}
        query={@table}
        variant="frame"
        on_sort="sort"
        on_filter="filter"
        on_view="view"
        target={@myself}
      >
        <:toolbar>
          <h3 class="text-sm font-medium">Requests</h3>
        </:toolbar>
        <:col
          :let={r}
          label="Subject"
          sort_key="subject"
          filter="text"
          always
          class="font-medium"
        >
          {r.subject}
        </:col>
        <:col :let={r} label="From" key="from">{r.from}</:col>
        <:col
          :let={r}
          label="Priority"
          key="priority"
          filter={priorities()}
        >
          <.badge variant={if r.priority == "high", do: "destructive-soft", else: "secondary"}>
            {name(r.priority)}
          </.badge>
        </:col>
        <:col :let={r} label="Time left" sort_key="left" align="end">
          <.time_left seconds={r.left} />
        </:col>
        <:empty title="No request matches" />
      </.data_table>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableQueue() Example {
	return &dataTableQueue{
		table: moja.NewTableQuery(moja.TableQueryOptions{
			SortBy:     "left",
			SortKeys:   []string{"subject", "left"},
			FilterKeys: []string{"subject", "priority"},
		}),
	}
}

type dataTableQueue struct {
	count int
	table moja.TableQuery
}

func (q *dataTableQueue) tick(n int) { q.count = n }

func (q *dataTableQueue) handle(e *Event) {
	switch e.Name {
	case "sort":
		q.table = q.table.Sort(e.Form)
	case "filter":
		q.table = q.table.Filter(e.Form)
	case "view":
		q.table = q.table.View(e.Form)
	}
}

templ (q *dataTableQueue) view() {
	{{
		reqs := []dataTableQueueReq{
			{id: 31, subject: "The invoice shows the wrong month", from: "Amina Juma", priority: "high", left: 254 - q.count},
			{id: 28, subject: "A parcel did not arrive", from: "Baraka Mushi", priority: "high", left: -340 - q.count},
			{id: 35, subject: "How do I add a second branch?", from: "Neema Kileo", priority: "low", left: 13_500 - q.count},
			{id: 33, subject: "The app closes when I print", from: "Juma Salim", priority: "normal", left: 2_780 - q.count},
			{id: 30, subject: "Change the name on my account", from: "Eshe Omari", priority: "normal", left: 5_460 - q.count},
		}
		priorities := []ui.SelectOption{
			{Label: "High", Value: "high"},
			{Label: "Normal", Value: "normal"},
			{Label: "Low priority", Value: "low"},
		}
		priorityName := func(p string) string {
			for _, o := range priorities {
				if o.Value == p {
					return o.Label
				}
			}
			return p
		}
		tq := q.table
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableQueueReq]{
			ID:       "queue",
			Label:    "Requests",
			Rows:     reqs,
			Query:    &tq,
			RowKey:   func(r dataTableQueueReq) string { return strconv.Itoa(r.id) },
			Variant:  "frame",
			OnSort:   moja.Post("sort"),
			OnFilter: moja.Post("filter"),
			OnView:   moja.Post("view"),
			Toolbar:  dataTableHeading("Requests"),
			Columns: []ui.DataTableCol[dataTableQueueReq]{
				{Label: "Subject", SortKey: "subject", FilterText: true, Always: true, Field: func(r dataTableQueueReq) any { return r.subject }, Class: "font-medium", Cell: func(r dataTableQueueReq) templ.Component { return dataTableText(r.subject) }},
				{Label: "From", Key: "from", Cell: func(r dataTableQueueReq) templ.Component { return dataTableText(r.from) }},
				{Label: "Priority", Key: "priority", FilterOptions: priorities, Field: func(r dataTableQueueReq) any { return r.priority }, Cell: func(r dataTableQueueReq) templ.Component {
					return dataTablePriorityBadge(r.priority, priorityName(r.priority))
				}},
				{Label: "Time left", SortKey: "left", Field: func(r dataTableQueueReq) any { return r.left }, Align: "end", Cell: func(r dataTableQueueReq) templ.Component { return dataTableTimeLeft(r.left) }},
			},
			Empty: &ui.DataTableEmpty{Title: "No request matches"},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

templ dataTableHeading(title string) {
	<h3 class="text-sm font-medium">{ title }</h3>
}

type dataTableQueueReq struct {
	id       int
	subject  string
	from     string
	priority string
	left     int
}

func dataTableClock(seconds int) string {
	return fmt.Sprintf("%02d:%02d:%02d", seconds/3600, (seconds%3600)/60, seconds%60)
}

templ dataTableTimeLeft(seconds int) {
	<span class={ "tabular-nums", templ.KV("font-medium text-destructive", seconds < 0), templ.KV("font-medium text-warning", seconds >= 0 && seconds <= 900) }>
		if seconds < 0 {
			{ fmt.Sprintf("%v late", dataTableClock(-seconds)) }
		} else {
			{ dataTableClock(seconds) }
		}
	</span>
}

templ dataTablePriorityBadge(priority, label string) {
	if priority == "high" {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			{ label }
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			{ label }
		}
	}
}
```

### Edit in place

Type in a cell and go on with Tab. The server checks each value; a price below zero is refused. Nothing is stored before Save.

```elixir
defmodule MyAppWeb.DataTableEdit do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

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

  defp check("name", text) do
    case String.trim(text) do
      "" -> {:error, "Write a name."}
      name -> {:ok, name}
    end
  end

  defp check(column, text) when column in ~w(stock price) do
    case text |> String.replace([",", " "], "") |> Integer.parse() do
      {number, ""} when number >= 0 -> {:ok, number}
      {_number, ""} -> {:error, "Not below zero."}
      _ -> {:error, "Write a whole number."}
    end
  end

  defp check("shelf", shelf) when shelf in ~w(A B C), do: {:ok, shelf}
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
      }
    ]
  end

  defp grouped(number),
    do: number |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")

  def render(assigns) do
    ~H"""
    <div id={@id} data-tick={@tick} class="w-full p-6">
      <.data_table
        id="stock"
        label="Stock"
        rows={@goods}
        query={@table}
        on_edit="edit"
        on_save="save"
        on_discard="discard"
        target={@myself}
      >
        <:col
          :let={g}
          label="Item"
          key="name"
          editable="text"
          class="font-medium"
        >
          {g.name}
        </:col>
        <:col
          :let={g}
          label="In stock"
          key="stock"
          editable="number"
          align="end"
        >
          {g.stock}
        </:col>
        <:col
          :let={g}
          label="Price in TZS"
          key="price"
          editable="number"
          align="end"
        >
          {grouped(g.price)}
        </:col>
        <:col
          :let={g}
          label="Shelf"
          key="shelf"
          editable="select"
          options={~w(A B C)}
        >
          {g.shelf}
        </:col>
        <:col label="On sale" key="sold" editable="switch"></:col>
        <:col :let={g} label="Status">
          <.badge variant={if g.stock == 0, do: "destructive-soft", else: "secondary"}>
            {if g.stock == 0,
              do: "Sold out",
              else: "In stock"}
          </.badge>
        </:col>
      </.data_table>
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

func openDataTableEdit() Example {
	return &dataTableEdit{
		table: moja.NewTableQuery(moja.TableQueryOptions{}),
	}
}

type dataTableEdit struct {
	count int
	table moja.TableQuery
	goods []dataTableGood
}

func (g *dataTableEdit) tick(n int) { g.count = n }

func (g *dataTableEdit) items(ctx context.Context) []dataTableGood {
	if g.goods != nil {
		return g.goods
	}
	return []dataTableGood{
		{id: 1, name: "Rice, 5 kg", stock: 42, price: 18_000, shelf: "A", sold: true},
		{id: 2, name: "Beans, 1 kg", stock: 8, price: 3_500, shelf: "A", sold: true},
		{id: 3, name: "Cooking oil, 3 l", stock: 0, price: 16_500, shelf: "B", sold: false},
		{id: 4, name: "Tea, 250 g", stock: 65, price: 4_200, shelf: "C", sold: true},
	}
}

func (g *dataTableEdit) handle(e *Event) {
	if g.goods == nil {
		g.goods = g.items(e.ctx)
	}
	switch e.Name {
	case "edit":
		g.table = g.table.Edit(e.Form, func(_id, column, text string) (any, error) {
			switch column {
			case "name":
				name := strings.TrimSpace(text)
				if name == "" {
					return nil, errors.New("Write a name.")
				}
				return name, nil
			case "stock", "price":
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
				return nil, errors.New("This cannot be changed.")
			case "sold":
				if text == "true" || text == "false" {
					return text == "true", nil
				}
				return nil, errors.New("This cannot be changed.")
			default:
				return nil, errors.New("This cannot be changed.")
			}
		})
	case "discard":
		g.table = g.table.Discard()
	case "save":
		changes := g.table.Changes()
		for i, item := range g.goods {
			if rowChanges := changes[strconv.Itoa(item.id)]; len(rowChanges) > 0 {
				g.goods[i] = dataTableApplyGoodDrafts(item, rowChanges)
			}
		}
		g.table = g.table.Discard()
	}
}

templ (g *dataTableEdit) view() {
	{{
		rows := g.items(ctx)
		q := g.table
		shelves := []ui.SelectOption{{Label: "A", Value: "A"}, {Label: "B", Value: "B"}, {Label: "C", Value: "C"}}
	}}
	<div id="example" data-tick={ strconv.Itoa(g.count) } class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableGood]{
			ID:          "stock",
			Label:       "Stock",
			Rows:        rows,
			Query:       &q,
			RowKey:      func(item dataTableGood) string { return strconv.Itoa(item.id) },
			ApplyDrafts: dataTableApplyGoodDrafts,
			OnEdit:      moja.Post("edit"),
			OnSave:      moja.Post("save"),
			OnDiscard:   moja.Post("discard"),
			Columns: []ui.DataTableCol[dataTableGood]{
				{Label: "Item", Key: "name", Editable: "text", Field: func(item dataTableGood) any { return item.name }, Class: "font-medium", Cell: func(item dataTableGood) templ.Component { return dataTableText(item.name) }},
				{Label: "In stock", Key: "stock", Editable: "number", Field: func(item dataTableGood) any { return item.stock }, Align: "end", Cell: func(item dataTableGood) templ.Component { return dataTableText(strconv.Itoa(item.stock)) }},
				{Label: "Price in TZS", Key: "price", Editable: "number", Field: func(item dataTableGood) any { return item.price }, Align: "end", Cell: func(item dataTableGood) templ.Component { return dataTableText(dataTableGroupedInt(item.price)) }},
				{Label: "Shelf", Key: "shelf", Editable: "select", Options: shelves, Field: func(item dataTableGood) any { return item.shelf }, Cell: func(item dataTableGood) templ.Component { return dataTableText(item.shelf) }},
				{Label: "On sale", Key: "sold", Editable: "switch", Field: func(item dataTableGood) any { return item.sold }},
				{Label: "Status", Cell: func(item dataTableGood) templ.Component { return dataTableStockBadge(item.stock) }},
			},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

templ dataTableText(s string) {
	{ s }
}

type dataTableGood struct {
	id    int
	name  string
	stock int
	price int
	shelf string
	sold  bool
}

func dataTableApplyGoodDrafts(item dataTableGood, drafts map[string]any) dataTableGood {
	for col, val := range drafts {
		switch col {
		case "name":
			if s, ok := val.(string); ok {
				item.name = s
			}
		case "stock":
			if n, ok := val.(int); ok {
				item.stock = n
			}
		case "price":
			if n, ok := val.(int); ok {
				item.price = n
			}
		case "shelf":
			if s, ok := val.(string); ok {
				item.shelf = s
			}
		case "sold":
			if b, ok := val.(bool); ok {
				item.sold = b
			}
		}
	}
	return item
}

templ dataTableStockBadge(stock int) {
	if stock == 0 {
		@ui.Badge(ui.BadgeProps{Variant: "destructive-soft"}) {
			Sold out
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			In stock
		}
	}
}
```

### Rights by role

A switch for each role. A role that cannot see payments cannot refund them, and the server says so.

```elixir
defmodule MyAppWeb.DataTableRights do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  @roles ~w(manager cashier viewer)

  def mount(socket) do
    rights = [
      %{id: "see_orders", area: "orders", manager: true, cashier: true, viewer: true},
      %{id: "edit_orders", area: "orders", manager: true, cashier: true, viewer: false},
      %{id: "see_payments", area: "money", manager: true, cashier: true, viewer: false},
      %{id: "refund", area: "money", manager: true, cashier: false, viewer: false}
    ]

    {:ok, assign(socket, table: TableQuery.new(), rights: rights)}
  end

  def handle_event("edit", params, socket) do
    %{rights: rights, table: table} = socket.assigns
    now = &on?(rights, table, &1, &2)

    {:noreply, assign(socket, table: TableQuery.edit(table, params, &check(now, &1, &2, &3)))}
  end

  def handle_event("discard", _params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.discard/1)}

  def handle_event("save", _params, socket) do
    %{rights: rights, table: table} = socket.assigns

    rights =
      for right <- rights do
        Map.merge(right, %{
          manager: on?(rights, table, right.id, "manager"),
          cashier: on?(rights, table, right.id, "cashier"),
          viewer: on?(rights, table, right.id, "viewer")
        })
      end

    {:noreply, assign(socket, rights: rights, table: TableQuery.discard(table))}
  end

  defp check(now, "refund", role, "true") when role in @roles do
    if now.("see_payments", role),
      do: {:ok, true},
      else: {:error, "First let this role see payments."}
  end

  defp check(_now, _right, role, text) when role in @roles and text in ~w(true false),
    do: {:ok, text == "true"}

  defp check(_now, _right, _role, _text),
    do: {:error, "This cannot be changed."}

  # What is chosen now: the draft, or what is stored.
  defp on?(rights, table, id, role) do
    right = Enum.find(rights, &(&1.id == id))
    stored = right && Map.fetch!(right, String.to_existing_atom(role))
    get_in(TableQuery.changes(table), [id, role]) |> then(&if(&1 == nil, do: stored, else: &1))
  end

  defp name("see_orders"), do: "See orders"
  defp name("edit_orders"), do: "Change orders"
  defp name("see_payments"), do: "See payments"
  defp name("refund"), do: "Give money back"

  defp area("orders"), do: "Orders"
  defp area("money"), do: "Money"

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="rights"
        label="Rights by role"
        rows={@rights}
        query={@table}
        group_by={:area}
        on_edit="edit"
        on_save="save"
        on_discard="discard"
        target={@myself}
      >
        <:group :let={g}>{area(g.key)}</:group>
        <:col :let={r} label="Right">{name(r.id)}</:col>
        <:col
          label="Manager"
          key="manager"
          editable="switch"
          align="center"
        >
        </:col>
        <:col
          label="Cashier"
          key="cashier"
          editable="switch"
          align="center"
        >
        </:col>
        <:col label="Viewer" key="viewer" editable="switch" align="center">
        </:col>
      </.data_table>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableRights() Example {
	return &dataTableRights{
		table: moja.NewTableQuery(moja.TableQueryOptions{}),
		rights: []dataTableRight{
			{id: "see_orders", area: "orders", manager: true, cashier: true, viewer: true},
			{id: "edit_orders", area: "orders", manager: true, cashier: true, viewer: false},
			{id: "see_payments", area: "money", manager: true, cashier: true, viewer: false},
			{id: "refund", area: "money", manager: true, cashier: false, viewer: false},
		},
	}
}

type dataTableRight struct {
	id      string
	area    string
	manager bool
	cashier bool
	viewer  bool
}

type dataTableRights struct {
	table  moja.TableQuery
	rights []dataTableRight
}

func (r *dataTableRights) isOn(id, role string) bool {
	if row := r.table.Changes()[id]; row != nil {
		if v, ok := row[role]; ok {
			if b, ok := v.(bool); ok {
				return b
			}
		}
	}
	for _, item := range r.rights {
		if item.id == id {
			switch role {
			case "manager":
				return item.manager
			case "cashier":
				return item.cashier
			case "viewer":
				return item.viewer
			}
		}
	}
	return false
}

func (r *dataTableRights) handle(e *Event) {
	switch e.Name {
	case "edit":
		r.table = r.table.Edit(e.Form, func(id, role, text string) (any, error) {
			if role != "manager" && role != "cashier" && role != "viewer" {
				return nil, errors.New("This cannot be changed.")
			}
			if id == "refund" && text == "true" {
				if r.isOn("see_payments", role) {
					return true, nil
				}
				return nil, errors.New("First let this role see payments.")
			}
			if text == "true" || text == "false" {
				return text == "true", nil
			}
			return nil, errors.New("This cannot be changed.")
		})
	case "discard":
		r.table = r.table.Discard()
	case "save":
		for i, item := range r.rights {
			r.rights[i].manager = r.isOn(item.id, "manager")
			r.rights[i].cashier = r.isOn(item.id, "cashier")
			r.rights[i].viewer = r.isOn(item.id, "viewer")
		}
		r.table = r.table.Discard()
	}
}

templ (r *dataTableRights) view() {
	{{ q := r.table }}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableRight]{
			ID:        "rights",
			Label:     "Rights by role",
			Rows:      r.rights,
			Query:     &q,
			RowKey:    func(rt dataTableRight) string { return rt.id },
			GroupBy:   func(rt dataTableRight) string { return rt.area },
			OnEdit:    moja.Post("edit"),
			OnSave:    moja.Post("save"),
			OnDiscard: moja.Post("discard"),
			Group: func(g ui.DataTableGroup[dataTableRight]) templ.Component {
				return dataTableText(dataTableRightArea(ctx, g.Key))
			},
			Columns: []ui.DataTableCol[dataTableRight]{
				{Label: "Right", Cell: func(rt dataTableRight) templ.Component { return dataTableText(dataTableRightName(ctx, rt.id)) }},
				{Label: "Manager", Key: "manager", Editable: "switch", Align: "center", Field: func(rt dataTableRight) any { return rt.manager }},
				{Label: "Cashier", Key: "cashier", Editable: "switch", Align: "center", Field: func(rt dataTableRight) any { return rt.cashier }},
				{Label: "Viewer", Key: "viewer", Editable: "switch", Align: "center", Field: func(rt dataTableRight) any { return rt.viewer }},
			},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

func dataTableRightName(ctx context.Context, id string) string {
	switch id {
	case "see_orders":
		return "See orders"
	case "edit_orders":
		return "Change orders"
	case "see_payments":
		return "See payments"
	default:
		return "Give money back"
	}
}

func dataTableRightArea(ctx context.Context, area string) string {
	if area == "orders" {
		return "Orders"
	}
	return "Money"
}
```

### Small charts in the cells

A line, a bar with a target, a change and a score. Drag the edge of a heading, or choose the columns.

```elixir
defmodule MyAppWeb.DataTableCampaigns do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.CellChart
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket) do
    query = TableQuery.new(sort_by: "sales", sort_dir: "desc", sort_keys: ~w(name sales change))
    {:ok, assign(socket, table: query)}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("view", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.view(&1, params))}

  defp campaigns do
    [
      %{
        id: 1,
        name: "School start",
        visits: [310, 420, 380, 560, 610, 740, 820],
        spent: 640,
        sales: 412,
        change: 18.4,
        score: 5
      },
      %{
        id: 2,
        name: "Rainy season",
        visits: [520, 480, 510, 430, 390, 350, 330],
        spent: 910,
        sales: 268,
        change: -9.2,
        score: 3
      },
      %{
        id: 3,
        name: "New neighbours",
        visits: [90, 110, nil, 160, 150, 190, 240],
        spent: 180,
        sales: 97,
        change: 31,
        score: 4
      },
      %{
        id: 4,
        name: "Weekend offer",
        visits: [260, 255, 270, 262, 258, 266, 261],
        spent: 455,
        sales: 154,
        change: 0,
        score: 2
      }
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="campaigns"
        label="Campaigns"
        rows={campaigns()}
        query={@table}
        resizable
        on_sort="sort"
        on_view="view"
        target={@myself}
      >
        <:toolbar>
          <h3 class="text-sm font-medium">Campaigns</h3>
        </:toolbar>
        <:col
          :let={c}
          label="Campaign"
          sort_key="name"
          always
          class="font-medium"
        >
          {c.name}
        </:col>
        <:col :let={c} label="Visits" key="visits">
          <.cell_line points={c.visits} label="Visits, last 7 days" />
        </:col>
        <:col :let={c} label="Budget used" key="spent">
          <.cell_bar value={c.spent} max={1000} target={700} good="under" />
        </:col>
        <:col :let={c} label="Sales" sort_key="sales" align="end">
          <.cell_heat value={c.sales} max={412} />
        </:col>
        <:col :let={c} label="Change" sort_key="change" align="end">
          <.cell_change value={c.change} />
        </:col>
        <:col :let={c} label="Quality" key="score">
          <.cell_score value={c.score} />
        </:col>
      </.data_table>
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

func openDataTableCampaigns() Example {
	return &dataTableCampaigns{
		table: moja.NewTableQuery(moja.TableQueryOptions{
			SortBy:   "sales",
			SortDir:  "desc",
			SortKeys: []string{"name", "sales", "change"},
		}),
	}
}

type dataTableCampaigns struct {
	table moja.TableQuery
}

func (c *dataTableCampaigns) handle(e *Event) {
	switch e.Name {
	case "sort":
		c.table = c.table.Sort(e.Form)
	case "view":
		c.table = c.table.View(e.Form)
	}
}

templ (c *dataTableCampaigns) view() {
	{{
		rows := []dataTableCampaign{
			{id: 1, name: "School start", visits: []any{310, 420, 380, 560, 610, 740, 820}, spent: 640, sales: 412, change: 18.4, score: 5},
			{id: 2, name: "Rainy season", visits: []any{520, 480, 510, 430, 390, 350, 330}, spent: 910, sales: 268, change: -9.2, score: 3},
			{id: 3, name: "New neighbours", visits: []any{90, 110, nil, 160, 150, 190, 240}, spent: 180, sales: 97, change: 31, score: 4},
			{id: 4, name: "Weekend offer", visits: []any{260, 255, 270, 262, 258, 266, 261}, spent: 455, sales: 154, change: 0, score: 2},
		}
		q := c.table
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableCampaign]{
			ID:        "campaigns",
			Label:     "Campaigns",
			Rows:      rows,
			Query:     &q,
			RowKey:    func(r dataTableCampaign) string { return strconv.Itoa(r.id) },
			Resizable: true,
			OnSort:    moja.Post("sort"),
			OnView:    moja.Post("view"),
			Toolbar:   dataTableHeading("Campaigns"),
			Columns: []ui.DataTableCol[dataTableCampaign]{
				{Label: "Campaign", SortKey: "name", Always: true, Field: func(r dataTableCampaign) any { return r.name }, Class: "font-medium", Cell: func(r dataTableCampaign) templ.Component { return dataTableText(r.name) }},
				{Label: "Visits", Key: "visits", Cell: func(r dataTableCampaign) templ.Component {
					return ui.CellLine(ui.CellLineProps{Points: r.visits, Label: "Visits, last 7 days"})
				}},
				{Label: "Budget used", Key: "spent", Cell: func(r dataTableCampaign) templ.Component {
					return ui.CellBar(ui.CellBarProps{Value: r.spent, Max: 1000, Target: 700, Good: "under"})
				}},
				{Label: "Sales", SortKey: "sales", Field: func(r dataTableCampaign) any { return r.sales }, Align: "end", Cell: func(r dataTableCampaign) templ.Component {
					return ui.CellHeat(ui.CellHeatProps{Value: r.sales, Max: 412})
				}},
				{Label: "Change", SortKey: "change", Field: func(r dataTableCampaign) any { return r.change }, Align: "end", Cell: func(r dataTableCampaign) templ.Component { return ui.CellChange(ui.CellChangeProps{Value: r.change}) }},
				{Label: "Quality", Key: "score", Cell: func(r dataTableCampaign) templ.Component { return ui.CellScore(ui.CellScoreProps{Value: r.score}) }},
			},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableCampaign struct {
	id     int
	name   string
	visits []any
	spent  int
	sales  int
	change float64
	score  int
}

templ dataTableHeading(title string) {
	<h3 class="text-sm font-medium">{ title }</h3>
}
```

### More rows on scroll

A log of requests in a stream. The next ones load when the last one comes into view.

```elixir
defmodule MyAppWeb.DataTableLog do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  @page 20
  @all 70

  # The server keeps only where it is: the rows live in the page.
  def mount(socket) do
    {:ok, socket |> assign(last: @page, more: "ready") |> stream(:log, rows(1..@page))}
  end

  def handle_event("more", _params, %{assigns: %{last: last}} = socket) when last < @all do
    to = min(last + @page, @all)
    more = if to == @all, do: "end", else: "ready"
    {:noreply, socket |> assign(last: to, more: more) |> stream(:log, rows((last + 1)..to))}
  end

  def handle_event("more", _params, socket), do: {:noreply, socket}

  defp rows(range) do
    for n <- range do
      status = Enum.at([200, 200, 201, 200, 404, 200, 200, 500, 200], rem(n, 9))

      %{
        id: n,
        time: Time.add(~T[14:30:00], -n * 7),
        method: if(status == 201, do: "POST", else: "GET"),
        path: Enum.at(~w(/orders /orders/14 /prices /customers /login), rem(n * 3, 5)),
        status: status,
        ms: rem(n * 37, 180) + 12
      }
    end
  end

  defp color(status) when status >= 500, do: "destructive-soft"
  defp color(status) when status >= 400, do: "warning"
  defp color(_status), do: "secondary"

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="log"
        label="Requests to the server"
        rows={@streams.log}
        size="sm"
        scroll_class="max-h-80"
        more={@more}
        on_more="more"
        target={@myself}
      >
        <:col :let={r} label="Path" mobile="title" class="font-mono text-xs">
          {r.method} {r.path}
        </:col>
        <:col :let={r} label="Time" class="tabular-nums">
          {Time.to_iso8601(r.time)}
        </:col>
        <:col :let={r} label="Status">
          <.badge variant={color(r.status)}>{r.status}</.badge>
        </:col>
        <:col :let={r} label="Milliseconds" align="end">{r.ms}</:col>
      </.data_table>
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
	"strconv"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableLog() Example {
	return &dataTableLog{
		last:  20,
		more:  "ready",
		delta: dataTableLogRows(1, 20),
	}
}

func dataTableLogRows(from, to int) []ui.DataTableStreamRow[dataTableLogRow] {
	statuses := []int{200, 200, 201, 200, 404, 200, 200, 500, 200}
	paths := []string{"/orders", "/orders/14", "/prices", "/customers", "/login"}
	base := time.Date(2026, 1, 1, 14, 30, 0, 0, time.UTC)
	out := make([]ui.DataTableStreamRow[dataTableLogRow], 0, to-from+1)
	for n := from; n <= to; n++ {
		st := statuses[n%9]
		method := "GET"
		if st == 201 {
			method = "POST"
		}
		t := base.Add(-time.Duration(n*7) * time.Second)
		row := dataTableLogRow{
			id:     n,
			time:   t.Format("15:04:05"),
			method: method,
			path:   paths[(n*3)%5],
			status: st,
			ms:     (n*37)%180 + 12,
		}
		out = append(out, ui.DataTableStreamRow[dataTableLogRow]{
			ID:  fmt.Sprintf("log-%d", n),
			Row: row,
		})
	}
	return out
}

type dataTableLog struct {
	last  int
	more  string
	delta []ui.DataTableStreamRow[dataTableLogRow]
}

func (l *dataTableLog) handle(e *Event) {
	if e.Name == "more" && l.last < 70 {
		to := min(l.last+20, 70)
		l.delta = dataTableLogRows(l.last+1, to)
		l.last = to
		if to == 70 {
			l.more = "end"
		} else {
			l.more = "ready"
		}
	}
}

templ (l *dataTableLog) view() {
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableLogRow]{
			ID:          "log",
			Label:       "Requests to the server",
			Stream:      true,
			StreamRows:  l.delta,
			Size:        "sm",
			ScrollClass: "max-h-80",
			More:        l.more,
			OnMore:      moja.Post("more"),
			Columns: []ui.DataTableCol[dataTableLogRow]{
				{Label: "Path", Mobile: "title", Class: "font-mono text-xs", Cell: func(r dataTableLogRow) templ.Component { return dataTableText(r.method + " " + r.path) }},
				{Label: "Time", Class: "tabular-nums", Cell: func(r dataTableLogRow) templ.Component { return dataTableText(r.time) }},
				{Label: "Status", Cell: func(r dataTableLogRow) templ.Component { return dataTableLogBadge(r.status) }},
				{Label: "Milliseconds", Align: "end", Cell: func(r dataTableLogRow) templ.Component { return dataTableText(strconv.Itoa(r.ms)) }},
			},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableLogRow struct {
	id     int
	time   string
	method string
	path   string
	status int
	ms     int
}

templ dataTableLogBadge(status int) {
	{{
		variant := "secondary"
		if status >= 500 {
			variant = "destructive-soft"
		} else if status >= 400 {
			variant = "warning"
		}
	}}
	@ui.Badge(ui.BadgeProps{Variant: variant}) {
		{ strconv.Itoa(status) }
	}
}
```

### Ten thousand rows

Only the rows near the view are in the page. Scroll, sort, choose, or move a parcel to another place.

```elixir
defmodule MyAppWeb.DataTableParcels do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  @count 10_000

  # The server keeps the order of the keys. A row is read when its window is shown, as from
  # a database.
  def mount(socket) do
    query =
      TableQuery.new(window: 40, sort_keys: ~w(number weight), unsort: true)

    {:ok, assign(socket, table: query, ids: Enum.to_list(1..@count))}
  end

  def handle_event("window", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.window(&1, params))}

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("select", params, %{assigns: %{ids: ids}} = socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params, ids))}

  def handle_event("order", params, socket),
    do: {:noreply, update(socket, :ids, &TableQuery.reorder(&1, params, key: fn id -> id end))}

  def handle_event("go", _params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.window(&1, %{"first" => 4999}))}

  defp page(query, ids) do
    info = TableQuery.page_info(query, length(ids))
    value = if query.sort_by == "weight", do: &weight/1, else: & &1

    query
    |> TableQuery.order(ids, value)
    |> Enum.slice(info.offset, info.page_size)
    |> Enum.map(&parcel/1)
  end

  defp parcel(id) do
    %{
      id: id,
      number: "P-#{String.pad_leading(to_string(id), 5, "0")}",
      town: Enum.at(~w(Arusha Dodoma Iringa Mbeya Morogoro Moshi Mwanza Tanga), rem(id * 5, 8)),
      weight: weight(id),
      sent: rem(id * 7, 5) > 1
    }
  end

  defp weight(id), do: rem(id * 7919, 295) / 10 + 0.5

  def render(assigns) do
    assigns = assign(assigns, :rows, page(assigns.table, assigns.ids))

    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="parcels"
        label="Parcels"
        rows={@rows}
        total={length(@ids)}
        query={@table}
        scroll_class="h-96"
        on_window="window"
        on_order="order"
        on_sort="sort"
        on_select="select"
        target={@myself}
      >
        <:toolbar>
          <.button id="parcels-go" variant="outline" size="sm" phx-click="go" phx-target={@myself}>
            Go to row 5000
          </.button>
        </:toolbar>
        <:col :let={p} label="Parcel" sort_key="number">
          <span class="tabular-nums">{p.number}</span>
        </:col>
        <:col :let={p} label="Town" width={160}>{p.town}</:col>
        <:col :let={p} label="Status" width={140}>
          <.badge variant={if p.sent, do: "outline", else: "secondary"}>
            {if p.sent, do: "On its way", else: "Waiting"}
          </.badge>
        </:col>
        <:col :let={p} label="Weight" sort_key="weight" align="end">
          {"#{p.weight} kg"}
        </:col>
      </.data_table>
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableParcels() Example {
	ids := make([]int, 10_000)
	for i := range ids {
		ids[i] = i + 1
	}
	return &dataTableParcels{
		table: moja.NewTableQuery(moja.TableQueryOptions{
			Window:   40,
			SortKeys: []string{"number", "weight"},
			Unsort:   true,
		}),
		ids: ids,
	}
}

type dataTableParcels struct {
	table moja.TableQuery
	ids   []int
}

func (p *dataTableParcels) handle(e *Event) {
	switch e.Name {
	case "window":
		p.table = p.table.Window(e.Form)
	case "sort":
		p.table = p.table.Sort(e.Form)
	case "select":
		p.table = p.table.SelectWithKeys(e.Form, func() []string {
			out := make([]string, len(p.ids))
			for i, id := range p.ids {
				out[i] = strconv.Itoa(id)
			}
			return out
		})
	case "order":
		p.ids = moja.TableReorder(p.ids, e.Form, moja.ReorderOptions[int]{
			Key: strconv.Itoa,
		})
	case "go":
		p.table = p.table.ScrollTo(4999)
	}
}

func (p *dataTableParcels) pageRows() []dataTableParcel {
	info := p.table.PageInfo(len(p.ids))
	val := func(id int) any { return id }
	if p.table.SortBy == "weight" {
		val = func(id int) any { return dataTableParcelWeight(id) }
	}
	ordered := moja.TableOrder(p.table, p.ids, val)
	if info.Offset >= len(ordered) {
		return nil
	}
	end := min(info.Offset+info.PageSize, len(ordered))
	slice := ordered[info.Offset:end]
	out := make([]dataTableParcel, len(slice))
	for i, id := range slice {
		out[i] = dataTableMakeParcel(id)
	}
	return out
}

templ (p *dataTableParcels) view() {
	{{
		rows := p.pageRows()
		q := p.table
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableParcel]{
			ID:          "parcels",
			Label:       "Parcels",
			Rows:        rows,
			Total:       new(len(p.ids)),
			Query:       &q,
			RowKey:      func(r dataTableParcel) string { return strconv.Itoa(r.id) },
			ScrollClass: "h-96",
			OnWindow:    moja.Post("window"),
			OnOrder:     moja.Post("order"),
			OnSort:      moja.Post("sort"),
			OnSelect:    moja.Post("select"),
			Toolbar:     dataTableParcelsToolbar(),
			Columns: []ui.DataTableCol[dataTableParcel]{
				{Label: "Parcel", SortKey: "number", Cell: func(r dataTableParcel) templ.Component { return dataTableParcelNum(r.number) }},
				{Label: "Town", Width: 160, Cell: func(r dataTableParcel) templ.Component { return dataTableText(r.town) }},
				{Label: "Status", Width: 140, Cell: func(r dataTableParcel) templ.Component { return dataTableParcelStatus(r.sent) }},
				{Label: "Weight", SortKey: "weight", Align: "end", Cell: func(r dataTableParcel) templ.Component { return dataTableText(fmt.Sprintf("%.1f kg", r.weight)) }},
			},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableParcel struct {
	id     int
	number string
	town   string
	weight float64
	sent   bool
}

func dataTableParcelWeight(id int) float64 {
	return float64((id*7919)%295)/10.0 + 0.5
}

func dataTableMakeParcel(id int) dataTableParcel {
	towns := []string{"Arusha", "Dodoma", "Iringa", "Mbeya", "Morogoro", "Moshi", "Mwanza", "Tanga"}
	return dataTableParcel{
		id:     id,
		number: fmt.Sprintf("P-%05d", id),
		town:   towns[(id*5)%8],
		weight: dataTableParcelWeight(id),
		sent:   (id*7)%5 > 1,
	}
}

templ dataTableParcelsToolbar() {
	@ui.Button(ui.ButtonProps{
		ID:      "parcels-go",
		Variant: "outline",
		Size:    "sm",
		Attrs:   moja.OnClick(moja.Post("go")),
	}) {
		Go to row 5000
	}
}

templ dataTableParcelNum(num string) {
	<span class="tabular-nums">{ num }</span>
}

templ dataTableParcelStatus(sent bool) {
	if sent {
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			On its way
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Waiting
		}
	}
}
```

### An Excel or CSV file

The file has the rows that the filters show, on every page, or only the chosen ones. The columns are those of the view.

```elixir
defmodule MyAppWeb.DataTableExport do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.{TableExport, TableQuery}

  @customers ~w(Amina Baraka Chausiku Daudi Eshe Faraji Goma Hadija)

  def mount(socket) do
    table =
      TableQuery.new(page_size: 6, sort_by: "date", sort_dir: "desc", sort_keys: ~w(date amount))

    {:ok, assign(socket, table: table, invoices: invoices())}
  end

  def handle_event("export", params, socket) do
    %{table: table, invoices: invoices} = socket.assigns
    rows = TableExport.rows(invoices, table, params, columns())
    columns = TableExport.columns(columns(), table)
    {:noreply, TableExport.push(socket, params, rows, columns, name: "invoices")}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  def handle_event("select", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params))}

  def handle_event("filter", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.filter(&1, params))}

  def handle_event("view", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.view(&1, params))}

  # What stands in the file: the plain number and the date, where the page shows "TZS" and a badge.
  defp columns do
    [
      %{key: "number", label: "Invoice"},
      %{key: "customer", label: "Customer"},
      %{key: "date", label: "Date"},
      %{key: "paid", label: "Status", value: &status(&1.paid)},
      %{key: "amount", label: "Amount"}
    ]
  end

  defp invoices do
    for n <- 1..32 do
      %{
        id: n,
        number: "INV-#{1000 + n}",
        customer: Enum.at(@customers, rem(n * 3, 8)),
        date: Date.add(~D[2026-11-01], n),
        paid: rem(n * 7, 4) != 0,
        amount: rem(n * 7919, 90) * 2_500 + 15_000
      }
    end
  end

  defp status(true), do: "Paid"
  defp status(false), do: "Waiting"

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} class="min-h-110 w-full p-6">
      <.data_table
        id="invoices-file"
        label="Invoices"
        rows={@invoices}
        query={@table}
        on_export="export"
        on_view="view"
        on_filter="filter"
        on_sort="sort"
        on_page="page"
        on_select="select"
        target={@myself}
      >
        <:col :let={i} label="Invoice" key="number" always>{i.number}</:col>
        <:col :let={i} label="Customer" key="customer" filter="text">
          {i.customer}
        </:col>
        <:col :let={i} label="Date" sort_key="date">
          <span class="tabular-nums">{Date.to_iso8601(i.date)}</span>
        </:col>
        <:col :let={i} label="Status" key="paid">
          <.badge variant={if i.paid, do: "outline", else: "secondary"}>{status(i.paid)}</.badge>
        </:col>
        <:col :let={i} label="Amount" sort_key="amount" align="end">
          {money(i.amount)}
        </:col>
      </.data_table>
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
	"strconv"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableExport() Example {
	return &dataTableExport{
		table: moja.NewTableQuery(moja.TableQueryOptions{
			PageSize: 6,
			SortBy:   "date",
			SortDir:  "desc",
			SortKeys: []string{"date", "amount"},
		}),
		invoices: dataTableExportInvoices(),
	}
}

func dataTableExportInvoices() []dataTableExportInvoice {
	customers := []string{"Amina", "Baraka", "Chausiku", "Daudi", "Eshe", "Faraji", "Goma", "Hadija"}
	base := time.Date(2026, 11, 1, 0, 0, 0, 0, time.UTC)
	out := make([]dataTableExportInvoice, 32)
	for n := 1; n <= 32; n++ {
		out[n-1] = dataTableExportInvoice{
			id:       n,
			number:   fmt.Sprintf("INV-%d", 1000+n),
			customer: customers[(n*3)%8],
			date:     base.AddDate(0, 0, n),
			paid:     (n*7)%4 != 0,
			amount:   ((n*7919)%90)*2_500 + 15_000,
		}
	}
	return out
}

type dataTableExport struct {
	table    moja.TableQuery
	invoices []dataTableExportInvoice
}

func (x *dataTableExport) exportCols(ctx context.Context) []moja.ExportColumn[dataTableExportInvoice] {
	return []moja.ExportColumn[dataTableExportInvoice]{
		{Key: "number", Label: "Invoice", Value: func(i dataTableExportInvoice) any { return i.number }},
		{Key: "customer", Label: "Customer", Value: func(i dataTableExportInvoice) any { return i.customer }},
		{Key: "date", Label: "Date", Value: func(i dataTableExportInvoice) any { return i.date }},
		{Key: "paid", Label: "Status", Value: func(i dataTableExportInvoice) any {
			if i.paid {
				return "Paid"
			}
			return "Waiting"
		}},
		{Key: "amount", Label: "Amount", Value: func(i dataTableExportInvoice) any { return i.amount }},
	}
}

func (x *dataTableExport) handle(e *Event) {
	switch e.Name {
	case "export":
		cols := x.exportCols(e.ctx)
		rows := moja.TableExportRows(x.invoices, x.table, e.Form, cols, moja.ExportRowsOptions[dataTableExportInvoice]{
			RowKey: func(i dataTableExportInvoice) string { return strconv.Itoa(i.id) },
		})
		visCols := moja.TableExportColumns(cols, x.table)
		if js, err := moja.TableExportPush(e.Form, rows, visCols, moja.ExportPushOptions{Name: "invoices"}); err == nil {
			e.then(js)
		}
	case "sort":
		x.table = x.table.Sort(e.Form)
	case "page":
		x.table = x.table.Paginate(e.Form)
	case "select":
		x.table = x.table.Select(e.Form)
	case "filter":
		x.table = x.table.Filter(e.Form)
	case "view":
		x.table = x.table.View(e.Form)
	}
}

templ (x *dataTableExport) view() {
	{{ q := x.table }}
	<div id="example" class="min-h-110 w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableExportInvoice]{
			ID:       "invoices-file",
			Label:    "Invoices",
			Rows:     x.invoices,
			Query:    &q,
			RowKey:   func(i dataTableExportInvoice) string { return strconv.Itoa(i.id) },
			OnExport: moja.Post("export"),
			OnView:   moja.Post("view"),
			OnFilter: moja.Post("filter"),
			OnSort:   moja.Post("sort"),
			OnPage:   moja.Post("page"),
			OnSelect: moja.Post("select"),
			Columns: []ui.DataTableCol[dataTableExportInvoice]{
				{Label: "Invoice", Key: "number", Always: true, Field: func(i dataTableExportInvoice) any { return i.number }, Cell: func(i dataTableExportInvoice) templ.Component { return dataTableText(i.number) }},
				{Label: "Customer", Key: "customer", FilterText: true, Field: func(i dataTableExportInvoice) any { return i.customer }, Cell: func(i dataTableExportInvoice) templ.Component { return dataTableText(i.customer) }},
				{Label: "Date", SortKey: "date", Field: func(i dataTableExportInvoice) any { return i.date }, Cell: func(i dataTableExportInvoice) templ.Component { return dataTableExportDate(i.date) }},
				{Label: "Status", Key: "paid", Cell: func(i dataTableExportInvoice) templ.Component { return dataTableExportStatus(i.paid) }},
				{Label: "Amount", SortKey: "amount", Field: func(i dataTableExportInvoice) any { return i.amount }, Align: "end", Cell: func(i dataTableExportInvoice) templ.Component { return dataTableText(dataTableMoney(i.amount)) }},
			},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableExportInvoice struct {
	id       int
	number   string
	customer string
	date     time.Time
	paid     bool
	amount   int
}

templ dataTableExportDate(d time.Time) {
	<span class="tabular-nums">{ d.Format("2006-01-02") }</span>
}

templ dataTableExportStatus(paid bool) {
	if paid {
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			Paid
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Waiting
		}
	}
}
```

### Rows and columns in your own order

Drag a grip, or press Space on it and use the arrow keys. The order that is already packed stays first: the server refuses another one.

```elixir
defmodule MyAppWeb.DataTableOrder do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket) do
    query = TableQuery.new(sort_keys: ~w(customer items), unsort: true)
    {:ok, assign(socket, table: query, orders: orders(), refused: false)}
  end

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  # The "Table view" button and the grips of the headings send the same event.
  def handle_event("view", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.view(&1, params))}

  def handle_event("order", params, socket) do
    orders = TableQuery.reorder(socket.assigns.orders, params)

    if hd(orders).packed,
      do: {:noreply, assign(socket, orders: orders, refused: false)},
      else: {:noreply, assign(socket, refused: true)}
  end

  defp orders do
    [
      %{id: 1, customer: "Amina Juma", town: "Arusha", items: 4, packed: true},
      %{id: 2, customer: "Baraka Mushi", town: "Moshi", items: 12, packed: false},
      %{id: 3, customer: "Neema Komba", town: "Dodoma", items: 1, packed: false},
      %{id: 4, customer: "Juma Said", town: "Tanga", items: 7, packed: false},
      %{id: 5, customer: "Rehema Ali", town: "Mbeya", items: 3, packed: false}
    ]
  end

  def render(assigns) do
    ~H"""
    <div id={@id} class="flex w-full flex-col gap-3 p-6">
      <.data_table
        id="orders"
        label="Orders to pack"
        rows={@orders}
        query={@table}
        columns_movable
        resizable
        on_order="order"
        on_view="view"
        on_sort="sort"
        target={@myself}
      >
        <:col :let={o} label="Customer" sort_key="customer">
          {o.customer}
        </:col>
        <:col :let={o} label="Town" key="town">{o.town}</:col>
        <:col :let={o} label="Status" key="status">
          <.badge variant={if o.packed, do: "outline", else: "secondary"}>
            {if o.packed, do: "Packed", else: "Waiting"}
          </.badge>
        </:col>
        <:col :let={o} label="Items" sort_key="items" align="end">
          {o.items}
        </:col>
      </.data_table>
      <p id="orders-refused" role="status" class="min-h-5 text-sm text-destructive">
        {if @refused, do: "The packed order stays first."}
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
	"strconv"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableOrder() Example {
	return &dataTableOrderEx{
		table: moja.NewTableQuery(moja.TableQueryOptions{SortKeys: []string{"customer", "items"}, Unsort: true}),
		orders: []dataTablePackOrder{
			{id: 1, customer: "Amina Juma", town: "Arusha", items: 4, packed: true},
			{id: 2, customer: "Baraka Mushi", town: "Moshi", items: 12, packed: false},
			{id: 3, customer: "Neema Komba", town: "Dodoma", items: 1, packed: false},
			{id: 4, customer: "Juma Said", town: "Tanga", items: 7, packed: false},
			{id: 5, customer: "Rehema Ali", town: "Mbeya", items: 3, packed: false},
		},
	}
}

type dataTablePackOrder struct {
	id       int
	customer string
	town     string
	items    int
	packed   bool
}

type dataTableOrderEx struct {
	table   moja.TableQuery
	orders  []dataTablePackOrder
	refused bool
}

func (o *dataTableOrderEx) handle(e *Event) {
	switch e.Name {
	case "sort":
		o.table = o.table.Sort(e.Form)
	case "view":
		o.table = o.table.View(e.Form)
	case "order":
		next := moja.TableReorder(o.orders, e.Form, moja.ReorderOptions[dataTablePackOrder]{
			Key: func(p dataTablePackOrder) string { return strconv.Itoa(p.id) },
		})
		if len(next) > 0 && next[0].packed {
			o.orders = next
			o.refused = false
		} else {
			o.refused = true
		}
	}
}

templ (o *dataTableOrderEx) view() {
	{{ q := o.table }}
	<div id="example" class="flex w-full flex-col gap-3 p-6">
		@ui.DataTable(ui.DataTableProps[dataTablePackOrder]{
			ID:             "orders",
			Label:          "Orders to pack",
			Rows:           o.orders,
			Query:          &q,
			RowKey:         func(p dataTablePackOrder) string { return strconv.Itoa(p.id) },
			ColumnsMovable: true,
			Resizable:      true,
			OnOrder:        moja.Post("order"),
			OnView:         moja.Post("view"),
			OnSort:         moja.Post("sort"),
			Columns: []ui.DataTableCol[dataTablePackOrder]{
				{Label: "Customer", SortKey: "customer", Field: func(p dataTablePackOrder) any { return p.customer }, Cell: func(p dataTablePackOrder) templ.Component { return dataTableText(p.customer) }},
				{Label: "Town", Key: "town", Cell: func(p dataTablePackOrder) templ.Component { return dataTableText(p.town) }},
				{Label: "Status", Key: "status", Cell: func(p dataTablePackOrder) templ.Component { return dataTablePackBadge(p.packed) }},
				{Label: "Items", SortKey: "items", Field: func(p dataTablePackOrder) any { return p.items }, Align: "end", Cell: func(p dataTablePackOrder) templ.Component { return dataTableText(strconv.Itoa(p.items)) }},
			},
		})
		<p id="orders-refused" role="status" class="min-h-5 text-sm text-destructive">
			if o.refused {
				The packed order stays first.
			}
		</p>
	</div>
}

templ dataTableText(s string) {
	{ s }
}

templ dataTablePackBadge(packed bool) {
	if packed {
		@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
			Packed
		}
	} else {
		@ui.Badge(ui.BadgeProps{Variant: "secondary"}) {
			Waiting
		}
	}
}
```

### A tree in another order

A task takes the ones under it along, and stays under its own parent.

```elixir
defmodule MyAppWeb.DataTableOrderTree do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable

  alias MojaUI.TableQuery

  def mount(socket),
    do: {:ok, assign(socket, table: TableQuery.new(branches: ["build"]), tasks: tasks())}

  def handle_event("branch", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.toggle_branch(&1, params))}

  def handle_event("order", params, socket),
    do: {:noreply, update(socket, :tasks, &TableQuery.reorder(&1, params, children: :tasks))}

  defp tasks do
    [
      task("prepare", "Prepare", "Amina", [
        task("measure", "Measure the plot", "Amina"),
        task("permit", "Get the permit", "Baraka")
      ]),
      task("build", "Build", "Baraka", [
        task("base", "Lay the base", "Juma"),
        task("walls", "Walls", "Juma"),
        task("roof", "Roof", "Baraka")
      ]),
      task("open", "Open the shop", "Neema")
    ]
  end

  defp task(id, name, who, tasks \\ []), do: %{id: id, name: name, who: who, tasks: tasks}

  def render(assigns) do
    ~H"""
    <div id={@id} class="w-full p-6">
      <.data_table
        id="tasks"
        label="Plan"
        rows={@tasks}
        query={@table}
        children={:tasks}
        on_branch="branch"
        on_order="order"
        target={@myself}
      >
        <:col :let={t} label="Task">{t.name}</:col>
        <:col :let={t} label="Who">{t.who}</:col>
      </.data_table>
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

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDataTableOrderTree() Example {
	return &dataTableOrderTree{
		table: moja.NewTableQuery(moja.TableQueryOptions{OpenBranches: []string{"build"}}),
	}
}

type dataTableOrderTree struct {
	table moja.TableQuery
	tasks []dataTableTreeTask
}

func (t *dataTableOrderTree) list(ctx context.Context) []dataTableTreeTask {
	if t.tasks != nil {
		return t.tasks
	}
	return []dataTableTreeTask{
		{
			id: "prepare", name: "Prepare", who: "Amina",
			tasks: []dataTableTreeTask{
				{id: "measure", name: "Measure the plot", who: "Amina"},
				{id: "permit", name: "Get the permit", who: "Baraka"},
			},
		},
		{
			id: "build", name: "Build", who: "Baraka",
			tasks: []dataTableTreeTask{
				{id: "base", name: "Lay the base", who: "Juma"},
				{id: "walls", name: "Walls", who: "Juma"},
				{id: "roof", name: "Roof", who: "Baraka"},
			},
		},
		{id: "open", name: "Open the shop", who: "Neema"},
	}
}

func (t *dataTableOrderTree) handle(e *Event) {
	if t.tasks == nil {
		t.tasks = t.list(e.ctx)
	}
	switch e.Name {
	case "branch":
		t.table = t.table.ToggleBranch(e.Form)
	case "order":
		t.tasks = moja.TableReorder(t.tasks, e.Form, moja.ReorderOptions[dataTableTreeTask]{
			Key:         func(x dataTableTreeTask) string { return x.id },
			Children:    func(x dataTableTreeTask) []dataTableTreeTask { return x.tasks },
			SetChildren: func(x dataTableTreeTask, kids []dataTableTreeTask) dataTableTreeTask { x.tasks = kids; return x },
		})
	}
}

templ (t *dataTableOrderTree) view() {
	{{
		rows := t.list(ctx)
		q := t.table
	}}
	<div id="example" class="w-full p-6">
		@ui.DataTable(ui.DataTableProps[dataTableTreeTask]{
			ID:       "tasks",
			Label:    "Plan",
			Rows:     rows,
			Query:    &q,
			RowKey:   func(x dataTableTreeTask) string { return x.id },
			Children: func(x dataTableTreeTask) []dataTableTreeTask { return x.tasks },
			OnBranch: moja.Post("branch"),
			OnOrder:  moja.Post("order"),
			Columns: []ui.DataTableCol[dataTableTreeTask]{
				{Label: "Task", Cell: func(x dataTableTreeTask) templ.Component { return dataTableText(x.name) }},
				{Label: "Who", Cell: func(x dataTableTreeTask) templ.Component { return dataTableText(x.who) }},
			},
		})
	</div>
}

templ dataTableText(s string) {
	{ s }
}

type dataTableTreeTask struct {
	id    string
	name  string
	who   string
	tasks []dataTableTreeTask
}
```

### Right to left

Columns run from the right.

```elixir
defmodule MyAppWeb.DataTableRtl do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DataTable

  defp members do
    [
      %{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
      %{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
      %{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
      %{id: 4, name: "Juma Salim", role: "owner", paid: 980_500}
    ]
  end

  defp role("owner"), do: "Owner"
  defp role("admin"), do: "Admin"
  defp role("agent"), do: "Agent"

  defp money(amount),
    do: "TZS " <> (amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ","))

  def render(assigns) do
    ~H"""
    <div id={@id} dir="rtl" class="grid w-full gap-4 p-6">
      <.data_table id="data-table-rtl" label="Team" rows={members()}>
        <:col :let={m} label="Name" class="font-medium">{m.name}</:col>
        <:col :let={m} label="Role">{role(m.role)}</:col>
        <:col :let={m} label="Paid" align="end">{money(m.paid)}</:col>
      </.data_table>
    </div>
    """
  end
end
```

```templ
package main

import (
	"context"
	"strconv"
	"strings"

	"github.com/algolab-cloud/mojaui/go/ui"
)

// --- rtl ---
templ dataTableRTL() {
	<div id="example" dir="rtl" class="grid w-full gap-4 p-6">
		@ui.DataTable(ui.DataTableProps[dataTableMember]{
			ID:     "data-table-rtl",
			Label:  "Team",
			Rows:   dataTableMembers(),
			RowKey: func(m dataTableMember) string { return strconv.Itoa(m.id) },
			Columns: []ui.DataTableCol[dataTableMember]{
				{Label: "Name", Class: "font-medium", Cell: func(m dataTableMember) templ.Component { return dataTableText(m.name) }},
				{Label: "Role", Cell: func(m dataTableMember) templ.Component { return dataTableText(dataTableRoleLabel(ctx, m.role)) }},
				{Label: "Paid", Align: "end", Cell: func(m dataTableMember) templ.Component { return dataTableText(dataTableMoney(m.paid)) }},
			},
		})
	</div>
}

func dataTableGroupedInt(n int) string {
	s := strconv.Itoa(n)
	from := 0
	if strings.HasPrefix(s, "-") {
		from = 1
	}
	for at := len(s) - 3; at > from; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dataTableMoney(amount int) string {
	return "TZS " + dataTableGroupedInt(amount)
}

templ dataTableText(s string) {
	{ s }
}

type dataTableMember struct {
	id   int
	name string
	role string
	paid int
}

func dataTableMembers() []dataTableMember {
	return []dataTableMember{
		{id: 1, name: "Amina Juma", role: "admin", paid: 45_000},
		{id: 2, name: "Baraka Mushi", role: "agent", paid: 120_000},
		{id: 3, name: "Neema Kileo", role: "agent", paid: 0},
		{id: 4, name: "Juma Salim", role: "owner", paid: 980_500},
	}
}

func dataTableRoleLabel(ctx context.Context, role string) string {
	switch role {
	case "owner":
		return "Owner"
	case "admin":
		return "Admin"
	default:
		return "Agent"
	}
}
```

## About

The server owns the sort, the page and the selection in one
`MojaUI.TableQuery`, and the headers, checkboxes and pager send events that it
answers. That needs no JavaScript; typing in a cell, dragging a row or a column, the
"Table view" button and loading on scroll bring one hook of the table's own:

    <.data_table id="invoices" label="Invoices" rows={@invoices} query={@query}
      on_sort="sort" on_page="page" on_select="select">
      <:col :let={i} label="Invoice" sort_key="number">{i.number}</:col>
      <:col :let={i} label="Amount" sort_key="amount" align="end">{i.amount}</:col>
      <:bulk><.button size="sm" phx-click="archive">Archive</.button></:bulk>
      <:empty title="No invoices yet" />
    </.data_table>

    def handle_event("sort", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.sort(&1, params))}

    def handle_event("page", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.paginate(&1, params))}

    def handle_event("select", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.select(&1, params))}

    # `keep` first, always: see "Selection"
    def handle_event("archive", _params, socket) do
      %{query: query, invoices: invoices} = socket.assigns
      query = MojaUI.TableQuery.keep(query, Enum.map(invoices, & &1.id))
      archive(MojaUI.TableQuery.selected(query))
      …
    end

### Rows

Give every row in a list and the table sorts and pages them. For a long list
give one page, already sorted, with `total`: see `MojaUI.TableQuery.page_info/2`.
Without `query` the table is a plain one: the rows as they are, with no sorting,
selection or pager.

Extra attributes on a row, such as an open row or a status, come from
`row_attrs`, a function from a row to a map: `&%{"data-open": &1.open}`. A
`class` in it is merged. `row_id` gives a row's DOM id and defaults to one made
from its key.

### Opening a row

With `row_link`, a function from a row to a path, the title cell holds a link to
it. With `row_click`, a function from a row to a `%JS{}`, it holds a button.
Both are real controls: `Tab` reaches them and `Enter` runs them, in the card
layout too. A click on any other cell of the row does the same, once. A row for
which the function gives `nil` does not open. Pass one of the two, not both.

Keep the title column to text: a control inside it would sit inside the link.
Put the controls of a row in `:action`, where a click never opens the row. In
any other column a control without a `phx-click` of its own opens the row too,
and so does selecting text with the pointer.

### Rows from a stream

`rows` may be a LiveView stream (`phx-update="stream"`), for a list that is
inserted and removed one row at a time. A stream cannot be read by the table,
so what needs the rows does not work with it, and these raise `ArgumentError`:

  * `on_select`, for the selection, and `row_id`, because a row's id is the
    stream's.
  * `query` without `total`, because the table would have to sort and page the
    rows. With `total` the host sorts, pages and resets the stream, and
    the headers and the pager only send events.

The empty state still shows: its row is hidden by CSS while any row is there.
`loading` and `error` hide the stream's rows. A stream row is rendered when it
is inserted, so `row_attrs`, `row_click` and `row_link` do not see a later change
of your assigns: insert the row again with `stream_insert/3`.

### Sort and page in the URL

With `patch`, a function from a query to a path, the headers and the pager are
links in place of buttons, and `on_sort` and `on_page` are not used:

    patch={&("/invoices?" <> URI.encode_query(MojaUI.TableQuery.to_params(&1)))}

### Selection

`on_select` adds a checkbox to every row and one to the header for the rows of
the page. The selection holds across pages. While something is selected, a bar
with the count, the `:bulk` actions and "Clear selection" stays at the bottom
of the table. A selected row has `data-state="selected"`, and the checkbox says
so to a screen reader; the row has no `aria-selected`, which belongs to a grid.

The selection can hold a row that is gone, deleted or filtered out. With every
row in `rows`, the bar leaves those out, but `selected/1` in your event handler
does not: without `MojaUI.TableQuery.keep/2` the bar says 1 row and the action
takes 2. With `total` the table sees one page only, so the bar counts them too.
There, call `keep/2` each time the rows load, with the selected keys that the
list still holds: see "Rows that are gone" in `MojaUI.TableQuery`.

The bar goes away with the selection, and the focus with it. An action that
clears the selection moves the focus, for example to the box in the header:

    phx-click={JS.push("archive") |> JS.focus(to: "#invoices-select-all")}

### A detail under a row

`:detail` adds a button to every row that opens a line under it, for what the
columns have no room for. The server keeps what is open in the same query:

    <.data_table … on_expand="expand">
      <:detail :let={order}>{order.note}</:detail>
    </.data_table>

    def handle_event("expand", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.expand(&1, params))}

Only an open detail is rendered. A row of a stream cannot have one.

### Groups

`group_by` puts the rows under a row for each group, with the number of its rows,
and `subtotal` on a column gives that row a cell, from the rows of the group:

    <.data_table … group_by={:region} on_group="group">
      <:group :let={g}>{region_name(g.key)}</:group>
      <:col :let={s} label="Income" subtotal={&sum_of_income/1}>{s.income}</:col>
    </.data_table>

    def handle_event("group", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.toggle_group(&1, params))}

With `on_group` a group closes and keeps its row, its count and its sums. The groups
stand in the order in which they first appear in `rows`; a sort orders the rows
inside each. A page counts rows, open or not, and a group that goes on has its row on
the next page again. The box of a group chooses all its rows, also those on another
page. With `group_sticky` and `scroll_class` its row stays under the heading.

With `total` the table sees one page, so it can neither count nor add up a group:
give `group_count`, and a `subtotal` that takes the group's key as a second argument.

### Rows under rows

`children` names the rows under a row, to any depth, in the same columns. `rows` are
then the top ones, and a page counts those:

    <.data_table … rows={@tasks} children={:tasks} on_branch="branch">

    def handle_event("branch", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.toggle_branch(&1, params))}

The button in the first heading opens or closes every branch. A sort orders each
level by itself. A filter looks at the top rows only.

With `on_select` a row with rows under it chooses them all, and is mixed when only
some are chosen. The selection holds the rows at the ends, and never a row that only
stands for others: read a chosen parent from its children.

### Pinned rows

`row_pinned`, a function from a row to `"top"` or `"bottom"`, keeps rows above or
below the others on every page; with `scroll_class` they stay in view. For a person's
own choice put a button in `:action` and answer it with `MojaUI.TableQuery.pin/2`.
The pager counts the others, and says how many are pinned.

### What a person chooses to see

`on_view` adds a "Table view" button at the end of the toolbar: which columns show and
in what order, the height of the rows, lines and stripes. A column needs a `key` (or a
`sort_key`), and `always` keeps one that must not go:

    def handle_event("view", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.view(&1, params))}

What was chosen comes before the attributes of the table. It is in
`MojaUI.TableQuery.to_params/1`, so a link holds it: answer with `push_patch/2` to
put it in the address.

With `resizable` the edge of a heading drags, and takes the arrow keys. `Enter` or a
double click fits the column to its content. The widths hold over a patch, and with
`on_view` the server keeps them. The last column takes the space that is left.

### Filters

`on_filter` adds a row of fields under the headings, for each column with a `filter`:
`"text"`, or a list of options. The table filters the rows it was given; with `total`
read `query.filters` in your database query. `:filters` is a place above the table
for filters of another kind.

    def handle_event("filter", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.filter(&1, params))}

In a bulk action cut the selection to what the person saw, with
`MojaUI.TableQuery.matching/3` before `MojaUI.TableQuery.keep/2`.

### Typing in a cell

A column with `editable` and a `key` turns its cells into fields: `"text"`,
`"number"`, `"select"` with `options`, or `"switch"`. A cell shows its content until it
is pressed. The server checks each value and keeps it as a draft, or refuses it with a
message; the refused text stays in its field.

    <.data_table … on_edit="edit" on_save="save" on_discard="discard">
      <:col :let={g} label="In stock" key="stock" editable="number">{g.stock}</:col>
    </.data_table>

`MojaUI.TableQuery.edit/3` answers `on_edit`, and shows how to save. The row given to
the columns has its drafts in it, so a badge beside the field follows. The rows are
sorted by what is stored, so a row does not jump while it is typed in. While
something is not saved the row has a line at its start, and with `on_save` a bar offers
"Save" and "Discard". "Save" waits until no value is refused.

To store each value at once, leave out `on_save` and store it in the function you give
to `edit/3`. A row of a stream cannot be edited: the table draws it only once.

### More rows on scroll

`more="ready"` puts a "Load more" button after the last row, which presses itself when
it comes into view, in a box with `scroll_class` and in the page. Without JavaScript it
is still a button. Set `more` to `"loading"` while you wait, `"end"` when there are no
more and `"error"` when it failed; a screen reader hears each of the three.

    def handle_event("more", _params, socket) do
      rows = next_rows(socket.assigns.last)
      {:noreply, socket |> assign(more: if(rows == [], do: "end", else: "ready")) |> stream(:log, rows)}
    end

### Long lists

`on_window` is for ten thousand rows and more, in a box with `scroll_class`: the page has
only the rows near the view, and the table asks for others while a person scrolls. The
query holds which ones, and an empty space above and below them keeps the scrollbar true:

    TableQuery.new(window: 40)

    <.data_table … query={@query} on_window="window" scroll_class="h-96">

    def handle_event("window", params, socket),
      do: {:noreply, update(socket, :query, &MojaUI.TableQuery.window(&1, params))}

With every row in `rows` the table sorts, filters and cuts them. For a list in a
database give the rows of the window and `total`, with the `offset` and the `page_size`
of `MojaUI.TableQuery.page_info/2`, as for a page.

Grey bars stand where rows are not there yet, and nothing moves when they come. A row
that has the focus and is scrolled away gives it to the box, and takes it back when it
returns. A screen reader hears the number of each row and of them all.

Give each row one line, so that they have one height; the table measures it. The
widths of the columns are those of the first rows: give a `width` to one whose longest
text comes later. The box in the header chooses the whole list, so answer `on_select`
with `MojaUI.TableQuery.select/3`. Groups, `children` and `:detail` do not go with a
window, and a browser draws no more than about 400,000 rows this way.

### A file of the rows

`on_export` adds an "Export" button to the toolbar: Excel or CSV, of all the rows or, while
some are chosen, of those. `MojaUI.TableExport` makes the file and the browser saves it:

    <.data_table id="orders" … query={@query} on_export="export">

    def handle_event("export", params, socket) do
      %{orders: orders, query: query} = socket.assigns
      columns = [%{key: "number", label: "Order"}, %{key: "total", label: "Total"}]
      rows = MojaUI.TableExport.rows(orders, query, params, columns)
      {:noreply, MojaUI.TableExport.push(socket, params, rows, columns, name: "orders")}
    end

You name the columns once more, because a cell on the page is a drawing, a badge or
"12,500 TZS", and the file holds the value: a number that can be added up. The file has the
rows of every page. With `export_formats` the button offers one kind only.

### Another order

`on_order` adds a grip to every row. A person drags it, or presses `Space` and uses the
arrow keys, and letting go sends the event once:

    def handle_event("order", params, socket),
      do: {:noreply, update(socket, :tasks, &MojaUI.TableQuery.reorder(&1, params))}

Give the rows in that order. The row stays where the person left it until the server
answers, and slides back if the answer still has the old order, so a move is refused by
doing nothing. `MojaUI.TableQuery.reorder/3` says what is sent.

A row moves among the rows beside it: under the same parent with `children`, in the same
group with `group_by`, on the same page. While a column is sorted the rows have no order
of their own, and the grips are gone; `TableQuery.new(unsort: true)` lets a third press on
a heading take the sort off.

`columns_movable` adds a grip to every heading. It sends `on_view`, as the "Table view"
button does, so both have one order and one answer. A `pinned` column stays first.

### Looks

`variant="frame"` sets the rows on a raised panel in a muted tray, with the
`:toolbar` above and the pager below. `size="sm"` makes the rows lower, `striped`
shades every second one, and `lines` draws them between the `cells` too, or
not at all (`none`).

With `scroll_class="max-h-96"` the rows scroll under a heading that stays. A
column with `pinned` stays in view while the others scroll sideways. `foot` on a
column is its cell in a last row, for a total; work it out from every row
and not only from the page.

### The four states

The table shows its rows, `loading`, `error` or, with no rows, `:empty`, drawn
with `list_state`. The pager and the bar hide in the last three.

### Narrow screens

Below 640 px each row is a card: the first column is its title (or the column
with `mobile="title"`), every other one is a line with its label, and
`mobile="hidden"` leaves a column out. The sort buttons and the "select all"
box stay above the cards.

## API Reference

### `<.data_table>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` |  |
| `label` (Required) | `string` | `—` | The accessible name of the table. |
| `rows` (Required) | `any` | `—` | A list of every row, or of one page of them with `total`; or a stream. |
| `query` | `any` | `nil` | The sort, the page and the selection, from `MojaUI.TableQuery.new/1`. Without it the table is plain. |
| `total` | `integer` | `nil` | How many rows there are, when `rows` is only one page, already sorted. The selection then needs `MojaUI.TableQuery.keep/2`. |
| `row_key` | `any` | `nil` | A function from a row to its unique key. Defaults to the row's `id`. |
| `row_id` | `any` | `nil` | A function from a row to its DOM id. Defaults to an id made from its key. |
| `row_attrs` | `any` | `nil` | A function from a row to a map of attributes for its `<tr>`. A `class` is merged. |
| `row_click` | `any` | `nil` | A function from a row to a `%JS{}`. The title cell holds a button that runs it, and a click on the other cells runs it too. `nil` for a row that does not open. |
| `row_link` | `any` | `nil` | A function from a row to a path. The title cell holds a link that navigates to it, and a click on the other cells goes there too. `nil` for a row that does not open. |
| `patch` | `any` | `nil` | A function from a query to a path. The headers and the pager become links to it. |
| `on_sort` | `any` | `nil` | Event name or `%JS{}`. Sends `key`. |
| `on_page` | `any` | `nil` | Event name or `%JS{}`. Sends `page`. |
| `on_select` | `any` | `nil` | Event name or `%JS{}`. Sends `id`, `ids` or `none`. Adds the checkboxes. |
| `on_expand` | `any` | `nil` | Event name or `%JS{}` of the button that opens the `:detail` of a row. Sends `id`. |
| `group_by` | `any` | `nil` | A key or a function from a row to its group. The rows stand under a row for each group, in the order in which the groups first appear in `rows`. |
| `on_group` | `any` | `nil` | Event name or `%JS{}` of the button that opens and closes a group. Sends `group` or `all`. |
| `group_count` | `any` | `nil` | A function from a group's key to its number of rows, for a table with `total`. Otherwise the table counts them. |
| `group_sticky` | `boolean` | `false` | With `scroll_class`, the row of a group stays in view while its rows scroll. |
| `children` | `any` | `nil` | A key or a function from a row to the rows under it. `rows` are then the top ones. |
| `on_branch` | `any` | `nil` | Event name or `%JS{}` of the button that opens and closes the rows under a row. Sends `id` or `all`. Without it they always show. |
| `guides` | `boolean` | `true` | Draws a line down each open branch of `children`. |
| `row_pinned` | `any` | `nil` | A function from a row to `"top"`, `"bottom"` or `nil`. A pinned row is on every page, above or below the others. Defaults to the pins of `query`. |
| `on_view` | `any` | `nil` | Event name or `%JS{}`. Adds a "Table view" button: which columns show, their order, the height of the rows, stripes and lines. Answer it with `MojaUI.TableQuery.view/2`. |
| `on_export` | `any` | `nil` | Event name or `%JS{}`. Adds an "Export" button. Sends `table`, `format` (`"xlsx"` or `"csv"`) and `rows` (`"all"` or `"selected"`). Answer it with `MojaUI.TableExport`. |
| `export_formats` | `list` | `["xlsx", "csv"]` | The kinds of file that "Export" offers, in their order. |
| `on_filter` | `any` | `nil` | Event name or `%JS{}` for the row of fields under the headings. Sends `filter`. |
| `on_edit` | `any` | `nil` | Event name or `%JS{}` for the `editable` columns. Sends `id`, `column`, `value` and `was`. |
| `on_save` | `any` | `nil` | Event name or `%JS{}` of "Save" in the bar that shows while a value is not saved. |
| `on_discard` | `any` | `nil` | Event name or `%JS{}` of "Discard" in that bar. |
| `resizable` | `boolean` | `false` | The width of a column changes by dragging the edge of its heading, or with the arrow keys. With `on_view` the server gets the widths too. |
| `on_window` | `any` | `nil` | Event name or `%JS{}` for a long list: only the rows near the view are in the page. Sends `first` and `count`. Needs `scroll_class` and a `query` with a `:window`. |
| `on_order` | `any` | `nil` | Event name or `%JS{}`. Adds a grip to every row, to put it in another place. Sends `item`, `index`, `parent`, `before` and `after`. Answer it with `MojaUI.TableQuery.reorder/3`. |
| `columns_movable` | `boolean` | `false` | Adds a grip to every heading, to put the column in another place. Needs `on_view`. |
| `more` | `nil \| "ready" \| "loading" \| "end" \| "error"` | `nil` | The row after the last one: `ready` asks for more when it comes into view, `loading`, `end` when there are no more, `error` with a button to try again. |
| `on_more` | `any` | `nil` | Event name or `%JS{}` that brings more rows. |
| `variant` | `"default" \| "frame"` | `"default"` | `frame`: the rows on a raised panel in a muted tray. |
| `size` | `"default" \| "sm"` | `"default"` | `sm`: lower rows. |
| `striped` | `boolean` | `false` | Shades every second row. |
| `lines` | `"rows" \| "cells" \| "none"` | `"rows"` | The lines between rows, between rows and columns, or none. |
| `scroll_class` | `any` | `nil` | A height, such as `max-h-96`: the rows scroll in it under a heading that stays. |
| `loading` | `boolean` | `false` | Shows placeholder rows. |
| `error` | `any` | `nil` | A message shown in place of the rows, or `true` for the translated default. |
| `on_retry` | `any` | `nil` | Event name or `%JS{}` of the "Try again" button of `error`. |
| `target` | `any` | `nil` | `phx-target` for every event of the table. |
| `class` | `any` | `nil` |  |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `col` (Required) | `label`, `sort_key`, `field`, `align`, `mobile`, `foot`, `pinned`, `key`, `always`, `subtotal`, `filter`, `editable`, `options`, `width`, `class` | A column. `:let` gives the row. |
| `group` |  | The heading of a group. `:let` gives `%{key:, count:, rows:}`. Defaults to the key as text. |
| `filters` |  | A place between the toolbar and the table for filters of your own. |
| `toolbar` |  | What stands above the table: a title, a search, a button. |
| `detail` |  | The line that opens under a row. `:let` gives the row. Needs `on_expand`. |
| `action` |  | The controls of a row, in a last column. `:let` gives the row. |
| `bulk` |  | The actions on the selected rows. `:let` gives their keys. |
| `empty` | `title`, `description`, `icon` | What to show with no rows. Its content is the action under the text. |

## API Reference (Go)

### `ui.DataTable`

`DataTable[T any](p DataTableProps[T])`

DataTable renders a table with optional sorting, paging, selection, grouping, trees, inline editing, column views, resizing, reordering, export and virtual windowing.

## Keyboard

Pattern: Table

| Key | Action |
| --- | --- |
| `Tab` | Moves between the sort buttons, the checkboxes, the detail buttons, the link or button of the title cell, the controls in the cells and the pager. In a cell that is being typed in, keeps the value and opens the next one |
| `Enter` | On the link or button of the title cell, opens the row |
| `Enter`, `Space` | On a sort button, sorts by the column, then changes the direction |
| `Enter`, `Space` | On a detail button, opens or closes the line under the row |
| `Space` | On a checkbox, selects the row or every row of the page |
| `Enter`, `Space` | On the button of a group or of a row with rows under it, opens or closes them |
| `Enter`, `F2` | On a cell that can be changed, opens it for typing |
| `Enter` | While typing in a cell, keeps the value and closes it |
| `Escape` | While typing in a cell, gives the change up; in "Table view" and "Export", closes it |
| `ArrowLeft`, `ArrowRight` | On the edge of a heading, make the column narrower or wider; with `Shift` in larger steps |
| `Home` | On the edge of a heading, makes the column as narrow as it goes |
| `Space`, `Enter` | On a grip, picks the row or the column up; again, puts it down |
| `ArrowUp`, `ArrowDown` | Moves the held row up or down |
| `ArrowLeft`, `ArrowRight` | Moves the held column sideways |
| `Home`, `End` | Moves what is held to the first or the last place |
| `Escape`, `Tab` | Puts what is held back where it was |
