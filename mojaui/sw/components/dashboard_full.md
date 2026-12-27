# Dashboard Full

Dashibodi kamili: takwimu na mabadiliko yake, chati yenye chaguo la muda, na jedwali la kufanyia kazi.

```elixir
defmodule MyAppWeb.DashboardFullBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DashboardFull
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.Field
  import MyAppWeb.Components.UI.Input
  import MyAppWeb.Components.UI.NativeSelect

  alias MojaUI.TableQuery

  # The assign is `table`, because the docs page hands every example its URL as
  # `query`.

  @impl true
  def mount(socket) do
    {:ok,
     assign(socket,
       tick: 0,
       orders: orders(),
       table: TableQuery.new(page_size: 6, sort_keys: ~w(number customer amount)),
       range: "90",
       view: "all",
       search: "",
       hidden: [],
       row: nil,
       row_open: false
     )}
  end

  @impl true
  def handle_event("range", %{"value" => range}, socket) when range in ~w(90 30 7),
    do: {:noreply, assign(socket, range: range)}

  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  def handle_event("select", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.select(&1, params))}

  def handle_event("view", %{"value" => view}, socket), do: {:noreply, assign(socket, view: view)}

  def handle_event("filter", %{"orders" => %{"q" => q}}, socket),
    do: {:noreply, assign(socket, search: q)}

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, search: "")}

  def handle_event("column", %{"value" => key, "checked" => checked}, socket) do
    hidden = List.delete(socket.assigns.hidden, key)
    hidden = if checked in [true, "true"], do: hidden, else: [key | hidden]
    {:noreply, assign(socket, hidden: hidden)}
  end

  def handle_event("open", params, socket) do
    id = params["id"] || params["value"]
    row = Enum.find(socket.assigns.orders, &(to_string(&1.id) == to_string(id)))
    {:noreply, assign(socket, row: row, row_open: row != nil)}
  end

  def handle_event("detail", %{"open" => open}, socket),
    do: {:noreply, assign(socket, row_open: open)}

  def handle_event("close", _params, socket), do: {:noreply, assign(socket, row_open: false)}

  # An example only: a host saves the order here.
  def handle_event("save", params, socket) do
    socket =
      change(socket, [params["order"]], fn order ->
        %{
          order
          | customer: params["customer"],
            status: params["status"],
            amount: String.to_integer(params["amount"])
        }
      end)

    {:noreply, assign(socket, row_open: false)}
  end

  # One row from its menu, or the selected ones.
  def handle_event("mark", %{"value" => id}, socket) when id != "",
    do: {:noreply, change(socket, [id], &%{&1 | status: "paid"})}

  def handle_event("mark", _params, socket) do
    shown = found(socket.assigns.orders, socket.assigns.view, socket.assigns.search)
    table = TableQuery.keep(socket.assigns.table, Enum.map(shown, & &1.id))

    {:noreply,
     socket
     |> change(TableQuery.selected(table), &%{&1 | status: "paid"})
     |> assign(table: TableQuery.keep(table, []))}
  end

  def handle_event("delete", %{"value" => id}, socket) do
    orders = Enum.reject(socket.assigns.orders, &(to_string(&1.id) == id))
    {:noreply, assign(socket, orders: orders)}
  end

  defp change(socket, ids, fun) do
    ids = Enum.map(ids, &to_string/1)

    update(socket, :orders, fn orders ->
      Enum.map(orders, &if(to_string(&1.id) in ids, do: fun.(&1), else: &1))
    end)
  end

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
      <.dashboard_full
        id={"#{@id}-app"}
        items={items()}
        secondary={secondary()}
        current="overview"
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        stats={stats()}
        chart={chart(@range)}
        ranges={[
          %{value: "90", label: "3 months"},
          %{value: "30", label: "30 days"},
          %{value: "7", label: "7 days"}
        ]}
        range={@range}
        on_range="range"
        table_title="Orders"
        rows={found(@orders, @view, @search)}
        query={@table}
        on_sort="sort"
        on_page="page"
        on_select="select"
        views={views(@orders)}
        view={@view}
        on_view="view"
        filter={to_form(%{"q" => @search}, as: "orders")}
        on_filter="filter"
        on_clear_search="clear"
        search_label="Search orders"
        hidden={@hidden}
        on_column="column"
        on_row="open"
        detail={@row}
        detail_open={@row_open}
        on_detail_open_change="detail"
        detail_title={@row && @row.number}
        detail_note="Change the order, then save it."
        target={@myself}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <:actions>
          <.button size="sm" class="max-sm:hidden">
            <.icon name="plus" />New order
          </.button>
        </:actions>
        <:col
          :let={o}
          label="Order number"
          sort_key="number"
          class="font-medium"
        >
          {o.number}
        </:col>
        <:col :let={o} key="customer" label="Customer" sort_key="customer">
          {o.customer}
        </:col>
        <:col :let={o} key="status" label="Status">
          <.badge variant="outline">
            <.icon name={mark(o.status)} class={o.status == "paid" && "text-success"} />{status(
              o.status
            )}
          </.badge>
        </:col>
        <:col :let={o} key="channel" label="Where" mobile="hidden">
          {channel(o.channel)}
        </:col>
        <:col
          :let={o}
          key="amount"
          label="Amount"
          sort_key="amount"
          align="end"
        >
          {money(o.amount)}
        </:col>
        <:bulk>
          <.button size="sm" variant="outline" phx-click="mark" phx-target={@myself}>
            <.icon name="check" />Mark as paid
          </.button>
        </:bulk>
        <:row_menu :let={o}>
          <.dropdown_menu_item on_select="open" value={o.id} target={@myself}>
            Open
          </.dropdown_menu_item>
          <.dropdown_menu_item
            on_select="mark"
            value={o.id}
            target={@myself}
            disabled={o.status == "paid"}
          >
            Mark as paid
          </.dropdown_menu_item>
          <.dropdown_menu_separator />
          <.dropdown_menu_item on_select="delete" value={o.id} target={@myself} variant="destructive">
            Delete
          </.dropdown_menu_item>
        </:row_menu>
        <:detail_body :let={o}>
          <form
            id={"#{@id}-order"}
            phx-submit="save"
            phx-target={@myself}
            class="grid gap-4"
          >
            <input type="hidden" name="order" value={o.id} />
            <.field :let={c} id={"#{@id}-customer-#{o.id}"} label="Customer">
              <.input {c} name="customer" value={o.customer} required />
            </.field>
            <.field :let={c} id={"#{@id}-amount-#{o.id}"} label="Amount">
              <.input {c} name="amount" type="number" min="0" value={o.amount} required />
            </.field>
            <.field :let={c} id={"#{@id}-status-#{o.id}"} label="Status">
              <.native_select
                {c}
                name="status"
                value={o.status}
                options={[
                  {"Paid", "paid"},
                  {"Pending", "pending"},
                  {"Late", "late"}
                ]}
              />
            </.field>
          </form>
        </:detail_body>
        <:detail_footer>
          <.button type="submit" form={"#{@id}-order"}>Save</.button>
          <.button variant="outline" phx-click="close" phx-target={@myself}>
            Cancel
          </.button>
        </:detail_footer>
      </.dashboard_full>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{
        id: "orders",
        label: "Orders",
        icon: "shopping-cart",
        patch: "?page=orders",
        count: 12
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "products",
        label: "Products",
        icon: "package",
        patch: "?page=products"
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "chart-column",
        patch: "?page=reports"
      }
    ]
  end

  defp secondary do
    [
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      },
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      }
    ]
  end

  defp stats do
    [
      %{
        label: "Orders today",
        value: 48,
        delta: "12%",
        delta_dir: "up",
        note: "than yesterday",
        spark: [22, 30, 27, 35, 41, 38, 48]
      },
      %{
        label: "Sales",
        prefix: "TZS",
        value: "1.28M",
        delta: "8%",
        delta_dir: "up",
        note: "than yesterday",
        spark: [90, 84, 99, 104, 97, 119, 128]
      },
      %{
        label: "New customers",
        value: 9,
        delta: "4%",
        delta_dir: "down",
        note: "than yesterday",
        spark: [12, 9, 11, 13, 10, 10, 9]
      },
      %{
        label: "Late",
        value: 3,
        delta: "2",
        delta_dir: "down",
        delta_good: "down",
        note: "than yesterday",
        spark: [7, 6, 6, 8, 5, 5, 3]
      }
    ]
  end

  # Made-up numbers: fewer orders at the weekend, and slow growth.
  defp chart(range) do
    days =
      for {date, i} <- Enum.with_index(Date.range(~D[2026-07-01], ~D[2026-09-28])) do
        weekend = if Date.day_of_week(date) > 5, do: 0.55, else: 1

        %{
          label: Calendar.strftime(date, "%d/%m"),
          values: [
            round((22 + rem(i * i * 7 + i * 13, 17) + i * 0.2) * weekend),
            round((12 + rem(i * i * 5 + i * 11, 9) + i * 0.1) * weekend)
          ]
        }
      end

    %{
      title: "Orders by day",
      note: "Online and at the counter",
      x_label: "Day",
      series: [%{name: "Online"}, %{name: "Counter"}],
      data: Enum.take(days, -String.to_integer(range))
    }
  end

  defp views(orders) do
    count = fn status -> Enum.count(orders, &(&1.status == status)) end

    [
      %{value: "all", label: "All"},
      %{value: "paid", label: "Paid", count: count.("paid")},
      %{value: "pending", label: "Pending", count: count.("pending")},
      %{value: "late", label: "Late", count: count.("late")}
    ]
  end

  defp found(orders, view, search) do
    needle = String.downcase(search)

    Enum.filter(orders, fn order ->
      view in ["all", order.status] and
        String.contains?(String.downcase(order.number <> " " <> order.customer), needle)
    end)
  end

  defp orders do
    names =
      ~w(Asha Baraka Neema Juma Rehema Daudi Zuhura Hamisi Amina Salim Grace Peter Halima Joseph)

    for {name, i} <- Enum.with_index(names) do
      %{
        id: 1041 + i,
        number: "A-#{1041 + i}",
        customer: name <> " " <> String.at("KMJRSLATBN", rem(i, 10)) <> ".",
        amount: 12_000 + rem(i * 37, 19) * 4_500,
        status: Enum.at(~w(paid pending paid late paid), rem(i, 5)),
        channel: Enum.at(~w(online counter), rem(i, 2))
      }
    end
  end

  defp status("paid"), do: "Paid"
  defp status("pending"), do: "Pending"
  defp status("late"), do: "Late"

  defp mark("paid"), do: "circle-check"
  defp mark("pending"), do: "circle"
  defp mark("late"), do: "circle-alert"

  defp channel("online"), do: "Online"
  defp channel("counter"), do: "Counter"

  defp money(amount),
    do: amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")
end
```

## Usakinishaji

```bash
mix moja_ui.add dashboard_full
```

## Mifano

### Kabla ya oda ya kwanza

```elixir
defmodule MyAppWeb.DashboardFullEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DashboardFull
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon
  import MyAppWeb.Components.UI.Button

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
      <.dashboard_full
        id={"#{@id}-app"}
        items={items()}
        secondary={secondary()}
        current="overview"
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        stats={[
          %{label: "Orders today", value: 0},
          %{label: "Sales", prefix: "TZS", value: 0},
          %{label: "Waiting", value: 0},
          %{label: "New customers", value: 0}
        ]}
        chart={
          %{
            title: "Orders by day",
            x_label: "Day",
            series: [],
            data: []
          }
        }
        table_title="Orders"
        rows={[]}
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <:table_actions>
          <.button size="sm"><.icon name="plus" />New order</.button>
        </:table_actions><:col label="Order number"></:col>
        <:col label="Customer"></:col>
        <:col label="Status"></:col>
        <:col label="Amount" align="end"></:col>
      </.dashboard_full>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{
        id: "orders",
        label: "Orders",
        icon: "shopping-cart",
        patch: "?page=orders",
        count: 12
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "products",
        label: "Products",
        icon: "package",
        patch: "?page=products"
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "chart-column",
        patch: "?page=reports"
      }
    ]
  end

  defp secondary do
    [
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      },
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      }
    ]
  end
end
```

### Wakati kila kitu kinapakia

```elixir
defmodule MyAppWeb.DashboardFullLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DashboardFull
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
      <.dashboard_full
        id={"#{@id}-app"}
        items={items()}
        secondary={secondary()}
        current="overview"
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        stats={List.duplicate(%{label: ""}, 4)}
        chart={
          %{
            title: "Orders by day",
            x_label: "Day",
            series: [],
            data: []
          }
        }
        table_title="Orders"
        loading
        shortcut={false}
        cookie={false}
        class="h-full min-h-0 [&>main]:overflow-auto"
        sidebar_class="absolute h-full"
      >
        <:account_menu>
          <.dropdown_menu_item patch="?page=settings">
            <.icon name="settings" />Settings
          </.dropdown_menu_item>
          <.dropdown_menu_item>
            <.icon name="log-out" />Sign out
          </.dropdown_menu_item>
        </:account_menu>
        <:col label="Order number"></:col>
        <:col label="Customer"></:col>
        <:col label="Status"></:col>
        <:col label="Amount" align="end"></:col>
      </.dashboard_full>
    </div>
    """
  end

  defp user, do: %{name: "Alex Morgan", email: "alex@example.com"}

  defp items do
    [
      %{
        id: "overview",
        label: "Overview",
        icon: "layout-dashboard",
        patch: "?page=overview"
      },
      %{
        id: "orders",
        label: "Orders",
        icon: "shopping-cart",
        patch: "?page=orders",
        count: 12
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "products",
        label: "Products",
        icon: "package",
        patch: "?page=products"
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "chart-column",
        patch: "?page=reports"
      }
    ]
  end

  defp secondary do
    [
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      },
      %{
        id: "support",
        label: "Help",
        icon: "life-buoy",
        patch: "?page=support"
      }
    ]
  end
end
```

## Kuhusu

Sehemu tayari. Menyu ya pembeni inakunjwa kuwa aikoni na ukurasa umelala juu yake kama karatasi. Jedwali linapanga, linachuja, lina kurasa, linaficha safu wima, linaruhusu kuchagua, na safu inafunguka katika `sheet` yenye fomu yako. Haihifadhi data wala haibadilishi: mfumo wako unatoa kila namba na safu na unajibu matukio.

Takwimu ni ramani ya sifa za `stat`. Chati ni `%{title, x_label, series: [%{name: …}], data: [%{label: …, values: […]}]}`, na kivinjari kinahitaji ECharts, kama kwa `chart`. Sehemu isiyotolewa haionyeshwi; iliyo tupu inasema hivyo.

### Safu wima

`:col` yenye `key` inaweza kufichwa. `on_column` hutuma `key` kama `value` na kama inaonekana kama `checked`; mfumo wako unahifadhi orodha `hidden`. Safu isiyo na `key` inaonekana wakati wote.

### Safu

`on_row` hutuma id ya safu kama `id`. Paneli ikifungwa, bakiza `detail` na ubadilishe `detail_open` tu, ili yaliyomo yabaki wakati inaondoka.

## Marejeo ya API

### `<.dashboard_full>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `secondary` | `list` | `[]` | vilevile, chini ya menyu ya pembeni. |
| `title` | `string` | `nil` | kichwa cha ukurasa kwa visomaji vya skrini. Chaguo-msingi ni "Dashibodi". |
| `loading` | `boolean` | `false` | vishika-nafasi katika kila sehemu. |
| `stats` | `list` | `[]` | takwimu: ramani za sifa za `stat`. |
| `chart` | `map` | `nil` | `%{title, x_label, series, data}`, na kwa hiari `note`. |
| `ranges` | `list` | `[]` | chaguo za muda za chati: `%{value: …, label: …}`. |
| `range` | `any` | `nil` | `value` ya iliyochaguliwa. |
| `on_range` | `any` | `nil` | hutuma iliyochaguliwa kama `value`. |
| `table_title` | `string` | `nil` | jina la jedwali. Chaguo-msingi ni "Rekodi". |
| `rows` | `any` | `[]` | kama kwenye `data_table`. |
| `query` | `any` | `nil` | kama kwenye `data_table`. |
| `total` | `integer` | `nil` | kama kwenye `data_table`. |
| `on_sort` | `any` | `nil` | kama kwenye `data_table`. |
| `on_page` | `any` | `nil` | kama kwenye `data_table`. |
| `on_select` | `any` | `nil` | kama kwenye `data_table`. |
| `error` | `any` | `nil` | kama kwenye `data_table`. |
| `on_retry` | `any` | `nil` | kama kwenye `data_table`. |
| `views` | `list` | `[]` | vichujio vya haraka juu ya jedwali: `%{value: …, label: …}`, na `count` ya hiari. |
| `view` | `any` | `nil` | `value` ya iliyochaguliwa. |
| `on_view` | `any` | `nil` | hutuma iliyochaguliwa kama `value`. |
| `filter` | `any` | `nil` | fomu yenye sehemu ya kutafuta `q`. Bila hiyo hakuna utafutaji. |
| `on_filter` | `any` | `nil` | `phx-change` ya utafutaji. |
| `on_clear_search` | `any` | `nil` | hutumwa na kitufe cha kufuta cha sehemu ya kutafuta. |
| `search_label` | `string` | `nil` | jina la sehemu ya kutafuta. Chaguo-msingi ni "Tafuta". |
| `hidden` | `list` | `[]` | `key` za safu wima zisizoonekana. |
| `on_column` | `any` | `nil` | inaonyesha menyu ya "Safu wima". Hutuma `key` kama `value`, na `checked`. |
| `on_row` | `any` | `nil` | hutumwa na `id` ya safu inapobonyezwa. |
| `detail` | `any` | `nil` | safu iliyo kwenye paneli. |
| `detail_open` | `boolean` | `false` | kama paneli iko wazi. |
| `on_detail_open_change` | `any` | `nil` | kama `on_open_change` ya `sheet`; hutuma `open`. |
| `detail_title` | `string` | `nil` | kichwa cha paneli. Chaguo-msingi ni "Maelezo". |
| `detail_note` | `string` | `nil` | mstari chini ya kichwa cha paneli. |
| `brand` | `string` | `nil` | jina juu ya menyu ya pembeni. |
| `brand_note` | `string` | `nil` | mstari mdogo chini ya `brand`. |
| `brand_icon` | `string` | `"layout-dashboard"` | aikoni kando ya `brand`. |
| `user` | `map` | `nil` | aliyeingia: `%{name: …, email: …}`. Inaonyesha kitufe cha akaunti. |
| `breadcrumb` | `list` | `nil` | njia kwenye kichwa: ramani `%{label: …}`; ya mwisho ni ukurasa wa sasa. Chaguo-msingi ni kipengele cha sasa. |
| `open` | `boolean` | `true` | imefunguliwa au imekunjwa, kama kwenye `sidebar`. |
| `on_open_change` | `any` | `nil` | kama kwenye `sidebar`. |
| `target` | `any` | `nil` | `phx-target` ya matukio. |
| `cookie` | `any` | `"sidebar_state"` | kama kwenye `sidebar`; `false` haihifadhi. |
| `shortcut` | `any` | `"b"` | kama kwenye `sidebar`; `false` kwa kutokuwa nayo. |
| `label` | `string` | `nil` | jina la urambazaji. Chaguo-msingi ni "Menyu kuu". |
| `sidebar_class` | `any` | `nil` | madarasa ya ziada ya chombo cha menyu ya pembeni. |
| `class` | `any` | `nil` | madarasa ya ziada, yanaunganishwa mwisho. |
| `rest` | `global` | `—` | sifa nyingine, huwekwa kwenye kipengele cha juu. |

| Nafasi | Sifa | Maelezo |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item` za kitufe cha akaunti. |
| `actions` |  | vitufe mwishoni mwa kichwa. |
| `inner_block` |  | zaidi ya ukurasa, chini ya jedwali. |
| `col` | `key`, `label`, `sort_key`, `field`, `align`, `mobile`, `class` | safu wima ya jedwali, kama kwenye `data_table`. |
| `table_actions` |  | vitufe baada ya menyu ya "Safu wima". |
| `bulk` |  | vitendo juu ya safu zilizochaguliwa, kama kwenye `data_table`. |
| `row_menu` |  | `dropdown_menu_item` za menyu ya safu. `:let` inatoa safu. |
| `detail_body` |  | yaliyomo kwenye paneli, kama fomu. `:let` inatoa safu. |
| `detail_footer` |  | vitufe vya paneli. `:let` inatoa safu. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita menyu ya pembeni, chaguo za chati, vichujio, jedwali na kurasa zake |
| `Enter`, `Space` | Kwenye jina la safu, inafungua safu; kwenye kitufe cha menyu, inafungua menyu |
| `Escape` | Inafunga menyu iliyo wazi au paneli ya safu |
