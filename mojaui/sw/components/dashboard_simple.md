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

func openDashboardSimpleBasic() Example {
	return &dashboardSimpleBasic{
		table: moja.NewTableQuery(moja.TableQueryOptions{
			PageSize: 5,
			SortKeys: []string{"number", "customer", "amount"},
		}),
	}
}

type dashboardSimpleBasic struct {
	table  moja.TableQuery
	search string
}

func (d *dashboardSimpleBasic) handle(e *Event) {
	switch e.Name {
	case "sort":
		d.table = d.table.Sort(e.Form)
	case "page":
		d.table = d.table.Paginate(e.Form)
	case "filter":
		d.search = e.get("orders[q]")
	case "clear":
		d.search = ""
	}
}

templ (d *dashboardSimpleBasic) view() {
	{{ q := d.table }}
	<div id="example" class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.DashboardSimple(ui.DashboardSimpleProps[dashboardSimpleOrder]{
			ID:            "example-app",
			Items:         dashboardSimpleItems(ctx),
			Current:       "overview",
			Brand:         "Workspace",
			BrandNote:     "Main branch",
			User:          dashboardSimpleUser(ctx),
			Stats:         dashboardSimpleStats(ctx),
			Chart:         dashboardSimpleChart(ctx, true),
			Rows:          dashboardSimpleFound(d.search),
			RowKey:        func(o dashboardSimpleOrder) string { return strconv.Itoa(o.id) },
			Query:         &q,
			OnSort:        moja.Post("sort"),
			OnPage:        moja.Post("page"),
			Filter:        &ui.DashboardFilter{Name: "orders[q]", Value: d.search},
			OnFilter:      moja.Post("filter"),
			OnClearSearch: moja.Post("clear"),
			Recent:        dashboardSimpleRecent(ctx),
			AccountMenu:   dashboardSimpleAccountMenu(),
			TableActions:  dashboardSimpleTableActions(),
			Columns:       dashboardSimpleCols(ctx),
			Class:         "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:  "absolute h-full",
		})
	</div>
}

type dashboardSimpleOrder struct {
	id       int
	number   string
	customer string
	amount   int
	paid     bool
}

func dashboardSimpleOrders() []dashboardSimpleOrder {
	raw := []struct {
		customer string
		amount   int
	}{
		{"Asha K.", 42_000},
		{"Baraka M.", 18_500},
		{"Neema J.", 96_000},
		{"Juma R.", 27_000},
		{"Rehema S.", 64_500},
		{"Daudi L.", 12_000},
		{"Zuhura A.", 51_000},
		{"Hamisi T.", 33_000},
	}
	out := make([]dashboardSimpleOrder, len(raw))
	for i, r := range raw {
		n := 1041 + i
		out[i] = dashboardSimpleOrder{
			id:       n,
			number:   "A-" + strconv.Itoa(n),
			customer: r.customer,
			amount:   r.amount,
			paid:     n%3 != 0,
		}
	}
	return out
}

func dashboardSimpleFound(search string) []dashboardSimpleOrder {
	needle := strings.ToLower(search)
	all := dashboardSimpleOrders()
	if needle == "" {
		return all
	}
	var out []dashboardSimpleOrder
	for _, o := range all {
		if strings.Contains(strings.ToLower(o.number+" "+o.customer), needle) {
			out = append(out, o)
		}
	}
	return out
}

func dashboardSimpleMoney(amount int) string {
	s := strconv.Itoa(amount)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dashboardSimpleUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func dashboardSimpleItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
	}
}

func dashboardSimpleStats(ctx context.Context) []ui.StatProps {
	return []ui.StatProps{
		{
			Label:    "Orders today",
			Value:    48,
			Delta:    "12%",
			DeltaDir: "up",
			Spark:    []any{22, 30, 27, 35, 41, 38, 48},
		},
		{
			Label:    "Sales",
			Prefix:   "TZS",
			Value:    "1,284,000",
			Delta:    "8%",
			DeltaDir: "up",
		},
		{
			Label:     "Waiting",
			Value:     7,
			Delta:     "3%",
			DeltaDir:  "down",
			DeltaGood: "down",
		},
		{
			Label: "Answer time",
			Value: "3.4",
			Unit:  "min",
		},
	}
}

func dashboardSimpleChart(ctx context.Context, withData bool) *ui.DashboardSimpleChart {
	var data []ui.TimeChartColumn
	if withData {
		pts := []struct {
			online, counter float64
			hour            string
		}{
			{2, 1, "08"},
			{4, 2, "09"},
			{6, 3, "10"},
			{5, 4, "11"},
			{7, 3, "12"},
			{4, 2, "13"},
			{3, 3, "14"},
			{6, 2, "15"},
			{5, 1, "16"},
			{2, 1, "17"},
		}
		data = make([]ui.TimeChartColumn, len(pts))
		for i, pt := range pts {
			data[i] = ui.TimeChartColumn{
				Label:  pt.hour,
				Values: []*float64{new(pt.online), new(pt.counter)},
			}
		}
	}
	return &ui.DashboardSimpleChart{
		Title:  "Orders by hour",
		XLabel: "Hour",
		Every:  2,
		Series: []ui.TimeChartSeries{
			{Name: "Online", Color: "chart-1"},
			{Name: "Counter", Color: "chart-2"},
		},
		Data: data,
	}
}

func dashboardSimpleRecent(ctx context.Context) []ui.DashboardSimpleRecent {
	return []ui.DashboardSimpleRecent{
		{Title: "Asha K.", Value: "42,000", Sub: "Paid by phone, 10:42"},
		{Title: "Neema J.", Value: "96,000", Sub: "Paid in cash, 10:05"},
		{Title: "Juma R.", Value: "27,000", Sub: "Waiting for payment"},
	}
}

func dashboardSimpleCols(ctx context.Context) []ui.DataTableCol[dashboardSimpleOrder] {
	return []ui.DataTableCol[dashboardSimpleOrder]{
		{
			Label:   "Order number",
			SortKey: "number",
			Field:   func(o dashboardSimpleOrder) any { return o.number },
			Class:   "font-medium",
			Cell:    func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleText(o.number) },
		},
		{
			Label:   "Customer",
			SortKey: "customer",
			Field:   func(o dashboardSimpleOrder) any { return o.customer },
			Cell:    func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleText(o.customer) },
		},
		{
			Label: "Status",
			Cell:  func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleStatus(o.paid) },
		},
		{
			Label:   "Amount",
			SortKey: "amount",
			Field:   func(o dashboardSimpleOrder) any { return o.amount },
			Align:   "end",
			Cell: func(o dashboardSimpleOrder) templ.Component {
				return dashboardSimpleText(dashboardSimpleMoney(o.amount))
			},
		},
	}
}

templ dashboardSimpleText(s string) {
	{ s }
}

templ dashboardSimpleStatus(paid bool) {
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

templ dashboardSimpleAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

templ dashboardSimpleTableActions() {
	@ui.Button(ui.ButtonProps{Variant: "outline"}) {
		Export
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add dashboard_simple
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import (
	"context"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ dashboardSimpleLoading() {
	<div id="example" class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.DashboardSimple(ui.DashboardSimpleProps[dashboardSimpleOrder]{
			ID:           "example-app",
			Items:        dashboardSimpleItems(ctx),
			Current:      "overview",
			Brand:        "Workspace",
			BrandNote:    "Main branch",
			User:         dashboardSimpleUser(ctx),
			Loading:      true,
			Stats:        dashboardSimpleStats(ctx),
			Chart:        dashboardSimpleChart(ctx, false),
			Recent:       []ui.DashboardSimpleRecent{},
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  dashboardSimpleAccountMenu(),
			Columns:      dashboardSimpleCols(ctx),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		})
	</div>
}

type dashboardSimpleOrder struct {
	id       int
	number   string
	customer string
	amount   int
	paid     bool
}

func dashboardSimpleMoney(amount int) string {
	s := strconv.Itoa(amount)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dashboardSimpleUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func dashboardSimpleItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
	}
}

func dashboardSimpleStats(ctx context.Context) []ui.StatProps {
	return []ui.StatProps{
		{
			Label:    "Orders today",
			Value:    48,
			Delta:    "12%",
			DeltaDir: "up",
			Spark:    []any{22, 30, 27, 35, 41, 38, 48},
		},
		{
			Label:    "Sales",
			Prefix:   "TZS",
			Value:    "1,284,000",
			Delta:    "8%",
			DeltaDir: "up",
		},
		{
			Label:     "Waiting",
			Value:     7,
			Delta:     "3%",
			DeltaDir:  "down",
			DeltaGood: "down",
		},
		{
			Label: "Answer time",
			Value: "3.4",
			Unit:  "min",
		},
	}
}

func dashboardSimpleChart(ctx context.Context, withData bool) *ui.DashboardSimpleChart {
	var data []ui.TimeChartColumn
	if withData {
		pts := []struct {
			online, counter float64
			hour            string
		}{
			{2, 1, "08"},
			{4, 2, "09"},
			{6, 3, "10"},
			{5, 4, "11"},
			{7, 3, "12"},
			{4, 2, "13"},
			{3, 3, "14"},
			{6, 2, "15"},
			{5, 1, "16"},
			{2, 1, "17"},
		}
		data = make([]ui.TimeChartColumn, len(pts))
		for i, pt := range pts {
			data[i] = ui.TimeChartColumn{
				Label:  pt.hour,
				Values: []*float64{new(pt.online), new(pt.counter)},
			}
		}
	}
	return &ui.DashboardSimpleChart{
		Title:  "Orders by hour",
		XLabel: "Hour",
		Every:  2,
		Series: []ui.TimeChartSeries{
			{Name: "Online", Color: "chart-1"},
			{Name: "Counter", Color: "chart-2"},
		},
		Data: data,
	}
}

func dashboardSimpleCols(ctx context.Context) []ui.DataTableCol[dashboardSimpleOrder] {
	return []ui.DataTableCol[dashboardSimpleOrder]{
		{
			Label:   "Order number",
			SortKey: "number",
			Field:   func(o dashboardSimpleOrder) any { return o.number },
			Class:   "font-medium",
			Cell:    func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleText(o.number) },
		},
		{
			Label:   "Customer",
			SortKey: "customer",
			Field:   func(o dashboardSimpleOrder) any { return o.customer },
			Cell:    func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleText(o.customer) },
		},
		{
			Label: "Status",
			Cell:  func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleStatus(o.paid) },
		},
		{
			Label:   "Amount",
			SortKey: "amount",
			Field:   func(o dashboardSimpleOrder) any { return o.amount },
			Align:   "end",
			Cell: func(o dashboardSimpleOrder) templ.Component {
				return dashboardSimpleText(dashboardSimpleMoney(o.amount))
			},
		},
	}
}

templ dashboardSimpleText(s string) {
	{ s }
}

templ dashboardSimpleStatus(paid bool) {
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

templ dashboardSimpleAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}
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

```templ
package main

import (
	"context"
	"strconv"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ dashboardSimpleEmpty() {
	<div id="example" class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.DashboardSimple(ui.DashboardSimpleProps[dashboardSimpleOrder]{
			ID:        "example-app",
			Items:     dashboardSimpleItems(ctx),
			Current:   "overview",
			Brand:     "Workspace",
			BrandNote: "Main branch",
			User:      dashboardSimpleUser(ctx),
			Chart:     dashboardSimpleChart(ctx, false),
			Stats: []ui.StatProps{
				{Label: "Orders today", Value: 0},
				{Label: "Waiting", Value: 0},
			},
			Recent:       []ui.DashboardSimpleRecent{},
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  dashboardSimpleAccountMenu(),
			Columns:      dashboardSimpleCols(ctx),
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		})
	</div>
}

type dashboardSimpleOrder struct {
	id       int
	number   string
	customer string
	amount   int
	paid     bool
}

func dashboardSimpleMoney(amount int) string {
	s := strconv.Itoa(amount)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

func dashboardSimpleUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func dashboardSimpleItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "list-checks", Patch: "?page=orders", Count: "3"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "reports", Label: "Reports", Icon: "scroll-text", Patch: "?page=reports"},
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
	}
}

func dashboardSimpleChart(ctx context.Context, withData bool) *ui.DashboardSimpleChart {
	var data []ui.TimeChartColumn
	if withData {
		pts := []struct {
			online, counter float64
			hour            string
		}{
			{2, 1, "08"},
			{4, 2, "09"},
			{6, 3, "10"},
			{5, 4, "11"},
			{7, 3, "12"},
			{4, 2, "13"},
			{3, 3, "14"},
			{6, 2, "15"},
			{5, 1, "16"},
			{2, 1, "17"},
		}
		data = make([]ui.TimeChartColumn, len(pts))
		for i, pt := range pts {
			data[i] = ui.TimeChartColumn{
				Label:  pt.hour,
				Values: []*float64{new(pt.online), new(pt.counter)},
			}
		}
	}
	return &ui.DashboardSimpleChart{
		Title:  "Orders by hour",
		XLabel: "Hour",
		Every:  2,
		Series: []ui.TimeChartSeries{
			{Name: "Online", Color: "chart-1"},
			{Name: "Counter", Color: "chart-2"},
		},
		Data: data,
	}
}

func dashboardSimpleCols(ctx context.Context) []ui.DataTableCol[dashboardSimpleOrder] {
	return []ui.DataTableCol[dashboardSimpleOrder]{
		{
			Label:   "Order number",
			SortKey: "number",
			Field:   func(o dashboardSimpleOrder) any { return o.number },
			Class:   "font-medium",
			Cell:    func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleText(o.number) },
		},
		{
			Label:   "Customer",
			SortKey: "customer",
			Field:   func(o dashboardSimpleOrder) any { return o.customer },
			Cell:    func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleText(o.customer) },
		},
		{
			Label: "Status",
			Cell:  func(o dashboardSimpleOrder) templ.Component { return dashboardSimpleStatus(o.paid) },
		},
		{
			Label:   "Amount",
			SortKey: "amount",
			Field:   func(o dashboardSimpleOrder) any { return o.amount },
			Align:   "end",
			Cell: func(o dashboardSimpleOrder) templ.Component {
				return dashboardSimpleText(dashboardSimpleMoney(o.amount))
			},
		},
	}
}

templ dashboardSimpleText(s string) {
	{ s }
}

templ dashboardSimpleStatus(paid bool) {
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

templ dashboardSimpleAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}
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

## Marejeo ya API (Go)

### `ui.DashboardSimple`

`DashboardSimple[T any](p DashboardSimpleProps[T])`

DashboardSimple renders a dashboard block inside SidebarSimple.

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita kitufe cha menyu, njia ya ukurasa, viungo vya menyu na kitufe cha akaunti |
| `Enter`, `Space` | Kwenye kitufe cha akaunti, inafungua menyu yake |
| `Escape` | Inafunga menyu ya akaunti, au paneli kwenye simu |
