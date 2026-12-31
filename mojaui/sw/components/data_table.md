# Data Table

Jedwali lenye kupanga, kuchagua, vitendo kwa safu nyingi na kurasa, linalokuwa kadi kwenye skrini nyembamba.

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

## Usakinishaji

```bash
mix moja_ui.add data_table
```

## Matumizi

```heex
<.data_table id="team" label="Timu" rows={@members}>
  <:col :let={m} label="Jina">{m.name}</:col>
</.data_table>
```

Ongeza `query` pamoja na `on_sort`, `on_page` na `on_select` kwa kupanga, kurasa na kuchagua.

## Muundo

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

## Makundi

```heex
<.data_table id="shops" label="Maduka" rows={@shops} query={@query} group_by={:region} on_group="group">
  <:col :let={s} label="Duka">{s.name}</:col>
  <:col :let={s} label="Oda" align="end" subtotal={fn rows -> Enum.sum(Enum.map(rows, & &1.orders)) end}>{s.orders}</:col>
</.data_table>
```

`on_group` inamruhusu mtu kufunga kundi. Ukitumia `total` jedwali linaona ukurasa mmoja tu: toa `group_count`, na `subtotal` inayopokea ufunguo wa kundi kama hoja ya pili.

## Safu chini ya safu

```heex
<.data_table id="plan" label="Mpango" rows={@tasks} query={@query} children={:tasks} on_branch="branch">
  <:col :let={t} label="Kazi">{t.name}</:col>
</.data_table>
```

`rows` ina safu za juu, na kila moja inataja zake chini ya `children`. Uchaguzi unashika safu za mwisho wa matawi tu, si zile za juu yake.

## Kubadilisha ndani ya seli

```heex
<.data_table id="stock" label="Bidhaa" rows={@goods} query={@query} on_edit="edit" on_save="save" on_discard="discard">
  <:col :let={g} label="Bidhaa">{g.name}</:col>
  <:col :let={g} label="Ipo" key="stock" editable="number">{g.stock}</:col>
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

`check/2` ni yako na inarudisha `{:ok, value}` au `{:error, message}`. Ipe kipengele cha mwisho kinachokataa: jina la safu wima linatoka kwenye kivinjari. Kwenye "Hifadhi" weka `TableQuery.changes/1`, weka safu mpya, kisha ita `TableQuery.discard/1`.

## Ufikikaji

Lipe jedwali `label`. Kwenye skrini nyembamba mistari inakuwa kadi.

## Data table au table

`table` ni muundo tu. `data_table` inaongeza kupanga, kuchagua, kurasa na hali.

## Mifano

### Ndani ya fremu

Safu juu ya paneli iliyoinuka, upau wa zana juu na vitufe vya kurasa chini.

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

### Maelezo chini ya safu

Kitufe kwenye kila safu hufungua mstari chini yake wenye yaliyobaki.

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

### Jumla

Safu ya mwisho ina jumla ya safu wima.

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

### Fupi, yenye milia na yenye mistari

Safu fupi zenye kivuli, mistari kati ya seli, au bila mistari.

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

### Kichwa na safu wima zinazobaki

Safu husogea chini ya kichwa, na miezi kando ya jina.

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

### Muundo wa seli

Pesa, alama na mpangilio ni chochote ambacho kila safu inaonyesha.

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

### Vitendo vya mstari

Menyu mwishoni mwa kila mstari.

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

### Kuchuja

Seva inachuja mistari mtu anapoandika.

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

### Kuonyesha safu

Menyu inachagua safu zipi zionyeshwe.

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

### Fungua safu

Kila mstari unafungua rekodi yake.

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

### Mpangilio na ukurasa kwenye URL

Mpangilio na ukurasa vinawekwa kwenye URL.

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

### Inapakia, imeshindwa, tupu na yenye safu

Inapakia, imeshindikana, tupu na yenye data.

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

### Safu kutoka kwenye stream

Mistari kutoka mtiririko wa LiveView.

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

### Simu: vichujio, kurasa na kitendo cha wengi

Skrini kamili ya simu yenye vichujio, kurasa na vitendo vya wingi.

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

### Makundi yenye jumla ndogo

Safu ziko chini ya kanda yake. Kanda iliyofungwa bado inaonyesha jumla yake, na safu yake hubaki maduka yakisogea.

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

### Mpango kama mti

Kazi chini ya kazi, kwenye safu wima zilezile. Kuchagua kazi kunachagua zilizo chini yake.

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

### Ankara zilizochelewa hubaki juu

Safu iliyobandikwa ipo kwenye kila ukurasa. Zilizochelewa zimebandikwa tangu mwanzo, na kila safu inaweza kubandikwa au kuachiliwa.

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

### Foleni yenye muda uliobaki

Ombi la haraka zaidi kwanza. Chuja chini ya kichwa, na uchague jedwali lionyeshe nini.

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

### Hariri papo hapo

Andika kwenye seli na uendelee kwa Tab. Seva hukagua kila thamani; bei chini ya sifuri inakataliwa. Hakuna kinachohifadhiwa kabla ya Hifadhi.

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

### Haki kwa jukumu

Swichi kwa kila jukumu. Jukumu lisiloona malipo haliwezi kurudisha pesa, na seva inasema hivyo.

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

### Chati ndogo ndani ya seli

Mstari, pau yenye lengo, badiliko na alama. Buruta ukingo wa kichwa, au chagua safu wima.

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

### Safu zaidi ukisogeza

Kumbukumbu ya maombi ndani ya stream. Yanayofuata hupakiwa la mwisho linapoonekana.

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

### Safu elfu kumi

Safu zilizo karibu na zinazoonekana tu ndizo zimo kwenye ukurasa. Sogeza, panga, chagua, au hamisha kifurushi mahali pengine.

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

### Faili la Excel au CSV

Faili lina safu zinazoonyeshwa na vichujio, za kurasa zote, au zilizochaguliwa tu. Safu wima ni zile za mwonekano.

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

### Safu na safu wima kwa mpangilio wako

Buruta kishikio, au bonyeza Space juu yake na utumie vitufe vya mishale. Agizo lililokwisha kufungwa linabaki la kwanza: seva inakataa jingine.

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

### Mti kwa mpangilio mwingine

Kazi inakwenda pamoja na zilizo chini yake, na inabaki chini ya mzazi wake.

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

### Kulia kwenda kushoto

Safu zinaanzia kulia.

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

## Kuhusu

Seva inamiliki mpangilio, ukurasa na uchaguzi katika `MojaUI.TableQuery` moja; vichwa, visanduku na vitufe vya kurasa vinatuma matukio ambayo inayajibu. Hayo hayahitaji JavaScript; kuandika kwenye seli, kuburuta safu au safu wima, kitufe cha "Mwonekano wa jedwali" na kupakia ukisogeza vinaleta hook moja ya jedwali lenyewe:

```heex
<.data_table id="invoices" label="Invoices" rows={@invoices} query={@query}
  on_sort="sort" on_page="page" on_select="select">
  <:col :let={i} label="Invoice" sort_key="number">{i.number}</:col>
  <:col :let={i} label="Amount" sort_key="amount" align="end">{i.amount}</:col>
  <:bulk><.button size="sm" phx-click="archive">Archive</.button></:bulk>
  <:empty title="No invoices yet" />
</.data_table>
```

```elixir
def handle_event("sort", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.sort(&1, params))}

def handle_event("page", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.paginate(&1, params))}

def handle_event("select", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.select(&1, params))}

# `keep` kwanza, kila mara: angalia "Uchaguzi"
def handle_event("archive", _params, socket) do
  %{query: query, invoices: invoices} = socket.assigns
  query = MojaUI.TableQuery.keep(query, Enum.map(invoices, & &1.id))
  archive(MojaUI.TableQuery.selected(query))
  …
end
```

**Safu.** Toa safu zote kwenye orodha na jedwali litazipanga na kuzigawa kwa kurasa. Kwa orodha ndefu toa ukurasa mmoja uliokwisha kupangwa, pamoja na `total`: angalia `MojaUI.TableQuery.page_info/2`. Bila `query` jedwali ni la kawaida: safu kama zilivyo, bila kupanga, kuchagua wala vitufe vya kurasa.

Sifa za ziada za safu, kama safu iliyofunguliwa au hali, zinatoka kwa `row_attrs`, function inayopokea safu na kurudisha map: `&%{"data-open": &1.open}`. `class` ndani yake inaunganishwa. `row_id` inatoa id ya DOM ya safu; kawaida inatengenezwa kutoka kwa ufunguo wake.

**Kufungua safu.** Ukitoa `row_link`, function kutoka safu hadi njia, seli ya kichwa inapata kiungo. Ukitoa `row_click`, function kutoka safu hadi `%JS{}`, inapata kitufe. Vyote ni vidhibiti halisi: `Tab` inavifikia na `Enter` inaviendesha, hata kwenye mpangilio wa kadi. Kubofya seli nyingine ya safu kunafanya vivyo hivyo, mara moja. Safu ambayo function inarudisha `nil` haifunguki. Toa kimoja kati ya hivyo viwili, si vyote.

Safu wima ya kichwa iwe maandishi tu: kidhibiti ndani yake kingekaa ndani ya kiungo. Weka vidhibiti vya safu kwenye `:action`, ambako kubofya hakufungui safu kamwe. Kwenye safu wima nyingine, kidhibiti kisicho na `phx-click` yake hufungua safu pia, na kuchagua maandishi kwa kipanya hufanya hivyo pia.

**Safu kutoka kwenye stream.** `rows` inaweza kuwa stream ya LiveView (`phx-update="stream"`), kwa orodha inayoongezwa na kuondolewa safu moja moja. Jedwali haliwezi kusoma stream, kwa hiyo kinachohitaji safu zote hakifanyi kazi nayo, na hivi vinatoa `ArgumentError`: `on_select` (uchaguzi) na `row_id` (id ya safu ni ya stream); na `query` bila `total`, kwa sababu jedwali lingehitaji kupanga na kugawa safu. Ukitoa `total`, wewe unapanga, unagawa na kuweka stream upya, na vichwa na vitufe vya kurasa vinatuma matukio tu. Hali ya tupu bado inaonekana: safu yake imefichwa na CSS kukiwa na safu yoyote. `loading` na `error` zinaficha safu za stream. Safu ya stream inachorwa inapowekwa, kwa hiyo `row_attrs`, `row_click` na `row_link` haziyaoni mabadiliko ya baadaye ya assigns zako: weka safu tena kwa `stream_insert/3`.

**Mpangilio na ukurasa kwenye URL.** Ukitumia `patch`, yaani function inayopokea query na kurudisha njia, vichwa na vitufe vya kurasa vinakuwa viungo, na `on_sort` na `on_page` hazitumiki.

**Uchaguzi.** `on_select` inaongeza kisanduku kwa kila safu na kimoja kwenye kichwa kwa safu za ukurasa huo. Uchaguzi unabaki ukihama ukurasa. Safu zikiwa zimechaguliwa, upau wenye idadi, vitendo vya `:bulk` na "Ondoa uchaguzi" unakaa chini ya jedwali. Safu iliyochaguliwa ina `data-state="selected"`, na kisanduku chake ndicho kinachomwambia msomaji wa skrini; safu haina `aria-selected`, ambayo ni ya grid.

Uchaguzi unaweza kushika safu ambayo haipo tena, iliyofutwa au kuchujwa. Safu zote zikiwa kwenye `rows`, upau unaziacha nje, lakini `selected/1` kwenye kidhibiti chako cha tukio haiziachi: bila `MojaUI.TableQuery.keep/2` upau unasema safu 1 na kitendo kinachukua 2. Ukitumia `total` jedwali linaona ukurasa mmoja tu, kwa hiyo upau nao unazihesabu. Hapo ita `keep/2` kila safu zinapopakiwa, ukiipa funguo zilizochaguliwa ambazo bado zimo kwenye orodha: angalia "Rows that are gone" katika `MojaUI.TableQuery`.

Upau huondoka pamoja na uchaguzi, na fokasi pia. Kitendo kinachoondoa uchaguzi kihamishe fokasi, kwa mfano kwenye kisanduku cha kichwa: `JS.push("archive") |> JS.focus(to: "#invoices-select-all")`.

**Maelezo chini ya safu.** `:detail` inaongeza kitufe kwenye kila safu kinachofungua mstari chini yake, kwa yale yasiyotosha kwenye safu wima. Seva inashika kilicho wazi kwenye query ileile, kwa `on_expand`:

```elixir
def handle_event("expand", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.expand(&1, params))}
```

Maelezo yaliyo wazi tu ndiyo yanachorwa. Safu ya stream haiwezi kuwa nayo.

**Makundi.** `group_by` inaweka safu chini ya safu ya kila kundi, pamoja na idadi yake, na `subtotal` kwenye safu wima inaipa safu hiyo seli, kutoka safu za kundi:

```heex
<.data_table … group_by={:region} on_group="group">
  <:group :let={g}>{region_name(g.key)}</:group>
  <:col :let={s} label="Income" subtotal={&sum_of_income/1}>{s.income}</:col>
</.data_table>
```

Jibu `on_group` kwa `MojaUI.TableQuery.toggle_group/2`. Kundi lililofungwa linabaki na safu yake, idadi na jumla. Makundi yanafuata mpangilio yanavyoonekana kwanza kwenye `rows`; kupanga kunapanga safu ndani ya kila kundi. Ukurasa unahesabu safu, zilizo wazi au la, na kundi linaloendelea lina safu yake tena kwenye ukurasa unaofuata. Kisanduku cha kundi kinachagua safu zake zote, hata za ukurasa mwingine. Kwa `group_sticky` na `scroll_class` safu yake inabaki chini ya kichwa. Ukitumia `total` jedwali linaona ukurasa mmoja tu: toa `group_count`, na `subtotal` inayopokea ufunguo wa kundi kama hoja ya pili.

**Safu chini ya safu.** `children` inataja safu zilizo chini ya safu, kwa kina chochote, kwenye safu wima zilezile. `rows` hapo ni zile za juu, na ukurasa unahesabu hizo. Jibu `on_branch` kwa `MojaUI.TableQuery.toggle_branch/2`. Kitufe cha kichwa cha kwanza kinafungua au kinafunga matawi yote. Kupanga kunapanga kila ngazi peke yake. Kichujio kinaangalia safu za juu tu. Ukiwa na `on_select`, safu yenye safu chini yake inazichagua zote, na inakuwa nusu pale baadhi tu zimechaguliwa. Uchaguzi unashika safu za mwisho wa matawi tu.

**Safu zilizobandikwa.** `row_pinned`, function kutoka safu hadi `"top"` au `"bottom"`, inaweka safu juu au chini ya nyingine kwenye kila ukurasa; kwa `scroll_class` zinabaki zikionekana. Kwa chaguo la mtu mwenyewe weka kitufe kwenye `:action` na ukijibu kwa `MojaUI.TableQuery.pin/2`. Vitufe vya kurasa vinahesabu nyingine, na vinasema ngapi zimebandikwa.

**Mtu achague kuona nini.** `on_view` inaongeza kitufe cha "Mwonekano wa jedwali" mwishoni mwa `:toolbar`: safu wima zipi zionekane na kwa mpangilio gani, urefu wa safu, mistari na milia. Safu wima inahitaji `key` (au `sort_key`), na `always` inazuia isifichwe. Jibu kwa `MojaUI.TableQuery.view/2`. Kilichochaguliwa kinatangulia sifa za jedwali, na kimo ndani ya `MojaUI.TableQuery.to_params/1`: jibu kwa `push_patch/2` ili kiwe kwenye anwani. Kwa `resizable` ukingo wa kichwa unaburutwa, na unapokea vitufe vya mishale. `Enter` au kubofya mara mbili kunaifanya safu wima itoshee yaliyomo. Upana unabaki baada ya patch, na kwa `on_view` seva inautunza.

**Vichujio.** `on_filter` inaongeza safu ya sehemu za kuandika chini ya vichwa, kwa kila safu wima yenye `filter`: `"text"`, au orodha ya chaguo. Jibu kwa `MojaUI.TableQuery.filter/2`. Jedwali linachuja safu lililopewa; ukitumia `total` soma `query.filters` kwenye swali la hifadhidata yako. `:filters` ni nafasi juu ya jedwali kwa vichujio vya aina nyingine. Kwenye kitendo cha `:bulk`, kata uchaguzi kwa `MojaUI.TableQuery.matching/3` kabla ya `MojaUI.TableQuery.keep/2`.

**Kuandika kwenye seli.** Safu wima yenye `editable` na `key` inageuza seli zake kuwa sehemu za kuandika: `"text"`, `"number"`, `"select"` yenye `options`, au `"switch"`. Seva hukagua kila thamani na kuishika kama rasimu, au kuikataa kwa ujumbe; maandishi yaliyokataliwa yanabaki.

```heex
<.data_table … on_edit="edit" on_save="save" on_discard="discard">
  <:col :let={g} label="In stock" key="stock" editable="number">{g.stock}</:col>
</.data_table>
```

`MojaUI.TableQuery.edit/3` inajibu `on_edit`, na inaonyesha jinsi ya kuhifadhi. Safu zinapangwa kwa kilichohifadhiwa, kwa hiyo safu hairuki wakati unaandika. Kitu kikiwa hakijahifadhiwa safu ina mstari mwanzoni mwake, na kwa `on_save` upau unatoa "Hifadhi" na "Acha mabadiliko". "Hifadhi" inasubiri hadi pasiwe na thamani iliyokataliwa. Safu ya stream haiwezi kuhaririwa.

**Safu zaidi ukisogeza.** `more="ready"` inaweka kitufe cha "Pakia zaidi" baada ya safu ya mwisho, kinachojibonyeza kinapoonekana, ndani ya `scroll_class` na kwenye ukurasa. Bila JavaScript bado ni kitufe. Weka `more` kuwa `"loading"` wakati unasubiri, `"end"` pasipo na zaidi na `"error"` ikishindikana; msomaji wa skrini anasikia kila moja.

**Orodha ndefu.** `on_window` ni kwa safu elfu kumi na zaidi, ndani ya `scroll_class`: ukurasa una safu zilizo karibu na zinazoonekana tu, na jedwali linaomba nyingine mtu anaposogeza. Query inashika ni zipi, na nafasi tupu juu na chini yake inafanya upau wa kusogeza uwe wa kweli:

```elixir
TableQuery.new(window: 40)

def handle_event("window", params, socket),
  do: {:noreply, update(socket, :query, &MojaUI.TableQuery.window(&1, params))}
```

```heex
<.data_table … query={@query} on_window="window" scroll_class="h-96">
```

Ukiweka safu zote kwenye `rows` jedwali linazipanga, linazichuja na kuzikata. Kwa orodha ya hifadhidata toa safu za dirisha na `total`, kwa `offset` na `page_size` ya `MojaUI.TableQuery.page_info/2`, kama kwa ukurasa. Mistari ya kijivu inasimama mahali ambapo safu bado hazijafika, na hakuna kinachoruka zinapofika. Safu yenye fokasi ikisogezwa mbali, fokasi inakaa kwenye kisanduku cha kusogeza na kurudi safu inaporudi. Msomaji wa skrini anasikia namba ya kila safu na idadi ya zote.

Kila safu iwe ya mstari mmoja, ili zote ziwe na urefu mmoja; jedwali linaupima. Upana wa safu wima ni ule wa safu za kwanza: toa `width` kwa ile yenye maandishi marefu baadaye. Kisanduku cha kichwa kinachagua orodha nzima, kwa hiyo jibu `on_select` kwa `MojaUI.TableQuery.select/3`. Makundi, `children` na `:detail` haviendi na dirisha, na kivinjari hakichori zaidi ya safu 400,000 hivi kwa njia hii.

**Mpangilio mwingine.** `on_order` inaongeza kishikio kwa kila safu. Mtu anaiburuta, au anabonyeza `Space` na kutumia vitufe vya mishale, na kuiachia kunatuma tukio mara moja:

```elixir
def handle_event("order", params, socket),
  do: {:noreply, update(socket, :tasks, &MojaUI.TableQuery.reorder(&1, params))}
```

Toa safu kwa mpangilio huo. Safu inabaki ilipoachwa hadi seva ijibu, na inarudi jibu likiwa bado na mpangilio wa zamani; kwa hiyo kukataa ni kutofanya kitu. `MojaUI.TableQuery.reorder/3` inaeleza kinachotumwa. Safu inahama kati ya safu za kando yake: chini ya mzazi yuleyule kwa `children`, katika kundi lilelile kwa `group_by`, kwenye ukurasa uleule. Safu wima ikiwa imepangwa, safu hazina mpangilio wake na vishikio havionekani; kwa `TableQuery.new(unsort: true)` kubonyeza kichwa mara ya tatu kunaondoa mpangilio huo.

`columns_movable` inaongeza kishikio kwa kila kichwa. Inatuma `on_view`, kama kitufe cha "Mwonekano wa jedwali", kwa hiyo vyote vina mpangilio mmoja na jibu moja. Safu wima yenye `pinned` inabaki ya kwanza.

**Mwonekano.** `variant="frame"` inaweka safu juu ya paneli iliyoinuka ndani ya sinia tulivu, `:toolbar` ikiwa juu na vitufe vya kurasa chini. `size="sm"` inafupisha safu, `striped` inatia kivuli kila safu ya pili, na `lines` inachora mistari kati ya seli pia (`cells`) au haichori kabisa (`none`).

Kwa `scroll_class="max-h-96"` safu husogea chini ya kichwa kinachobaki. Safu wima yenye `pinned` hubaki ikionekana nyingine zikisogea kando. `foot` kwenye safu wima ni seli yake katika safu ya mwisho, kwa jumla; ikokotoe kutoka safu zote na si ukurasa tu.

**Hali nne.** Jedwali linaonyesha safu zake, `loading`, `error` au, bila safu, `:empty`, zikichorwa na `list_state`. Vitufe vya kurasa na upau hufichwa katika hali tatu za mwisho.

**Skrini nyembamba.** Chini ya 640 px kila safu ni kadi: safu wima ya kwanza ni kichwa chake (au ile yenye `mobile="title"`), nyingine kila moja ni mstari wenye jina lake, na `mobile="hidden"` inaondoa safu wima. Vitufe vya kupanga na kisanduku cha "chagua zote" vinabaki juu ya kadi.

## Marejeo ya API

### `<.data_table>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | id ya jedwali. Inahitajika; id za sehemu zinatokana nayo. |
| `label` (Inahitajika) | `string` | `—` | jina la jedwali kwa teknolojia saidizi. |
| `rows` (Inahitajika) | `any` | `—` | orodha ya safu zote, au ya ukurasa mmoja pamoja na `total`; au stream. |
| `query` | `any` | `nil` | mpangilio, ukurasa na uchaguzi, kutoka `MojaUI.TableQuery.new/1`. Bila hiyo jedwali ni la kawaida. |
| `total` | `integer` | `nil` | idadi ya safu zote, pale `rows` ni ukurasa mmoja tu uliokwisha kupangwa. Uchaguzi hapo unahitaji `MojaUI.TableQuery.keep/2`. |
| `row_key` | `any` | `nil` | function inayotoa ufunguo wa kipekee wa safu. Kawaida ni `id` ya safu. |
| `row_id` | `any` | `nil` | function inayotoa id ya DOM ya safu. Kawaida inatengenezwa kutoka kwa ufunguo wake. |
| `row_attrs` | `any` | `nil` | function inayotoa map ya sifa za `<tr>` ya safu. `class` inaunganishwa. |
| `row_click` | `any` | `nil` | function inayotoa `%JS{}`. Seli ya kichwa ina kitufe kinachoiendesha, na kubofya seli nyingine pia. `nil` kwa safu isiyofunguka. |
| `row_link` | `any` | `nil` | function inayotoa njia. Seli ya kichwa ina kiungo kinachoenda huko, na kubofya seli nyingine pia. `nil` kwa safu isiyofunguka. |
| `patch` | `any` | `nil` | function inayotoa njia kutoka kwa query. Vichwa na vitufe vya kurasa vinakuwa viungo. |
| `on_sort` | `any` | `nil` | jina la tukio au `%JS{}`. Inatuma `key`. |
| `on_page` | `any` | `nil` | jina la tukio au `%JS{}`. Inatuma `page`. |
| `on_select` | `any` | `nil` | jina la tukio au `%JS{}`. Inatuma `id`, `ids` au `none`. Inaongeza visanduku. |
| `on_expand` | `any` | `nil` | jina la tukio au `%JS{}` ya kitufe kinachofungua `:detail` ya safu. Inatuma `id`. |
| `group_by` | `any` | `nil` | ufunguo au function kutoka safu hadi kundi lake. |
| `on_group` | `any` | `nil` | jina la tukio au `%JS{}` ya kitufe kinachofungua na kufunga kundi. Inatuma `group` au `all`. |
| `group_count` | `any` | `nil` | function kutoka ufunguo wa kundi hadi idadi ya safu zake, kwa jedwali lenye `total`. |
| `group_sticky` | `boolean` | `false` | pamoja na `scroll_class`, safu ya kundi inabaki ikionekana safu zake zikisogea. |
| `children` | `any` | `nil` | ufunguo au function kutoka safu hadi safu zilizo chini yake. |
| `on_branch` | `any` | `nil` | jina la tukio au `%JS{}` ya kitufe kinachofungua na kufunga safu zilizo chini ya safu. Inatuma `id` au `all`. Bila hiyo zinaonekana daima. |
| `guides` | `boolean` | `true` | inachora mstari kwenye kila tawi lililo wazi. |
| `row_pinned` | `any` | `nil` | function kutoka safu hadi `"top"`, `"bottom"` au `nil`. Kawaida ni zilizobandikwa kwenye `query`. |
| `on_view` | `any` | `nil` | jina la tukio au `%JS{}`. Inaongeza kitufe cha "Mwonekano wa jedwali". |
| `on_export` | `any` | `nil` | Event name or `%JS{}`. Adds an "Export" button. Sends `table`, `format` (`"xlsx"` or `"csv"`) and `rows` (`"all"` or `"selected"`). Answer it with `MojaUI.TableExport`. |
| `export_formats` | `list` | `["xlsx", "csv"]` | The kinds of file that "Export" offers, in their order. |
| `on_filter` | `any` | `nil` | jina la tukio au `%JS{}` ya safu ya vichujio chini ya vichwa. Inatuma `filter`. |
| `on_edit` | `any` | `nil` | jina la tukio au `%JS{}` ya safu wima zenye `editable`. Inatuma `id`, `column`, `value` na `was`. |
| `on_save` | `any` | `nil` | jina la tukio au `%JS{}` ya "Hifadhi" kwenye upau unaoonekana thamani ikiwa haijahifadhiwa. |
| `on_discard` | `any` | `nil` | jina la tukio au `%JS{}` ya "Acha mabadiliko" kwenye upau huo. |
| `resizable` | `boolean` | `false` | upana wa safu wima unabadilika kwa kuburuta ukingo wa kichwa chake, au kwa vitufe vya mishale. |
| `on_window` | `any` | `nil` | jina la tukio au `%JS{}` kwa orodha ndefu: safu zilizo karibu na zinazoonekana tu zimo kwenye ukurasa. Inatuma `first` na `count`. Inahitaji `scroll_class` na `query` yenye `:window`. |
| `on_order` | `any` | `nil` | jina la tukio au `%JS{}`. Inaongeza kishikio kwa kila safu, kuiweka mahali pengine. Inatuma `item`, `index`, `parent`, `before` na `after`. Jibu kwa `MojaUI.TableQuery.reorder/3`. |
| `columns_movable` | `boolean` | `false` | inaongeza kishikio kwa kila kichwa, kuiweka safu wima mahali pengine. Inahitaji `on_view`. |
| `more` | `nil \| "ready" \| "loading" \| "end" \| "error"` | `nil` | safu baada ya ya mwisho: `ready`, `loading`, `end` au `error`. |
| `on_more` | `any` | `nil` | jina la tukio au `%JS{}` inayoleta safu zaidi. |
| `variant` | `"default" \| "frame"` | `"default"` | `default` au `frame`: safu juu ya paneli iliyoinuka ndani ya sinia tulivu. |
| `size` | `"default" \| "sm"` | `"default"` | `sm` ina safu fupi. |
| `striped` | `boolean` | `false` | inatia kivuli kila safu ya pili. |
| `lines` | `"rows" \| "cells" \| "none"` | `"rows"` | mistari kati ya safu (`rows`), pia kati ya safu wima (`cells`), au bila (`none`). |
| `scroll_class` | `any` | `nil` | urefu, kama `max-h-96`: safu husogea ndani yake chini ya kichwa kinachobaki. |
| `loading` | `boolean` | `false` | inaonyesha safu za muda. |
| `error` | `any` | `nil` | ujumbe unaoonyeshwa mahali pa safu, au `true` kwa ujumbe wa kawaida uliotafsiriwa. |
| `on_retry` | `any` | `nil` | jina la tukio au `%JS{}` ya kitufe cha "Jaribu tena" cha `error`. |
| `target` | `any` | `nil` | `phx-target` ya matukio yote ya jedwali. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `col` (Inahitajika) | `label`, `sort_key`, `field`, `align`, `mobile`, `foot`, `pinned`, `key`, `always`, `subtotal`, `filter`, `editable`, `options`, `width`, `class` | safu wima. `:let` inatoa safu. Sifa zake: `label`, `key`, `sort_key`, `field`, `align`, `mobile`, `foot`, `pinned`, `always`, `subtotal`, `filter`, `editable`, `options`, `width` na `class`. |
| `group` |  | kichwa cha kundi. `:let` inatoa `%{key:, count:, rows:}`. |
| `filters` |  | nafasi kati ya `toolbar` na jedwali kwa vichujio vyako mwenyewe. |
| `toolbar` |  | kilicho juu ya jedwali: kichwa, utafutaji, kitufe. |
| `detail` |  | mstari unaofunguka chini ya safu. `:let` inatoa safu. Inahitaji `on_expand`. |
| `action` |  | vidhibiti vya safu, katika safu wima ya mwisho. `:let` inatoa safu. |
| `bulk` |  | vitendo kwa safu zilizochaguliwa. `:let` inatoa funguo zake. |
| `empty` | `title`, `description`, `icon` | cha kuonyesha bila safu: `title`, `description`, `icon`, na kitendo ndani yake. |

## Kibodi

Mtindo: Table

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhama kati ya vitufe vya kupanga, visanduku, vitufe vya maelezo, kiungo au kitufe cha seli ya kichwa, vidhibiti vya ndani ya seli na vitufe vya kurasa. Kwenye seli unayoandika, huweka thamani na kufungua inayofuata |
| `Enter` | Kwenye kiungo au kitufe cha seli ya kichwa, hufungua safu |
| `Enter`, `Space` | Kwenye kitufe cha kupanga, hupanga kwa safu wima hiyo, kisha hubadilisha mwelekeo |
| `Enter`, `Space` | Kwenye kitufe cha maelezo, hufungua au hufunga mstari chini ya safu |
| `Space` | Kwenye kisanduku, huchagua safu au safu zote za ukurasa |
| `Enter`, `Space` | Kwenye kitufe cha kundi au cha safu yenye safu chini yake, huzifungua au huzifunga |
| `Enter`, `F2` | Kwenye seli inayoweza kubadilishwa, huifungua kwa kuandika |
| `Enter` | Unapoandika kwenye seli, huweka thamani na kuifunga |
| `Escape` | Unapoandika kwenye seli, huacha badiliko; kwenye "Mwonekano wa jedwali", huifunga |
| `ArrowLeft`, `ArrowRight` | Kwenye ukingo wa kichwa, hupunguza au huongeza upana wa safu wima; kwa `Shift` hatua kubwa zaidi |
| `Home` | Kwenye ukingo wa kichwa, hufanya safu wima iwe nyembamba kabisa |
| `Space`, `Enter` | Kwenye kishikio, huchukua safu au safu wima; tena, huiweka chini |
| `ArrowUp`, `ArrowDown` | Huhamisha safu iliyoshikwa juu au chini |
| `ArrowLeft`, `ArrowRight` | Huhamisha safu wima iliyoshikwa kando |
| `Home`, `End` | Huhamisha kilichoshikwa hadi nafasi ya kwanza au ya mwisho |
| `Escape`, `Tab` | Hurudisha kilichoshikwa mahali pake |
