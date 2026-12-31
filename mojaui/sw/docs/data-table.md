# Jedwali la data

Mwongozo huu unajenga skrini moja kwa hatua: orodha ya kawaida ya oda, kisha kupanga, kurasa, vichujio, uchaguzi wenye kitendo, na anwani inayoweza kushirikiwa. Simama kwenye hatua inayokutosha.

Hapa ndipo inapoishia. Ipange, geuza ukurasa, weka alama kwenye safu.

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

## Kabla ya kuanza

```sh
mix moja_ui.add data_table badge button select toolbar
mix phx.gen.schema Sales.Order orders number customer status amount:integer placed_on:date
mix ecto.migrate
```

## 1. Jedwali la kawaida

Safu, na `:col` moja kwa kila safu wima. Hakuna kingine kinachohitajika kwa orodha fupi.

```elixir
defmodule MyApp.Sales do
  import Ecto.Query

  alias MyApp.Repo
  alias MyApp.Sales.Order

  def list_orders, do: Repo.all(from o in Order, order_by: [desc: o.placed_on])
end
```

```elixir
defmodule MyAppWeb.OrderLive.Index do
  use MyAppWeb, :live_view

  alias MyApp.Sales

  def mount(_params, _session, socket) do
    {:ok, assign(socket, orders: Sales.list_orders())}
  end

  def render(assigns) do
    ~H"""
    <Layouts.app flash={@flash}>
      <.data_table id="orders" label="Orders" rows={@orders}>
        <:col :let={o} label="Order" class="font-medium">{o.number}</:col>
        <:col :let={o} label="Customer">{o.customer}</:col>
        <:col :let={o} label="Status">
          <.badge variant={if o.status == "paid", do: "secondary", else: "outline"}>
            {o.status}
          </.badge>
        </:col>
        <:col :let={o} label="Date">{Calendar.strftime(o.placed_on, "%d %b %Y")}</:col>
        <:col :let={o} label="Amount" align="end">{o.amount}</:col>
        <:empty title="No orders yet" description="New orders show up here." />
      </.data_table>
    </Layouts.app>
    """
  end
end
```

```elixir
live "/orders", OrderLive.Index
```

`label` ni jina la jedwali kwa wasomaji wa skrini. Kwenye simu kila safu inakuwa kadi, safu wima ya kwanza ikiwa kichwa chake. Chagua kichwa kingine kwa `mobile="title"`, au acha safu wima nje kwa `mobile="hidden"`.

## 2. Kupanga na kurasa

`MojaUI.TableQuery` inakumbuka mpangilio, ukurasa na uchaguzi. Ipe jedwali, na ujibu matukio mawili kwa mstari mmoja kila moja:

```elixir
alias MojaUI.TableQuery

def mount(_params, _session, socket) do
  query = TableQuery.new(page_size: 10, sort_by: "placed_on", sort_dir: "desc")
  {:ok, assign(socket, query: query, orders: Sales.list_orders())}
end

def handle_event("sort", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.sort(&1, params))}

def handle_event("page", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.paginate(&1, params))}
```

```heex
<.data_table id="orders" label="Orders" rows={@orders} query={@query} on_sort="sort" on_page="page">
  <:col :let={o} label="Order" sort_key="number">{o.number}</:col>
  <:col :let={o} label="Customer" sort_key="customer">{o.customer}</:col>
  <:col :let={o} label="Date" sort_key="placed_on">{o.placed_on}</:col>
  <:col :let={o} label="Amount" sort_key="amount" align="end">{o.amount}</:col>
</.data_table>
```

Safu wima yenye `sort_key` inapata kitufe kwenye kichwa chake. Jedwali lina safu zote, kwa hiyo linapanga na kugawa kurasa lenyewe. Hiyo inatosha kwa safu mia kadhaa. Kwa zaidi, endelea.

## 3. Iachie hifadhidata kazi hiyo

Omba ukurasa mmoja kwa wakati. `page_info/2` inageuza query na idadi ya safu kuwa offset, na haielekezi kamwe kupita ukurasa wa mwisho.

```elixir
defmodule MyApp.Sales do
  import Ecto.Query

  alias MojaUI.TableQuery
  alias MyApp.Repo
  alias MyApp.Sales.Order

  @sort_fields %{
    "number" => :number,
    "customer" => :customer,
    "amount" => :amount,
    "placed_on" => :placed_on
  }

  def sort_keys, do: Map.keys(@sort_fields)

  @doc "One page of orders: `{rows, total}`."
  def page_orders(%TableQuery{} = query, filters \\ %{}) do
    orders = filter(Order, filters)
    total = Repo.aggregate(orders, :count)
    info = TableQuery.page_info(query, total)

    rows =
      orders
      |> sort(query)
      |> limit(^info.page_size)
      |> offset(^info.offset)
      |> Repo.all()

    {rows, total}
  end

  # The id comes last, so two rows with the same amount never swap pages.
  defp sort(orders, query) do
    field = Map.get(@sort_fields, query.sort_by, :placed_on)
    dir = if query.sort_dir == "desc", do: :desc, else: :asc
    order_by(orders, [o], [{^dir, field(o, ^field)}, {:asc, o.id}])
  end

  defp filter(orders, filters) do
    Enum.reduce(filters, orders, fn
      {"q", q}, orders when is_binary(q) and q != "" ->
        like = "%" <> String.replace(q, ~r/[\\%_]/, "\\\\\\0") <> "%"
        where(orders, [o], like(o.customer, ^like) or like(o.number, ^like))

      {"status", status}, orders when status in ~w(paid pending cancelled) ->
        where(orders, [o], o.status == ^status)

      _other, orders ->
        orders
    end)
  end
end
```

Ufunguo wa kupanga unatoka kwenye kivinjari. Map ya `@sort_fields` inaruhusu safu wima zinazojulikana tu, na haitengenezi kamwe atom kutokana na kilichoandikwa na mtu.

Kwenye Postgres tumia `ilike` badala ya `like`, ili herufi kubwa zisijalishe.

## 4. Vichujio, na kila kitu kwenye URL

Mpangilio, ukurasa na vichujio vikikaa kwenye anwani, kupakia upya kunavihifadhi, kitufe cha Nyuma kinafanya kazi, na mwenzako anaweza kutumiwa kiungo. Hapo ukurasa una mlango mmoja: `handle_params/3`.

```elixir
defmodule MyAppWeb.OrderLive.Index do
  use MyAppWeb, :live_view

  alias MojaUI.TableQuery
  alias MyApp.Sales

  @statuses [{"All", ""}, {"Paid", "paid"}, {"Pending", "pending"}, {"Cancelled", "cancelled"}]

  def mount(_params, _session, socket) do
    query =
      TableQuery.new(
        page_size: 10,
        sort_by: "placed_on",
        sort_dir: "desc",
        sort_keys: Sales.sort_keys()
      )

    {:ok, assign(socket, query: query, statuses: @statuses)}
  end

  def handle_params(params, _uri, socket) do
    filters = Map.take(params, ~w(q status))

    {:noreply,
     socket
     |> assign(filters: filters, filter_form: to_form(filters))
     |> update(:query, &TableQuery.put_params(&1, params))
     |> load_orders()}
  end

  def handle_event("filter", params, socket) do
    filters = Map.take(params, ~w(q status))
    query = %{socket.assigns.query | page: 1}
    {:noreply, push_patch(socket, to: orders_path(query, filters))}
  end

  def handle_event("clear_filters", _params, socket),
    do: {:noreply, push_patch(socket, to: orders_path(%{socket.assigns.query | page: 1}, %{}))}

  defp load_orders(socket) do
    %{query: query, filters: filters} = socket.assigns
    {orders, total} = Sales.page_orders(query, filters)
    assign(socket, orders: orders, total: total)
  end

  defp orders_path(query, filters) do
    filters = Map.reject(filters, fn {_key, value} -> value in [nil, ""] end)
    ~p"/orders?#{Map.merge(TableQuery.to_params(query), filters)}"
  end
end
```

Vichujio vinakaa ndani ya `toolbar`. Jedwali linapewa vitu vitatu: safu za ukurasa huu, `total`, na `patch`, inayogeuza vichwa na vitufe vya kurasa kuwa viungo:

```heex
<.toolbar
  for={@filter_form}
  id="order-filters"
  phx-change="filter"
  phx-submit="filter"
  active={@filters["q"] not in [nil, ""] or @filters["status"] not in [nil, ""]}
  on_clear="clear_filters"
>
  <.toolbar_search
    id="order-search"
    name="q"
    value={@filters["q"]}
    label="Search orders"
    placeholder="Search orders"
    phx-debounce="300"
    on_clear="clear_filters"
  />
  <.select
    id="order-status"
    name="status"
    value={@filters["status"] || ""}
    label="Status"
    options={@statuses}
  />
</.toolbar>

<.data_table
  id="orders"
  label="Orders"
  rows={@orders}
  total={@total}
  query={@query}
  patch={&orders_path(&1, @filters)}
>
  <:col :let={o} label="Order" sort_key="number" class="font-medium">{o.number}</:col>
  <:col :let={o} label="Customer" sort_key="customer">{o.customer}</:col>
  <:col :let={o} label="Status">{o.status}</:col>
  <:col :let={o} label="Date" sort_key="placed_on">{o.placed_on}</:col>
  <:col :let={o} label="Amount" sort_key="amount" align="end">{o.amount}</:col>
  <:empty title="No orders match" description="Try fewer filters." />
</.data_table>
```

Kila kichujio kinarudi ukurasa wa 1. Matukio ya `sort` na `page` hayahitajiki tena. Hapa inaendeshwa: tazama anwani ya ukurasa huu.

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

## 5. Chagua safu na uzifanyie kazi

`on_select` inaongeza visanduku. Kilicho ndani ya `:bulk` kinaonekana kitu kikiwa kimechaguliwa.

```heex
<.data_table id="orders" label="Orders" rows={@orders} total={@total} query={@query}
  patch={&orders_path(&1, @filters)} on_select="select">
  <:col :let={o} label="Order" sort_key="number">{o.number}</:col>
  <:bulk>
    <.button
      size="sm"
      variant="outline"
      phx-click={JS.push("cancel") |> JS.focus(to: "#orders-select-all")}
    >
      Cancel orders
    </.button>
  </:bulk>
</.data_table>
```

Uchaguzi unabaki ukihama ukurasa. Kwa hiyo unaweza pia kushika safu ambayo haipo tena, au iliyofichwa na kichujio. Iulize hifadhidata zipi zimebaki, kila safu zinapopakiwa na mara moja zaidi kabla ya kutenda:

```elixir
# in MyApp.Sales
def existing_ids(ids, filters) do
  Repo.all(from o in filter(Order, filters), where: o.id in ^ids, select: o.id)
end

def cancel_orders(ids) do
  Repo.update_all(from(o in Order, where: o.id in ^ids), set: [status: "cancelled"])
end
```

```elixir
# in the LiveView
def handle_event("select", params, socket),
  do: {:noreply, update(socket, :query, &TableQuery.select(&1, params))}

def handle_event("cancel", _params, socket) do
  socket = keep_selected(socket)
  ids = TableQuery.selected(socket.assigns.query)
  Sales.cancel_orders(ids)

  {:noreply,
   socket
   |> update(:query, &TableQuery.select(&1, %{"none" => ""}))
   |> load_orders()}
end

defp load_orders(socket) do
  %{query: query, filters: filters} = socket.assigns
  {orders, total} = Sales.page_orders(query, filters)

  socket
  |> assign(orders: orders, total: total)
  |> keep_selected()
end

# Forgets the selected rows that are gone, or that the filters hide.
defp keep_selected(socket) do
  %{query: query, filters: filters} = socket.assigns
  ids = query |> TableQuery.selected() |> Sales.existing_ids(filters)
  assign(socket, :query, TableQuery.keep(query, ids))
end
```

Id zinatoka kwenye kivinjari, kwa hiyo ni ombi, si haki. Kama watu wanaruhusiwa kugusa oda zao tu, `existing_ids/2` ndipo mahali pa kusema hivyo.

Upau unaondoka kitendo kikikamilika, na fokasi pamoja nao. `JS.focus` inaihamisha hadi kwenye kisanduku cha kichwa, ili anayetumia kibodi asianze tena juu ya ukurasa.

## 6. Safu mpya zinapotokea

Orodha inayokua watu wakiitazama ni bora iwekwe kama stream. Tuma ujumbe oda inapotengenezwa, na iweke juu:

```elixir
defmodule MyAppWeb.OrderLive.Feed do
  use MyAppWeb, :live_view

  alias MyApp.Sales

  def mount(_params, _session, socket) do
    if connected?(socket), do: Phoenix.PubSub.subscribe(MyApp.PubSub, "orders")
    {:ok, stream(socket, :orders, Enum.take(Sales.list_orders(), 20))}
  end

  def handle_info({:order_placed, order}, socket),
    do: {:noreply, stream_insert(socket, :orders, order, at: 0, limit: 20)}

  def render(assigns) do
    ~H"""
    <Layouts.app flash={@flash}>
      <.data_table id="live-orders" label="Newest orders" rows={@streams.orders}>
        <:col :let={o} label="Order" class="font-medium">{o.number}</:col>
        <:col :let={o} label="Customer">{o.customer}</:col>
        <:col :let={o} label="Amount" align="end">{o.amount}</:col>
        <:empty title="No orders yet" />
      </.data_table>
    </Layouts.app>
    """
  end
end
```

```elixir
# where an order is made
Phoenix.PubSub.broadcast(MyApp.PubSub, "orders", {:order_placed, order})
```

Safu za stream hazihifadhiwi kwenye seva, kwa hiyo jedwali kama hilo haliwezi kuzichagua, wala kuzipanga lenyewe.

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

## 7. Faili la Excel

`on_export` huongeza kitufe cha "Hamisha nje": Excel au CSV, kwa safu zote au zilizochaguliwa. Tukio husema ni zipi, wewe unasoma safu, na `MojaUI.TableExport` hutengeneza faili:

```heex
<.data_table id="orders" … on_export="export">
```

```elixir
alias MojaUI.TableExport

def handle_event("export", params, socket) do
  %{query: query} = socket.assigns

  columns = [
    %{key: "number", label: "Order"},
    %{key: "customer", label: "Customer"},
    %{key: "placed_on", label: "Placed"},
    %{key: "amount", label: "Amount"}
  ]

  orders =
    if params["rows"] == "selected",
      do: Sales.get_orders(TableQuery.selected(query)),
      else: Sales.all_orders(query, socket.assigns.filters)

  {:noreply, TableExport.push(socket, params, orders, columns, name: "orders")}
end
```

`get_orders/1` na `all_orders/2` ni zako: ya pili ni hoja ya hatua ya 3 bila ukurasa wake. Faili husoma orodha nzima, kwa hiyo hakikisha hapo mtu huyu anaruhusiwa kuona nini.

Toa thamani na si maandishi yake: hapo namba inaweza kujumlishwa kwenye Excel, na tarehe kupangwa. Kama safu zote tayari ziko kwenye `rows`, `TableExport.rows/4` hukuchagulia, kama kwenye mfano huu. Kwa safu laki moja tumia controller na `TableExport.csv_stream/3`, ambayo huzituma kadiri zinavyotoka kwenye hifadhidata.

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

## Ipime

```elixir
test "filters by status", %{conn: conn} do
  {:ok, view, _html} = live(conn, ~p"/orders")
  MojaUI.Test.change_value(view, "#order-filters", "status", "paid")
  assert_patch(view, ~p"/orders?dir=desc&sort=placed_on&status=paid")
end
```

Zaidi iko kwenye [Majaribio](/mojaui/sw/docs/testing/). Kila sifa, pamoja na kupakia, makosa na kufungua safu, iko kwenye [ukurasa wa data_table](/mojaui/sw/components/data_table/).
