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

```templ
package main

// Example and Event are in the guide "Go and htmx", with what calls them.

import (
	"context"
	"math"
	"slices"
	"strconv"
	"strings"
	"time"

	"github.com/algolab-cloud/mojaui/go/moja"
	"github.com/algolab-cloud/mojaui/go/ui"
)

func openDashboardFullBasic() Example {
	return &dashboardFullBasic{
		orders:   dashboardFullOrders(),
		table:    moja.NewTableQuery(moja.TableQueryOptions{PageSize: 6, SortKeys: []string{"number", "customer", "amount"}}),
		rangeVal: "90",
		viewVal:  "all",
	}
}

func dashboardFullOrders() []dashboardFullOrder {
	names := []string{
		"Asha", "Baraka", "Neema", "Juma", "Rehema", "Daudi", "Zuhura",
		"Hamisi", "Amina", "Salim", "Grace", "Peter", "Halima", "Joseph",
	}
	initials := "KMJRSLATBN"
	statuses := []string{"paid", "pending", "paid", "late", "paid"}
	channels := []string{"online", "counter"}
	out := make([]dashboardFullOrder, len(names))
	for i, name := range names {
		id := 1041 + i
		out[i] = dashboardFullOrder{
			id:       id,
			number:   "A-" + strconv.Itoa(id),
			customer: name + " " + string(initials[i%10]) + ".",
			amount:   12_000 + ((i*37)%19)*4_500,
			status:   statuses[i%5],
			channel:  channels[i%2],
		}
	}
	return out
}

type dashboardFullBasic struct {
	orders   []dashboardFullOrder
	table    moja.TableQuery
	rangeVal string
	viewVal  string
	search   string
	hidden   []string
	row      *dashboardFullOrder
	rowOpen  bool
}

func (d *dashboardFullBasic) handle(e *Event) {
	switch e.Name {
	case "range":
		if r := e.get("value"); r == "90" || r == "30" || r == "7" {
			d.rangeVal = r
		}
	case "sort":
		d.table = d.table.Sort(e.Form)
	case "page":
		d.table = d.table.Paginate(e.Form)
	case "select":
		d.table = d.table.Select(e.Form)
	case "view":
		d.viewVal = e.get("value")
	case "filter":
		d.search = e.get("orders[q]")
	case "clear":
		d.search = ""
	case "column":
		key := e.get("value")
		checked := e.get("checked") == "true"
		d.hidden = slices.DeleteFunc(d.hidden, func(s string) bool { return s == key })
		if !checked {
			d.hidden = append([]string{key}, d.hidden...)
		}
	case "open":
		id := e.get("id")
		if id == "" {
			id = e.get("value")
		}
		var found *dashboardFullOrder
		for i := range d.orders {
			if strconv.Itoa(d.orders[i].id) == id {
				cp := d.orders[i]
				found = &cp
				break
			}
		}
		d.row = found
		d.rowOpen = found != nil
	case "detail":
		d.rowOpen = e.get("open") == "true"
	case "close":
		d.rowOpen = false
	case "save":
		id := e.get("order")
		amt, _ := strconv.Atoi(e.get("amount"))
		for i := range d.orders {
			if strconv.Itoa(d.orders[i].id) == id {
				d.orders[i].customer = e.get("customer")
				d.orders[i].status = e.get("status")
				d.orders[i].amount = amt
				if d.row != nil && d.row.id == d.orders[i].id {
					cp := d.orders[i]
					d.row = &cp
				}
				break
			}
		}
		d.rowOpen = false
	case "mark":
		if id := e.get("value"); id != "" {
			for i := range d.orders {
				if strconv.Itoa(d.orders[i].id) == id {
					d.orders[i].status = "paid"
				}
			}
		} else {
			shown := dashboardFullFound(d.orders, d.viewVal, d.search)
			keys := make([]string, len(shown))
			for i, o := range shown {
				keys[i] = strconv.Itoa(o.id)
			}
			t := d.table.Keep(keys)
			selected := t.Selected()
			for i := range d.orders {
				if slices.Contains(selected, strconv.Itoa(d.orders[i].id)) {
					d.orders[i].status = "paid"
				}
			}
			d.table = t.Keep(nil)
		}
	case "delete":
		id := e.get("value")
		d.orders = slices.DeleteFunc(d.orders, func(o dashboardFullOrder) bool {
			return strconv.Itoa(o.id) == id
		})
	}
}

templ (d *dashboardFullBasic) view() {
	{{
		q := d.table
		detailTitle := ""
		if d.row != nil {
			detailTitle = d.row.number
		}
		cols := []ui.DataTableCol[dashboardFullOrder]{
			{
				Label:   "Order number",
				SortKey: "number",
				Field:   func(o dashboardFullOrder) any { return o.number },
				Class:   "font-medium",
				Cell:    func(o dashboardFullOrder) templ.Component { return dashboardFullText(o.number) },
			},
			{
				Key:     "customer",
				Label:   "Customer",
				SortKey: "customer",
				Field:   func(o dashboardFullOrder) any { return o.customer },
				Cell:    func(o dashboardFullOrder) templ.Component { return dashboardFullText(o.customer) },
			},
			{
				Key:   "status",
				Label: "Status",
				Cell:  func(o dashboardFullOrder) templ.Component { return dashboardFullStatusBadge(o.status) },
			},
			{
				Key:    "channel",
				Label:  "Where",
				Mobile: "hidden",
				Cell: func(o dashboardFullOrder) templ.Component {
					return dashboardFullText(dashboardFullChannelLabel(ctx, o.channel))
				},
			},
			{
				Key:     "amount",
				Label:   "Amount",
				SortKey: "amount",
				Field:   func(o dashboardFullOrder) any { return o.amount },
				Align:   "end",
				Cell:    func(o dashboardFullOrder) templ.Component { return dashboardFullText(dashboardFullMoney(o.amount)) },
			},
		}
	}}
	<div id="example" class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.DashboardFull(ui.DashboardFullProps[dashboardFullOrder]{
			ID:        "example-app",
			Items:     dashboardFullItems(ctx),
			Secondary: dashboardFullSecondary(ctx),
			Current:   "overview",
			Brand:     "Workspace",
			BrandNote: "Main branch",
			User:      dashboardFullUser(ctx),
			Stats:     dashboardFullStats(ctx),
			Chart:     dashboardFullChart(ctx, d.rangeVal),
			Ranges: []ui.SegmentedItem{
				{Value: "90", Label: "3 months"},
				{Value: "30", Label: "30 days"},
				{Value: "7", Label: "7 days"},
			},
			Range:              d.rangeVal,
			OnRange:            moja.Post("range"),
			TableTitle:         "Orders",
			Rows:               dashboardFullFound(d.orders, d.viewVal, d.search),
			RowKey:             func(o dashboardFullOrder) string { return strconv.Itoa(o.id) },
			RowID:              func(o dashboardFullOrder) any { return o.id },
			Query:              &q,
			OnSort:             moja.Post("sort"),
			OnPage:             moja.Post("page"),
			OnSelect:           moja.Post("select"),
			Views:              dashboardFullViews(ctx, d.orders),
			View:               d.viewVal,
			OnView:             moja.Post("view"),
			Filter:             &ui.DashboardFullFilter{Name: "orders[q]", Value: d.search},
			OnFilter:           moja.Post("filter"),
			OnClearSearch:      moja.Post("clear"),
			SearchLabel:        "Search orders",
			Hidden:             d.hidden,
			OnColumn:           moja.Post("column"),
			OnRow:              "open",
			Detail:             d.row,
			DetailOpen:         d.rowOpen,
			OnDetailOpenChange: moja.Post("detail"),
			DetailTitle:        detailTitle,
			DetailNote:         "Change the order, then save it.",
			AccountMenu:        dashboardFullAccountMenu(),
			Actions:            dashboardFullHeaderActions(),
			Columns:            cols,
			Bulk:               func([]string) templ.Component { return dashboardFullBulkActions() },
			RowMenu:            dashboardFullRowMenu,
			DetailBody:         dashboardFullDetailBody,
			DetailFooter:       func(dashboardFullOrder) templ.Component { return dashboardFullDetailFooter() },
			Class:              "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass:       "absolute h-full",
		})
	</div>
}

type dashboardFullOrder struct {
	id       int
	number   string
	customer string
	amount   int
	status   string
	channel  string
}

func dashboardFullFound(orders []dashboardFullOrder, view, search string) []dashboardFullOrder {
	needle := strings.ToLower(search)
	var out []dashboardFullOrder
	for _, o := range orders {
		if view != "all" && view != o.status {
			continue
		}
		if needle != "" && !strings.Contains(strings.ToLower(o.number+" "+o.customer), needle) {
			continue
		}
		out = append(out, o)
	}
	return out
}

func dashboardFullUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

func dashboardFullMoney(amount int) string {
	s := strconv.Itoa(amount)
	for at := len(s) - 3; at > 0; at -= 3 {
		s = s[:at] + "," + s[at:]
	}
	return s
}

templ dashboardFullText(s string) {
	{ s }
}

templ dashboardFullAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

func dashboardFullItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "shopping-cart", Patch: "?page=orders", Count: "12"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "products", Label: "Products", Icon: "package", Patch: "?page=products"},
		{ID: "reports", Label: "Reports", Icon: "chart-column", Patch: "?page=reports"},
	}
}

func dashboardFullSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
	}
}

func dashboardFullStats(ctx context.Context) []ui.StatProps {
	note := "than yesterday"
	return []ui.StatProps{
		{
			Label:    "Orders today",
			Value:    48,
			Delta:    "12%",
			DeltaDir: "up",
			Note:     note,
			Spark:    []any{22, 30, 27, 35, 41, 38, 48},
		},
		{
			Label:    "Sales",
			Prefix:   "TZS",
			Value:    "1.28M",
			Delta:    "8%",
			DeltaDir: "up",
			Note:     note,
			Spark:    []any{90, 84, 99, 104, 97, 119, 128},
		},
		{
			Label:    "New customers",
			Value:    9,
			Delta:    "4%",
			DeltaDir: "down",
			Note:     note,
			Spark:    []any{12, 9, 11, 13, 10, 10, 9},
		},
		{
			Label:     "Late",
			Value:     3,
			Delta:     "2",
			DeltaDir:  "down",
			DeltaGood: "down",
			Note:      note,
			Spark:     []any{7, 6, 6, 8, 5, 5, 3},
		},
	}
}

func dashboardFullChart(ctx context.Context, rangeVal string) *ui.DashboardFullChart {
	start := time.Date(2026, 7, 1, 0, 0, 0, 0, time.UTC)
	days := make([]ui.DashboardFullChartPoint, 90)
	for i := range 90 {
		d := start.AddDate(0, 0, i)
		weekend := 1.0
		if d.Weekday() == time.Saturday || d.Weekday() == time.Sunday {
			weekend = 0.55
		}
		v1 := int(math.Round((22 + float64((i*i*7+i*13)%17) + float64(i)*0.2) * weekend))
		v2 := int(math.Round((12 + float64((i*i*5+i*11)%9) + float64(i)*0.1) * weekend))
		days[i] = ui.DashboardFullChartPoint{
			Label:  d.Format("02/01"),
			Values: []any{v1, v2},
		}
	}
	n, _ := strconv.Atoi(rangeVal)
	if n > 0 && n < len(days) {
		days = days[len(days)-n:]
	}
	return &ui.DashboardFullChart{
		Title:  "Orders by day",
		Note:   "Online and at the counter",
		XLabel: "Day",
		Series: []ui.DashboardFullChartSeries{
			{Name: "Online"},
			{Name: "Counter"},
		},
		Data: days,
	}
}

func dashboardFullViews(ctx context.Context, orders []dashboardFullOrder) []ui.DashboardFullView {
	count := func(status string) *int {
		n := 0
		for _, o := range orders {
			if o.status == status {
				n++
			}
		}
		return &n
	}
	return []ui.DashboardFullView{
		{Value: "all", Label: "All"},
		{Value: "paid", Label: "Paid", Count: count("paid")},
		{Value: "pending", Label: "Pending", Count: count("pending")},
		{Value: "late", Label: "Late", Count: count("late")},
	}
}

func dashboardFullStatusLabel(ctx context.Context, s string) string {
	switch s {
	case "paid":
		return "Paid"
	case "pending":
		return "Pending"
	default:
		return "Late"
	}
}

func dashboardFullMark(s string) string {
	switch s {
	case "paid":
		return "circle-check"
	case "pending":
		return "circle"
	default:
		return "circle-alert"
	}
}

func dashboardFullChannelLabel(ctx context.Context, c string) string {
	if c == "online" {
		return "Online"
	}
	return "Counter"
}

templ dashboardFullStatusBadge(status string) {
	@ui.Badge(ui.BadgeProps{Variant: "outline"}) {
		@ui.Icon(ui.IconProps{Name: dashboardFullMark(status), Class: dashboardFullStatusIconClass(status)})
		{ dashboardFullStatusLabel(ctx, status) }
	}
}

func dashboardFullStatusIconClass(status string) string {
	if status == "paid" {
		return "text-success"
	}
	return ""
}

templ dashboardFullHeaderActions() {
	@ui.Button(ui.ButtonProps{Size: "sm", Class: "max-sm:hidden"}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
		New order
	}
}

templ dashboardFullBulkActions() {
	@ui.Button(ui.ButtonProps{Size: "sm", Variant: "outline", Attrs: moja.OnClick(moja.Post("mark"))}) {
		@ui.Icon(ui.IconProps{Name: "check"})
		Mark as paid
	}
}

templ dashboardFullRowMenu(o dashboardFullOrder) {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{OnSelect: moja.Post("open"), Value: strconv.Itoa(o.id)}) {
		Open
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{
		OnSelect: moja.Post("mark"),
		Value:    strconv.Itoa(o.id),
		Disabled: o.status == "paid",
	}) {
		Mark as paid
	}
	@ui.DropdownMenuSeparator(ui.PartProps{})
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{
		OnSelect: moja.Post("delete"),
		Value:    strconv.Itoa(o.id),
		Variant:  "destructive",
	}) {
		Delete
	}
}

templ dashboardFullDetailBody(o dashboardFullOrder) {
	{{
		customerField := ui.FieldProps{ID: "example-customer-" + strconv.Itoa(o.id), Label: "Customer"}
		amountField := ui.FieldProps{ID: "example-amount-" + strconv.Itoa(o.id), Label: "Amount"}
		statusField := ui.FieldProps{ID: "example-status-" + strconv.Itoa(o.id), Label: "Status"}
		cCust := customerField.Control()
		cCust.Name = "customer"
		cCust.Value = o.customer
		cAmt := amountField.Control()
		cAmt.Name = "amount"
		cAmt.Value = strconv.Itoa(o.amount)
		cStat := statusField.Control()
		cStat.Name = "status"
		cStat.Value = o.status
	}}
	<form
		id="example-order"
		{ moja.On("submit", moja.Post("save"))... }
		class="grid gap-4"
	>
		<input type="hidden" name="order" value={ strconv.Itoa(o.id) }/>
		@ui.Field(customerField) {
			@ui.Input(ui.InputProps{Control: cCust, Attrs: templ.Attributes{"required": true}})
		}
		@ui.Field(amountField) {
			@ui.Input(ui.InputProps{Control: cAmt, Type: "number", Attrs: templ.Attributes{"min": "0", "required": true}})
		}
		@ui.Field(statusField) {
			@ui.NativeSelect(ui.NativeSelectProps{
				Control: cStat,
				Options: []ui.SelectOption{
					{Label: "Paid", Value: "paid"},
					{Label: "Pending", Value: "pending"},
					{Label: "Late", Value: "late"},
				},
			})
		}
	</form>
}

templ dashboardFullDetailFooter() {
	@ui.Button(ui.ButtonProps{Type: "submit", Attrs: templ.Attributes{"form": "example-order"}}) {
		Save
	}
	@ui.Button(ui.ButtonProps{Variant: "outline", Attrs: moja.OnClick(moja.Post("close"))}) {
		Cancel
	}
}
```

## Usakinishaji

```bash
mix moja_ui.add dashboard_full
```

Go:

```bash
go get github.com/algolab-cloud/mojaui/go@main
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

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ dashboardFullEmpty() {
	<div id="example" class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.DashboardFull(ui.DashboardFullProps[dashboardFullOrder]{
			ID:        "example-app",
			Items:     dashboardFullItems(ctx),
			Secondary: dashboardFullSecondary(ctx),
			Current:   "overview",
			Brand:     "Workspace",
			BrandNote: "Main branch",
			User:      dashboardFullUser(ctx),
			Stats: []ui.StatProps{
				{Label: "Orders today", Value: 0},
				{Label: "Sales", Prefix: "TZS", Value: 0},
				{Label: "Waiting", Value: 0},
				{Label: "New customers", Value: 0},
			},
			Chart: &ui.DashboardFullChart{
				Title:  "Orders by day",
				XLabel: "Day",
			},
			TableTitle:   "Orders",
			NoShortcut:   true,
			NoCookie:     true,
			AccountMenu:  dashboardFullAccountMenu(),
			TableActions: dashboardFullEmptyTableAction(),
			Columns: []ui.DataTableCol[dashboardFullOrder]{
				{Label: "Order number"},
				{Label: "Customer"},
				{Label: "Status"},
				{Label: "Amount", Align: "end"},
			},
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		})
	</div>
}

type dashboardFullOrder struct {
	id       int
	number   string
	customer string
	amount   int
	status   string
	channel  string
}

func dashboardFullUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ dashboardFullAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

func dashboardFullItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "shopping-cart", Patch: "?page=orders", Count: "12"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "products", Label: "Products", Icon: "package", Patch: "?page=products"},
		{ID: "reports", Label: "Reports", Icon: "chart-column", Patch: "?page=reports"},
	}
}

func dashboardFullSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
	}
}

templ dashboardFullEmptyTableAction() {
	@ui.Button(ui.ButtonProps{Size: "sm"}) {
		@ui.Icon(ui.IconProps{Name: "plus"})
		New order
	}
}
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

```templ
package main

import (
	"context"

	"github.com/algolab-cloud/mojaui/go/ui"
)

templ dashboardFullLoading() {
	<div id="example" class="relative h-200 w-full transform-gpu overflow-hidden rounded-xl border">
		@ui.DashboardFull(ui.DashboardFullProps[dashboardFullOrder]{
			ID:        "example-app",
			Items:     dashboardFullItems(ctx),
			Secondary: dashboardFullSecondary(ctx),
			Current:   "overview",
			Brand:     "Workspace",
			BrandNote: "Main branch",
			User:      dashboardFullUser(ctx),
			Stats:     make([]ui.StatProps, 4),
			Chart: &ui.DashboardFullChart{
				Title:  "Orders by day",
				XLabel: "Day",
			},
			TableTitle:  "Orders",
			Loading:     true,
			NoShortcut:  true,
			NoCookie:    true,
			AccountMenu: dashboardFullAccountMenu(),
			Columns: []ui.DataTableCol[dashboardFullOrder]{
				{Label: "Order number"},
				{Label: "Customer"},
				{Label: "Status"},
				{Label: "Amount", Align: "end"},
			},
			Class:        "h-full min-h-0 [&>main]:overflow-auto",
			SidebarClass: "absolute h-full",
		})
	</div>
}

type dashboardFullOrder struct {
	id       int
	number   string
	customer string
	amount   int
	status   string
	channel  string
}

func dashboardFullUser(ctx context.Context) *ui.SidebarUser {
	return &ui.SidebarUser{Name: "Alex Morgan", Email: "alex@example.com"}
}

templ dashboardFullAccountMenu() {
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{Patch: "?page=settings"}) {
		@ui.Icon(ui.IconProps{Name: "settings"})
		Settings
	}
	@ui.DropdownMenuItem(ui.DropdownMenuItemProps{}) {
		@ui.Icon(ui.IconProps{Name: "log-out"})
		Sign out
	}
}

func dashboardFullItems(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "overview", Label: "Overview", Icon: "layout-dashboard", Patch: "?page=overview"},
		{ID: "orders", Label: "Orders", Icon: "shopping-cart", Patch: "?page=orders", Count: "12"},
		{ID: "customers", Label: "Customers", Icon: "users", Patch: "?page=customers"},
		{ID: "products", Label: "Products", Icon: "package", Patch: "?page=products"},
		{ID: "reports", Label: "Reports", Icon: "chart-column", Patch: "?page=reports"},
	}
}

func dashboardFullSecondary(ctx context.Context) []ui.SidebarNavItem {
	return []ui.SidebarNavItem{
		{ID: "settings", Label: "Settings", Icon: "settings", Patch: "?page=settings"},
		{ID: "support", Label: "Help", Icon: "life-buoy", Patch: "?page=support"},
	}
}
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

## Marejeo ya API (Go)

### `ui.DashboardFull`

`DashboardFull[T any](p DashboardFullProps[T])`

DashboardFull renders a full dashboard block inside an inset icon-collapsible SidebarLayout.

## Kibodi

Mtindo: hakuna

| Kitufe | Kitendo |
| --- | --- |
| `Ctrl + B`, `⌘ + B` | Inakunja au kufungua menyu ya pembeni; kwenye simu, inafungua au kufunga paneli |
| `Tab` | Inapita menyu ya pembeni, chaguo za chati, vichujio, jedwali na kurasa zake |
| `Enter`, `Space` | Kwenye jina la safu, inafungua safu; kwenye kitufe cha menyu, inafungua menyu |
| `Escape` | Inafunga menyu iliyo wazi au paneli ya safu |
