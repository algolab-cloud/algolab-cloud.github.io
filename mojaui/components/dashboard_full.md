# Dashboard Full

A whole dashboard: figures with their change, a chart with a choice of time, and a table to work in.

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

## Installation

```bash
mix moja_ui.add dashboard_full
```

## Examples

### Before the first order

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

### While everything loads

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

## About

A block. The sidebar folds to icons and the page lies on it as a sheet of
paper. The table sorts, filters, pages, hides columns, takes a selection, and
a row opens in a `sheet` with your form. It holds no data and changes none:
the host gives every number and row and answers the events.

    <.dashboard_full id="home" items={@items} current="home" stats={@stats}
      chart={@chart} ranges={@ranges} range={@range} on_range="range"
      rows={@rows} query={@query} on_sort="sort" on_page="page"
      filter={@filter} on_filter="filter" hidden={@hidden} on_column="column"
      on_row="open" detail={@row} detail_open={@row_open} on_detail_open_change="detail">
      <:col :let={r} key="number" label="Order">{r.number}</:col>
      <:col :let={r} key="total" label="Total" align="end">{r.total}</:col>
      <:row_menu :let={r}>…items of a `dropdown_menu`…</:row_menu>
      <:detail_body :let={r}>…a form for the row…</:detail_body>
    </.dashboard_full>

A stat is a map of `stat`'s attributes. The chart is
`%{title, x_label, series: [%{name: …}], data: [%{label: …, values: […]}]}`, and
the browser needs ECharts, as for `chart`. A part that is not given is left
out; an empty one says so.

### The columns

A `:col` with a `key` can be hidden. `on_column` sends the key as `value` and
whether it shows as `checked`; the host keeps the list `hidden`. A column
without a `key` always shows.

### The row

`on_row` sends the row's id as `id`. Keep `detail` when the sheet closes, and
set only `detail_open`, so its content stays while it slides away.

## API Reference

### `<.dashboard_full>`

| Attribute | Type | Default | Description |
| --- | --- | --- | --- |
| `id` (Required) | `string` | `—` | Part ids are derived from it. The sidebar is `<id>-sidebar`. |
| `items` (Required) | `list` | `—` | `%{id: …, label: …, icon: …}` maps with `navigate`, `patch` or `href`, and an optional `count`. |
| `current` | `any` | `nil` | The `id` of the item of the page being shown. |
| `secondary` | `list` | `[]` | The same, at the bottom of the sidebar. |
| `title` | `string` | `nil` | The page's heading, for screen readers. Defaults to "Dashboard". |
| `loading` | `boolean` | `false` | Placeholders in every part. |
| `stats` | `list` | `[]` | The figures: maps of `stat`'s attributes. |
| `chart` | `map` | `nil` | `%{title, x_label, series, data}`, and optionally `note`. |
| `ranges` | `list` | `[]` | The chart's choices of time: `%{value: …, label: …}`. |
| `range` | `any` | `nil` | The chosen one's `value`. |
| `on_range` | `any` | `nil` | Sends the chosen one as `value`. |
| `table_title` | `string` | `nil` | Names the table. Defaults to "Records". |
| `rows` | `any` | `[]` | As on `data_table`. |
| `query` | `any` | `nil` | As on `data_table`. |
| `total` | `integer` | `nil` | As on `data_table`. |
| `on_sort` | `any` | `nil` | As on `data_table`. |
| `on_page` | `any` | `nil` | As on `data_table`. |
| `on_select` | `any` | `nil` | As on `data_table`. |
| `error` | `any` | `nil` | As on `data_table`. |
| `on_retry` | `any` | `nil` | As on `data_table`. |
| `views` | `list` | `[]` | Quick filters over the table: `%{value: …, label: …}`, with an optional `count`. |
| `view` | `any` | `nil` | The chosen one's `value`. |
| `on_view` | `any` | `nil` | Sends the chosen one as `value`. |
| `filter` | `any` | `nil` | A form with the search field `q`. Without it there is no search. |
| `on_filter` | `any` | `nil` | The search's `phx-change`. |
| `on_clear_search` | `any` | `nil` | Sent by the search field's clear button. |
| `search_label` | `string` | `nil` | The search field's name. Defaults to "Search". |
| `hidden` | `list` | `[]` | The `key`s of the columns that do not show. |
| `on_column` | `any` | `nil` | Shows the "Columns" menu. Sends the key as `value`, and `checked`. |
| `on_row` | `any` | `nil` | Sent with the row's `id` when a row is pressed. |
| `detail` | `any` | `nil` | The row in the sheet. |
| `detail_open` | `boolean` | `false` | Whether the sheet is open. |
| `on_detail_open_change` | `any` | `nil` | As `on_open_change` of `sheet`; sends `open`. |
| `detail_title` | `string` | `nil` | The sheet's title. Defaults to "Details". |
| `detail_note` | `string` | `nil` | A line under the sheet's title. |
| `brand` | `string` | `nil` | The name at the top of the sidebar. |
| `brand_note` | `string` | `nil` | A small line under `brand`. |
| `brand_icon` | `string` | `"layout-dashboard"` | The icon beside `brand`. |
| `user` | `map` | `nil` | Who is signed in: `%{name: …, email: …}`. Shows the account button. |
| `breadcrumb` | `list` | `nil` | The path in the header: `%{label: …}` maps with `navigate`, `patch` or `href`. The last one is the current page. Defaults to the current item. |
| `open` | `boolean` | `true` | Expanded or collapsed, as on `sidebar`. |
| `on_open_change` | `any` | `nil` | As on `sidebar`. |
| `target` | `any` | `nil` | `phx-target` for the events. |
| `cookie` | `any` | `"sidebar_state"` | As on `sidebar`; `false` keeps none. |
| `shortcut` | `any` | `"b"` | As on `sidebar`; `false` for none. |
| `label` | `string` | `nil` | The navigation's name. Defaults to "Main menu". |
| `sidebar_class` | `any` | `nil` | Merged onto the sidebar's container. |
| `class` | `any` | `nil` | Merged into the classes of the whole block. |
| `rest` | `global` | `—` |  |

| Slot | Attributes | Description |
| --- | --- | --- |
| `account_menu` |  | `dropdown_menu_item`s of the account button. |
| `actions` |  | Buttons at the end of the header. |
| `inner_block` |  | More of the page, under the table. |
| `col` | `key`, `label`, `sort_key`, `field`, `align`, `mobile`, `class` | A column of the table, as on `data_table`. `:let` gives the row. |
| `table_actions` |  | Buttons after the "Columns" menu. |
| `bulk` |  | The actions on the selected rows, as on `data_table`. |
| `row_menu` |  | `dropdown_menu_item`s of a row's menu. `:let` gives the row. |
| `detail_body` |  | What the sheet holds, such as a form. `:let` gives the row. |
| `detail_footer` |  | The sheet's buttons. `:let` gives the row. |

## Keyboard

Pattern: none

| Key | Action |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Collapses or expands the sidebar; on a phone, opens or closes the sheet |
| `Tab` | Moves through the sidebar, the chart's choices, the filters, the table and its pages |
| `Enter`, `Space` | On a row's name, opens the row; on a menu's button, opens the menu |
| `Escape` | Closes the open menu or the row's sheet |
