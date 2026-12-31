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

## Installation

```bash
mix moja_ui.add data_table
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
