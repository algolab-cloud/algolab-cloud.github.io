# Dashboard Simple

Dashibodi yenye takwimu, chati ya muda, jedwali linalotafutika na orodha fupi, kando ya menyu ya pembeni.

```elixir
defmodule MyAppWeb.DashboardSimpleBasic do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DashboardSimple
  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.Button
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  alias MojaUI.TableQuery

  # The assign is `table`, because the docs page hands every example its URL as
  # `query`.

  @impl true
  def mount(socket) do
    table = TableQuery.new(page_size: 5, sort_keys: ~w(number customer amount))
    {:ok, assign(socket, tick: 0, table: table, search: "")}
  end

  @impl true
  def handle_event("sort", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.sort(&1, params))}

  def handle_event("page", params, socket),
    do: {:noreply, update(socket, :table, &TableQuery.paginate(&1, params))}

  def handle_event("filter", %{"orders" => %{"q" => q}}, socket),
    do: {:noreply, assign(socket, search: q)}

  def handle_event("clear", _params, socket), do: {:noreply, assign(socket, search: "")}

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
      <.dashboard_simple
        id={"#{@id}-app"}
        items={items()}
        current="overview"
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        stats={stats()}
        chart={chart()}
        rows={found(@search)}
        query={@table}
        on_sort="sort"
        on_page="page"
        filter={to_form(%{"q" => @search}, as: "orders")}
        on_filter="filter"
        on_clear_search="clear"
        recent={recent()}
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
        <:table_actions>
          <.button variant="outline">Export</.button>
        </:table_actions>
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
        <:col :let={o} label="Status">
          <.badge variant={if o.paid, do: "secondary", else: "outline"}>
            {if o.paid, do: "Paid", else: "Pending"}
          </.badge>
        </:col>
        <:col :let={o} label="Amount" sort_key="amount" align="end">
          {money(o.amount)}
        </:col>
      </.dashboard_simple>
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
        icon: "list-checks",
        patch: "?page=orders",
        count: 3
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "scroll-text",
        patch: "?page=reports"
      },
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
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
        spark: [22, 30, 27, 35, 41, 38, 48]
      },
      %{
        label: "Sales",
        prefix: "TZS",
        value: "1,284,000",
        delta: "8%",
        delta_dir: "up"
      },
      %{
        label: "Waiting",
        value: 7,
        delta: "3%",
        delta_dir: "down",
        delta_good: "down"
      },
      %{
        label: "Answer time",
        value: "3.4",
        unit: "min"
      }
    ]
  end

  defp chart do
    %{
      title: "Orders by hour",
      x_label: "Hour",
      every: 2,
      series: [
        %{name: "Online", color: "chart-1"},
        %{name: "Counter", color: "chart-2"}
      ],
      data:
        for(
          {online, counter, hour} <- [
            {2, 1, "08"},
            {4, 2, "09"},
            {6, 3, "10"},
            {5, 4, "11"},
            {7, 3, "12"},
            {4, 2, "13"},
            {3, 3, "14"},
            {6, 2, "15"},
            {5, 1, "16"},
            {2, 1, "17"}
          ],
          do: %{label: hour, values: [online, counter]}
        )
    }
  end

  defp found(search) do
    needle = String.downcase(search)

    Enum.filter(
      orders(),
      &String.contains?(String.downcase(&1.number <> " " <> &1.customer), needle)
    )
  end

  defp orders do
    for {customer, amount, n} <-
          Enum.with_index(
            [
              {"Asha K.", 42_000},
              {"Baraka M.", 18_500},
              {"Neema J.", 96_000},
              {"Juma R.", 27_000},
              {"Rehema S.", 64_500},
              {"Daudi L.", 12_000},
              {"Zuhura A.", 51_000},
              {"Hamisi T.", 33_000}
            ],
            fn {customer, amount}, i -> {customer, amount, 1041 + i} end
          ),
        do: %{id: n, number: "A-#{n}", customer: customer, amount: amount, paid: rem(n, 3) != 0}
  end

  defp recent do
    [
      %{title: "Asha K.", value: "42,000", sub: "Paid by phone, 10:42"},
      %{title: "Neema J.", value: "96,000", sub: "Paid in cash, 10:05"},
      %{title: "Juma R.", value: "27,000", sub: "Waiting for payment"}
    ]
  end

  defp money(amount),
    do: amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")
end
```

## Usakinishaji

```bash
mix moja_ui.add dashboard_simple
```

## Mifano

### Inapopakia

```elixir
defmodule MyAppWeb.DashboardSimpleLoading do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DashboardSimple
  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
      <.dashboard_simple
        id={"#{@id}-app"}
        items={items()}
        current="overview"
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        loading
        stats={stats()}
        chart={chart()}
        recent={[]}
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
        <:col :let={o} label="Status">
          <.badge variant={if o.paid, do: "secondary", else: "outline"}>
            {if o.paid, do: "Paid", else: "Pending"}
          </.badge>
        </:col>
        <:col :let={o} label="Amount" sort_key="amount" align="end">
          {money(o.amount)}
        </:col>
      </.dashboard_simple>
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
        icon: "list-checks",
        patch: "?page=orders",
        count: 3
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "scroll-text",
        patch: "?page=reports"
      },
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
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
        spark: [22, 30, 27, 35, 41, 38, 48]
      },
      %{
        label: "Sales",
        prefix: "TZS",
        value: "1,284,000",
        delta: "8%",
        delta_dir: "up"
      },
      %{
        label: "Waiting",
        value: 7,
        delta: "3%",
        delta_dir: "down",
        delta_good: "down"
      },
      %{
        label: "Answer time",
        value: "3.4",
        unit: "min"
      }
    ]
  end

  defp chart do
    %{
      title: "Orders by hour",
      x_label: "Hour",
      every: 2,
      series: [
        %{name: "Online", color: "chart-1"},
        %{name: "Counter", color: "chart-2"}
      ],
      data: []
    }
  end

  defp money(amount),
    do: amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")
end
```

### Hakuna kitu bado

```elixir
defmodule MyAppWeb.DashboardSimpleEmpty do
  use MyAppWeb, :live_component

  import MyAppWeb.Components.UI.DashboardSimple
  import MyAppWeb.Components.UI.Badge
  import MyAppWeb.Components.UI.DropdownMenu
  import MyAppWeb.Components.UI.Icon

  @impl true
  def render(assigns) do
    ~H"""
    <div id={@id} class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
      <.dashboard_simple
        id={"#{@id}-app"}
        items={items()}
        current="overview"
        brand="Workspace"
        brand_note="Main branch"
        user={user()}
        chart={chart()}
        stats={[
          %{label: "Orders today", value: 0},
          %{label: "Waiting", value: 0}
        ]}
        recent={[]}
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
        <:col :let={o} label="Status">
          <.badge variant={if o.paid, do: "secondary", else: "outline"}>
            {if o.paid, do: "Paid", else: "Pending"}
          </.badge>
        </:col>
        <:col :let={o} label="Amount" sort_key="amount" align="end">
          {money(o.amount)}
        </:col>
      </.dashboard_simple>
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
        icon: "list-checks",
        patch: "?page=orders",
        count: 3
      },
      %{
        id: "customers",
        label: "Customers",
        icon: "users",
        patch: "?page=customers"
      },
      %{
        id: "reports",
        label: "Reports",
        icon: "scroll-text",
        patch: "?page=reports"
      },
      %{
        id: "settings",
        label: "Settings",
        icon: "settings",
        patch: "?page=settings"
      }
    ]
  end

  defp chart do
    %{
      title: "Orders by hour",
      x_label: "Hour",
      every: 2,
      series: [
        %{name: "Online", color: "chart-1"},
        %{name: "Counter", color: "chart-2"}
      ],
      data: []
    }
  end

  defp money(amount),
    do: amount |> Integer.to_string() |> String.replace(~r/\B(?=(\d{3})+$)/, ",")
end
```

## Kuhusu

Sehemu tayari. Fremu ni `sidebar_simple`; ndani kuna `stat`, `time_chart`, `toolbar`, `data_table` na `data_list`, bila kisanduku kuzunguka kila kimoja. Haihifadhi data: mfumo wako unatoa kila namba na safu na unajibu matukio. Sehemu isiyotolewa haionyeshwi; iliyo tupu inasema hivyo.

## Marejeo ya API

### `<.dashboard_simple>`

| Sifa | Aina | Chaguo-msingi | Maelezo |
| --- | --- | --- | --- |
| `id` (Inahitajika) | `string` | `—` | vitambulisho vya sehemu zake vinatokana nayo. Menyu ya pembeni ni `<id>-sidebar`. |
| `current` | `any` | `nil` | `id` ya kipengele cha ukurasa unaoonyeshwa. |
| `items` (Inahitajika) | `list` | `—` | ramani `%{id: …, label: …, icon: …}` zenye `navigate`, `patch` au `href`, na `count` ya hiari. |
| `title` | `string` | `nil` | kichwa cha ukurasa kwa visomaji vya skrini. Chaguo-msingi ni "Dashibodi". |
| `loading` | `boolean` | `false` | vishika-nafasi katika kila sehemu. |
| `stats` | `list` | `[]` | takwimu: ramani za sifa za `stat`. |
| `chart` | `map` | `nil` | `%{title, x_label, series, data}`, na kwa hiari `note` na `every`. |
| `table_title` | `string` | `nil` | jina la jedwali. Chaguo-msingi ni "Rekodi". |
| `rows` | `any` | `[]` | kama kwenye `data_table`. |
| `query` | `any` | `nil` | kama kwenye `data_table`. |
| `total` | `integer` | `nil` | kama kwenye `data_table`. |
| `on_sort` | `any` | `nil` | kama kwenye `data_table`. |
| `on_page` | `any` | `nil` | kama kwenye `data_table`. |
| `on_select` | `any` | `nil` | kama kwenye `data_table`. |
| `error` | `any` | `nil` | kama kwenye `data_table`. |
| `on_retry` | `any` | `nil` | kama kwenye `data_table`. |
| `filter` | `any` | `nil` | fomu ya upau wa zana, yenye sehemu ya kutafuta `q`. Bila hiyo hakuna upau. |
| `on_filter` | `any` | `nil` | `phx-change` ya upau wa zana. |
| `on_clear_search` | `any` | `nil` | hutumwa na kitufe cha kufuta cha sehemu ya kutafuta. |
| `search_label` | `string` | `nil` | jina la sehemu ya kutafuta. Chaguo-msingi ni "Tafuta". |
| `recent` | `list` | `nil` | orodha fupi. |
| `recent_title` | `string` | `nil` | chaguo-msingi ni "Za karibuni". |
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
| `inner_block` |  | ukurasa. |
| `col` | `label`, `sort_key`, `field`, `align`, `mobile`, `class` | safu wima ya jedwali, kama kwenye `data_table`. |
| `filters` |  | vidhibiti vingine kwenye upau wa zana. |
| `table_actions` |  | vitufe mwishoni mwa upau wa zana. |

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
