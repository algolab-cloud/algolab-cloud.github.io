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
├─ :col
├─ :action
├─ :bulk
└─ :empty
```

## Ufikikaji

Lipe jedwali `label`. Kwenye skrini nyembamba mistari inakuwa kadi.

## Data table au table

`table` ni muundo tu. `data_table` inaongeza kupanga, kuchagua, kurasa na hali.

## Mifano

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

Maandishi ya HTML tu, hakuna JavaScript. Seva inamiliki mpangilio, ukurasa na uchaguzi katika `MojaUI.TableQuery` moja; vichwa, visanduku na vitufe vya kurasa vinatuma matukio ambayo inayajibu:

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
| `loading` | `boolean` | `false` | inaonyesha safu za muda. |
| `error` | `any` | `nil` | ujumbe unaoonyeshwa mahali pa safu, au `true` kwa ujumbe wa kawaida uliotafsiriwa. |
| `on_retry` | `any` | `nil` | jina la tukio au `%JS{}` ya kitufe cha "Jaribu tena" cha `error`. |
| `target` | `any` | `nil` | `phx-target` ya matukio yote ya jedwali. |
| `class` | `any` | `nil` | madarasa ya ziada. Yanaunganishwa na ya kijenzi, na yako yanashinda. |
| `rest` | `global` | `—` | sifa nyingine zinazopelekwa kwenye kipengee cha nje. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `col` (Inahitajika) | `label`, `sort_key`, `field`, `align`, `mobile`, `class` | safu wima. `:let` inatoa safu. Sifa zake: `label`, `sort_key`, `field`, `align`, `mobile` na `class`. |
| `action` |  | vidhibiti vya safu, katika safu wima ya mwisho. `:let` inatoa safu. |
| `bulk` |  | vitendo kwa safu zilizochaguliwa. `:let` inatoa funguo zake. |
| `empty` | `title`, `description`, `icon` | cha kuonyesha bila safu: `title`, `description`, `icon`, na kitendo ndani yake. |

## Kibodi

Mtindo: Table

| Kitufe | Kitendo |
| --- | --- |
| `Tab` | Huhama kati ya vitufe vya kupanga, visanduku, kiungo au kitufe cha seli ya kichwa, vidhibiti vya ndani ya seli na vitufe vya kurasa |
| `Enter` | Kwenye kiungo au kitufe cha seli ya kichwa, hufungua safu |
| `Enter`, `Space` | Kwenye kitufe cha kupanga, hupanga kwa safu wima hiyo, kisha hubadilisha mwelekeo |
| `Space` | Kwenye kisanduku, huchagua safu au safu zote za ukurasa |
